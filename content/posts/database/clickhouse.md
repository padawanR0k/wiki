---
title: ClickHouse란?
date: 2027-01-01
updated: 2027-01-01
tags:
  - 데이터베이스
---

데이터를 잔뜩 쌓아두고 개수를 세거나 평균 내는 일에 특화된 오픈소스 데이터베이스. 쿼리는 똑같이 SQL로 한다.

## OLTP와 OLAP

같은 SQL이어도 DB한테 시키는 일은 크게 두 종류로 나뉜다.

- OLTP (Online Transaction Processing)
	- `내 주문 1건 보여줘`, `배송지 바꿔줘`
	- 몇 줄만 빠르게 읽고 고친다. PostgreSQL, MySQL이 여기에 속함
- OLAP (Online Analytical Processing)
	- `지난달 페이지별 LCP p75 뽑아줘`
	- 수억 줄을 훑어서 숫자 몇 개로 줄인다. ClickHouse가 여기에 속함

PostHog가 만든 비교 영상에서는 이 차이를 맥북이랑 신시사이저로 비유한다. 맥북으로도 음악은 만들 수 있지만 신시사이저로 엑셀을 켤 수는 없다. (ClickHouse가 신시사이저)

그래서 ClickHouse만 단독으로 쓰는 경우는 드물다고 한다. 회원, 주문은 PostgreSQL에 두고 로그나 이벤트처럼 계속 쌓이기만 하는 데이터를 ClickHouse에 넣는 식이다.

## 컬럼 저장은 객체 배열을 뒤집은 것이다

ClickHouse는 데이터를 줄(row) 단위가 아니라 컬럼 단위로 모아서 저장한다. JS로 치면 이런 차이다.

```js
// row 기반 - PostgreSQL, MySQL
[
  { id: 1, name: '김개발', age: 30, company: 'A사' },
  { id: 2, name: '이코딩', age: 28, company: 'B사' },
  { id: 3, name: '박서버', age: 35, company: 'A사' },
]

// column 기반 - ClickHouse
{
  id: [1, 2, 3],
  name: ['김개발', '이코딩', '박서버'],
  age: [30, 28, 35],
  company: ['A사', 'B사', 'A사'],
}
```

여기서 평균 나이를 구한다고 해보자.

![[clickhouse-row-vs-column.png]]

row 기반은 나이만 필요해도 이름이랑 회사까지 같이 읽는다. column 기반은 `age`만 읽으면 끝이다. 컬럼이 수십 개인 이벤트 테이블이면 차이가 더 벌어진다.

**빨라지는 이유는 디스크에서 읽는 양이 줄어서다.**

[압축도 잘 된다.](https://clickhouse.com/docs/data-compression/compression-in-clickhouse) 압축은 반복되는 값을 줄여서 적는 방식인데, 컬럼끼리 모아두면 타입이 같고 비슷한 값이 붙어있게 된다. 정렬까지 해두면 같은 값이 연달아 나와서 더 많이 줄어든다. (`KR, KR, KR, KR`을 `KR 4번`으로 적는 느낌)

## 트레이드오프

위의 데이터로 세 가지를 시켜본다고 하면

- 전체 평균 나이 구하기
	- ClickHouse가 유리하다. `age` 컬럼만 읽으면 됨
- 김개발의 회사만 바꾸기
	- PostgreSQL이 유리하다. 김개발 줄을 찾아서 고치면 됨
	- ClickHouse의 `ALTER TABLE ... UPDATE`는 값 하나를 바꿔도 그 값이 들어있는 데이터 조각의 컬럼을 통째로 다시 쓴다.
- 김개발 한 명만 조회하기
	- 이것도 PostgreSQL이 유리하다. ClickHouse는 컬럼마다 흩어진 값을 다시 모아야하고, 한 줄만 필요해도 기본 [8,192줄 묶음](https://clickhouse.com/docs/primary-indexes) 단위로 읽는다.

수정이나 트랜잭션이 아예 안되는 건 아니다. (2027-01 기준)

- 수정: 컬럼을 다시 쓰지 않는 가벼운 `UPDATE`가 따로 있다. 아직 베타
- 트랜잭션: INSERT 한 번은 전부 들어가거나 전부 실패한다. (한 파티션에 한 블록으로 들어갈 때) 여러 쿼리를 묶는 `BEGIN` / `COMMIT`은 아직 실험 기능이다.

## 일단 넣고, 정리는 나중에 한다

INSERT를 하면 기존 파일은 안 건드리고 새로운 데이터 조각(part)만 하나 만든다. 조각들은 백그라운드에서 알아서 합쳐준다. 그래서 쓰기가 가볍다.

대신 한 건씩 자주 넣으면 조각이 너무 많아짐.. 공식 문서에서는 한번에 최소 1,000줄, 가능하면 1만~10만 줄씩 모아서 넣으라고 권장한다. (프론트에서 로그를 하나씩 안보내고 모아서 보내는 거랑 비슷하다)

구체화 뷰(Materialized View)도 같은 방식으로 돌아간다.

- 자주 보는 집계 결과를 미리 만들어두는 테이블
- PostgreSQL은 직접 갱신해줘야하는데, ClickHouse는 INSERT가 들어올 때마다 새로 들어온 데이터만 계산해서 더해준다.
- 공식 문서 예시에서는 투표 기록 2억 3,800만 줄을 날짜별로 집계해서 5,000줄로 줄였다. 대시보드는 5,000줄만 읽으면 된다.

## 이미 쓰는 도구 뒤에 ClickHouse가 있다

Sentry나 PostHog 화면을 본 적이 있다면 ClickHouse가 집계한 결과를 이미 보고 있던 거다.

- Sentry
	- 이벤트 검색, 그래프, 이슈 상세 페이지가 ClickHouse 위에서 돌아간다. [[sentry]]가 ClickHouse를 직접 부르는 건 아니고 중간에 Snuba라는 자체 서비스를 둔다. (2019년 글 기준)
- PostHog
	- 처음엔 PostgreSQL에 이벤트를 저장했다. 사용량이 늘면서 온갖 꼼수로 버텨보다가… 결국 ClickHouse로 옮겼다고 한다.

## 써야 할 때와 쓰지 말아야 할 때

- 써야 할 때
	- 로그, 유저 행동 이벤트, 성능 지표처럼 쌓이기만 하고 거의 안 바뀌는 데이터
	- 기간이랑 조건을 바꿔가며 집계하는 대시보드
- 쓰지 말아야 할 때
	- 회원 정보, 주문 상태처럼 한 건씩 자주 바뀌는 데이터
	- 상세 페이지처럼 id로 한 건만 조회하는 화면

설치 없이 만져보고 싶으면 [ClickHouse Play](https://play.clickhouse.com/play?user=play&database=datasets)에서 브라우저로 바로 쿼리해볼 수 있다.

## 참고

- [In-depth: ClickHouse vs PostgreSQL](https://www.youtube.com/watch?v=iLXXoDaFoxs) - PostHog 유튜브 영상 (7분 33초), [글 버전](https://posthog.com/blog/clickhouse-vs-postgres)도 있음
- [회의 때 처음 들은 '클릭하우스(ClickHouse)', 대체 뭐길래?](https://worni-lab.tistory.com/521) - OLTP / OLAP, 컬럼 저장 입문
- [What is ClickHouse?](https://clickhouse.com/docs/intro) - 공식 문서 소개
- [Updates in ClickHouse](https://clickhouse.com/docs/updating-data/overview) - 수정 방법별 차이
- [Transactional (ACID) support](https://clickhouse.com/docs/guides/developer/transactional) - 트랜잭션이 어디까지 되는지
- [Selecting an insert strategy](https://clickhouse.com/docs/best-practices/selecting-an-insert-strategy) - 모아서 INSERT하기
- [Incremental materialized view](https://clickhouse.com/docs/materialized-view/incremental-materialized-view) - 구체화 뷰 예시
- [Introducing Snuba](https://blog.sentry.io/introducing-snuba-sentrys-new-search-infrastructure) - Sentry가 ClickHouse를 고른 이유

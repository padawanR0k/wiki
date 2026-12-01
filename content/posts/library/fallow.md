---
title: fallow - TypeScript/JavaScript 코드베이스 분석 CLI
date: 2026-12-01
updated: 2026-12-01
tags:
  - javascript
---

기능 정리와 GitHub Actions로 PR 검사를 붙인 방법.

## 개요

fallow는 프로젝트의 모듈 그래프(파일 간 import 관계)를 만들고, 그 위에서 안 쓰는 코드, 순환 의존, 중복 코드, 복잡한 함수를 찾는다.[^1] lint가 파일 하나의 규칙 위반을 본다면 fallow는 프로젝트 전체에서 코드가 실제로 쓰이는지를 본다.[^2]

- 대상: TypeScript, JavaScript[^1], CSS[^3]
- 실행: `pnpm exec fallow <command>`
- 설정 파일: `.fallowrc.json`[^4]
- exit code: `0` 강제된 gate 통과, `1` gate 실패, `2` 잘못된 입력 또는 실행 오류[^5]

## 기능

| 명령 | 하는 일 |
| --- | --- |
| `dead-code` | 안 쓰는 파일·export·타입·의존성 검사 |
| `health` | 함수 복잡도, CRAP 점수 검사 |
| `dupes` | 중복 코드 검사 |
| `audit` | 변경된 파일만 대상으로 위 검사를 묶어 실행하고 판정을 냄 |
| `report` | 저장한 JSON 결과를 GitHub용 형식으로 다시 출력 |
| `architecture`, `guard` | import 순환, 모듈 경계 규칙 검사 |
| `fix` | 안전한 unused 항목 자동 수정 |
| `trace`, `inspect`, `explain` | 심볼 사용처 추적, 파일 조사, 규칙 설명 |

이 밖에 `flags`, `security`, `viz`, `watch` 등이 있다. 전체 목록은 `pnpm exec fallow --help` 또는 CLI reference.[^5]

명령어별로 무엇을 어떻게 검사하는지 그림으로 보면 이렇다. (탭을 누르면 바뀐다. 그림 속 파일 이름과 숫자는 설명용 예시)

<iframe src="/embeds/fallow-commands.html?embed" title="fallow 명령어 그림 설명" loading="lazy" width="100%" height="860" style="border:0"></iframe>

## 기능별 설명

### dead-code

진입점에서 출발해 import를 따라가며 닿지 않는 코드를 찾는다. `package.json`과 실제 import도 대조한다.[^2], [^6]

| 항목 | 의미 |
| --- | --- |
| Unused file | 어디서도 import하지 않는 파일 |
| Unused export / type / enum member | export했지만 import하는 곳이 없음 |
| Unused dependency / devDependency | `package.json`에 있지만 코드에서 쓰지 않음 |
| Unlisted dependency | 코드에서 import하는데 `package.json`에 없음 |
| Dev dependency in production | 운영 코드가 devDependencies의 패키지를 import |
| Test-only dependency | 테스트·설정에서만 쓰는데 dependencies에 있음 |
| Unresolved import | import 경로를 찾지 못함 |
| Duplicate export | 같은 이름을 여러 모듈에서 export |
| Circular dependency | 파일끼리 서로 import. 규칙 분류상 `architecture` 분석에 속한다[^6] |

### health

함수 단위로 복잡도를 재고, 기준을 넘는 함수를 보고한다.[^7]

- Cyclomatic: 순환 복잡도. 함수 안의 분기 수. `if`, `&&`, `? :`, `case`마다 1씩 증가
- Cognitive: 인지 복잡도. 읽기 어려운 정도. 중첩이 깊을수록 빠르게 증가
- CRAP: 복잡한데 테스트가 없을수록 커지는 점수. 기본 기준 30 (`--max-crap`으로 변경)[^7]
- Coverage: `--coverage`로 Istanbul 또는 V8 커버리지를 넘기면 CRAP 계산에 반영. LCOV는 읽지 못한다[^7]

CRAP(Change Risk Anti-Patterns)은 fallow 고유 개념이 아니다. 2007년 Alberto Savoia와 Bob Evans가 crap4j에서 제시한 지표다.[^8] 공식은 `comp² × (1 − coverage)³ + comp`이고 `comp`는 순환 복잡도다.[^9]

커버리지 데이터가 없으면 테스트 파일의 import로 커버리지를 추정한다. 테스트가 직접 import하는 함수는 85%, 테스트가 닿는 파일 안의 함수는 40%, 나머지는 0%다.[^9]

### dupes

복사해 붙인 코드와 구조가 같은 코드를 찾는다. 중복된 줄 수, 토큰 수, 같은 코드가 있는 위치를 보고한다.[^10] CSS는 선언 블록 중복과 선택자 복잡도를 Styling 항목으로 보고한다.[^3], [^6]

### audit

dead-code, architecture, health, dupes, styling을 변경된 파일에 한정해 한 번에 실행하고 판정(pass / warn / fail)을 낸다.[^11] PR 게이트 용도다.[^12]

- `--base <ref>`: 비교 기준. 이 ref 이후 변경된 파일이 대상
- new / inherited: finding마다 이번 변경에서 생긴 것(`new`)인지 원래 있던 것(`inherited`)인지 구분
- 판정: 기본값(`--gate new-only`)은 `new`만 판정에 반영. `inherited`는 보고만 함. `pass`와 `warn`은 exit 0, `fail`은 exit 1[^11]
- `--format json`: 결과를 JSON으로 출력. `report`의 입력으로 사용

### report

분석을 다시 돌리지 않고 저장된 JSON을 다른 형식으로 출력한다.[^13]

- `github-summary`: Actions job summary에 넣는 Markdown 표[^13], [^14]
- `github-annotations`: PR diff의 해당 줄에 붙는 workflow command(`::warning file=…`)[^13], [^14]

출력 언어 옵션은 없다. 문서의 형식·옵션 목록에 언어를 고르는 항목이 없고 영어로만 나온다.[^15]

### 설정 (`.fallowrc.json`)

- `entry`: fallow가 자동으로 찾지 못하는 진입점 추가[^16]
- `dynamicallyLoaded`: import 없이 런타임에 로드되는 파일[^16]
- `ignoreDependencies`: unused·unlisted dependency 판정에서 제외할 패키지[^17]
- `ignoreExports`: unused export 판정에서 제외할 파일과 export[^17]
- `overrides`: 파일 glob별로 규칙을 끄거나 수준 변경[^18]
- `duplicates.ignore`: 중복 검사에서 제외할 파일[^19]

## GitHub Actions로 PR 검사

PR이 열리거나 갱신될 때마다 GitHub Actions에서 `fallow audit`으로 변경된 파일만 검사하고, 결과를 두 곳에 남긴다.[^20]

### 남는 것

- Job summary: Actions 실행 화면 상단의 요약. 카테고리(Dead code, Complexity, Duplication, Styling)별 finding 수를 이번 PR에서 생긴 것(Introduced)과 원래 있던 것(Inherited)으로 나눈 표, 카테고리별 상세 목록, 효과 없는 설정 항목(Redundant config entries). 그 아래에 한국어로 쓴 "이 리포트 읽는 법"을 붙였다.
- PR annotation: PR의 Files changed 탭에서 해당 파일·줄에 직접 붙는 경고. fallow는 영어로만 출력하므로 제목과 메시지를 한국어로 바꿔 출력하고, 제목 끝에 영어 규칙 이름을 함께 적었다.

### 운영 방식

- 리포트 전용: finding이 있어도 PR을 막지 않는다. 검사 단계에 `continue-on-error`를 걸어 단계가 실패해도 job이 계속되게 한다.[^21] 일정 기간 관찰한 뒤 게이트로 전환할 예정
- 실행 오류: exit code 2 이상(도구 자체의 오류)일 때만 job을 실패 처리[^5]

![[fallow-audit-job-summary.jpg]]

Job summary 상단. finding이 있어 판정은 Warning이지만 job 자체는 성공으로 끝난다.

## 한계

- CI에서 커버리지를 넘기지 않으면 CRAP은 추정 커버리지로 계산된다.[^9] 테스트가 닿지 않는다고 추정된 함수는 0%로 잡혀 `comp² + comp`가 되고, 분기 5개면 기준 30에 걸린다. 테스트가 다른 경로로 닿는 함수는 점수가 실제보다 높게 나올 수 있다. 이 경우 CRAP 목록은 분기가 많은 함수 목록에 가깝게 읽어야 한다.

## 출처

2026-11-30 열람. fallow 문서는 최신 버전 기준이다.

[^1]: [Fallow: codebase analysis for TypeScript and JavaScript](https://fallow.tools/docs/) — fallow 문서
[^2]: [Dead code](https://fallow.tools/docs/analysis/dead-code/) — fallow 문서
[^3]: [Styling](https://fallow.tools/docs/analysis/styling/) — fallow 문서
[^4]: [Config file](https://fallow.tools/docs/reference/config/) — fallow 문서
[^5]: [CLI reference (명령 목록, Exit codes)](https://fallow.tools/docs/cli/) — fallow 문서
[^6]: [Issue types](https://fallow.tools/docs/reference/issue-types/) — fallow 문서
[^7]: [fallow health](https://fallow.tools/docs/cli/health/) — fallow 문서
[^8]: [Alberto Savoia, "Pardon My French, But This Code Is C.R.A.P." (2007)](https://www.artima.com/weblogs/viewpost.jsp?thread=210575) — Artima
[^9]: [High CRAP score](https://fallow.tools/docs/rules/high-crap-score/) — fallow 문서
[^10]: [Duplication](https://fallow.tools/docs/analysis/duplication/) — fallow 문서
[^11]: [fallow audit (Gates, Verdicts)](https://fallow.tools/docs/cli/audit/) — fallow 문서
[^12]: [Changed code](https://fallow.tools/docs/concepts/changed-code/) — fallow 문서
[^13]: [fallow report](https://fallow.tools/docs/cli/report/) — fallow 문서
[^14]: [Workflow commands for GitHub Actions (annotation, job summary)](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands) — GitHub Docs
[^15]: [Global options (--format 값)](https://fallow.tools/docs/cli/global-flags/) — fallow 문서
[^16]: [Config: files and entry points](https://fallow.tools/docs/reference/config-files/) — fallow 문서
[^17]: [Config: dead code and dependencies](https://fallow.tools/docs/reference/config-dead-code/) — fallow 문서
[^18]: [Config: rules and gates](https://fallow.tools/docs/reference/config-rules/) — fallow 문서
[^19]: [Config: duplication](https://fallow.tools/docs/reference/config-duplication/) — fallow 문서
[^20]: [Fallow in GitHub Actions](https://fallow.tools/docs/integrations/ci-github/) — fallow 문서
[^21]: [Workflow syntax: steps[*].continue-on-error](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idstepscontinue-on-error) — GitHub Docs

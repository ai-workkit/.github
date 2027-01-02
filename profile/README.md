# ai-workkit

AI에게 실제 업무를 맡길 때 필요한 도구 모음

- 반복되는 확인, 조사, 정리는 AI와 규칙 코드가 처리
- AI가 한 일은 테스트와 서버 기록 같은 실제 결과로 확인
- 되돌리기 어려운 일은 사람이 승인한 뒤 실행

## 어떤 불편을 줄이는지

| 지금 불편한 일 | 맡는 저장소 | 사람에게 남는 일 |
|---|---|---|
| AI가 끝났다고 한 코드를 다시 확인 | [jangseung](#jangseung) | 통과한 변경 검토 |
| 동료에게 묻고 기다렸다가 답을 AI에게 옮겨 적기 | [ask-teammate](#ask-teammate) | 답의 근거 줄 확인 |
| 이슈마다 지시, 테스트, PR 작성을 이어 주기 | [software-factory](#software-factory) | 일감 쓰기와 PR 병합 |
| AI 리뷰에서 틀린 지적 걸러 내기 | [review-bot](#review-bot) | 근거가 확인된 지적 판단 |
| 배포할 때마다 주요 기능 눌러 보기 | [deploy-check](#deploy-check) | 달라진 응답 확인과 승격 결정 |
| 화면 테스트 반복과 증거 모으기 | [ui-qa](#ui-qa) | 테스트 초안 승인 |
| 느린 API와 쓸모없는 알림 찾기 | [ops-board](#ops-board) | 고칠 후보 고르기 |
| Flink를 과거로 되돌려도 되는지, 테이블 갱신이 왜 멈췄는지 확인 | [data-check](#data-check) | 안내한 순서대로 되돌리기 실행 |
| AI에게 주는 규칙을 고친 뒤 답이 나빠졌는지 확인 | [incident-check](#incident-check) | 새로 틀린 문제를 보고 규칙 고르기 |
| 메신저에서 같은 질문에 답하기 | [work-bot](#work-bot) | 봇이 못 찾은 질문에 답하기 |
| 새 대화마다 AI에게 같은 설명 하기 | [llm-wiki](#llm-wiki) | 다음에 쓸 규칙 고르기 |
| 배포, PR, 승인 기록을 여러 곳에서 찾기 | [ontology](#ontology) | 조회 결과로 판단 |

## 전체 구조

- 개발 일은 jangseung과 software-factory가 담당
- 리뷰, 배포 확인, 문의 같은 반복 업무는 봇 다섯이 담당
- 봇의 실행, 승인, 기록, 배포는 공용 저장소 다섯이 담당. 코드는 대부분 있고 실제 서비스에는 아직 연결하지 않음
- ask-teammate, data-check, incident-check, overlap-check는 다른 저장소와 연결 없이 혼자 쓰는 도구

<!-- archdeck:figure -->
<a href="README-diagrams/overview.svg#gh-light-mode-only"><img alt="ai-workkit 전체 구조" src="README-diagrams/overview.svg"></a><a href="README-diagrams/overview.dark.svg#gh-dark-mode-only" style="display:none"><img alt="ai-workkit 전체 구조" src="README-diagrams/overview.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig overview "ai-workkit 전체 구조" box=row
cols a b c
rows r1 r2 r3 r4 r5
node person "사람" "일을 맡기고 승인" col=a row=r1 icon=person
node jangseung "jangseung" "kkaebi 등 터미널에서" col=b row=r1 icon=platform
node pr "검증된 PR" "병합은 사람" col=c row=r1 icon=contract
node wiki "llm-wiki" "다음 일에 쓸 규칙" col=a row=r2 icon=standard
node factory "software-factory" "일감을 PR로" col=b row=r2 icon=pipeline
node guard "bot-guard" "승인한 것만 실행" col=a row=r3 icon=key
node ontology "ontology" "기록 조회, 제안 접수" col=b row=r3 icon=graph
node bots "업무 봇 다섯" "리뷰, 배포, 화면, 관측, 문의" col=c row=r3 icon=quality
node record "bot-record" "기록과 다시 채점" col=b row=r5 icon=metrics
node approval "bot-approval" "사람 승인과 서명" col=a row=r4 icon=approve
node runtime "bot-runtime" "이벤트 수신, 봇 실행" col=c row=r4 icon=server
node deploy "bot-deploy" "DB, Temporal 설치" col=a row=r5 icon=deploy
node event "Slack · GitHub · Jira" "질문, PR, 배포" col=c row=r5 icon=org
person -> jangseung "작업"
person -> factory "일감"
jangseung -> pr "사람이 올림"
factory -> pr "검증 통과"
wiki -> factory "규범" k=rule
factory -> ontology "저널 조회" k=rule
ontology -> guard "동작 정의"
event -> runtime "이벤트" k=ctrl
runtime -> bots "작업" k=ctrl
runtime -> ontology "제안" k=ctrl
ontology -> approval "접수" k=ctrl
approval -> guard "승인 문서" k=ctrl
runtime -> approval "승인 버튼" k=ctrl
runtime -> record "실행 기록" k=ctrl
deploy -> runtime "봇 배포" k=ctrl
legend line data "지금 연결됨"
legend line rule "읽기"
legend line ctrl "운영 전"
```

</details>
<!-- /archdeck:figure -->

## 쓰는 기술

- 봇과 공용 저장소는 대부분 Go로 만듦. 변경을 실행하는 bot-guard와 kkaebi, ask-teammate는 Rust, 데이터 도구는 Python
- 봇 플랫폼의 DB, 작업 큐, 관측 도구는 bot-deploy로 직접 설치
- 봇 플랫폼 그림의 실선은 테스트 환경에서 확인한 연결, 점선은 코드는 있고 운영에 잇지 않은 연결

<!-- archdeck:figure -->
<a href="README-diagrams/techplatform.svg#gh-light-mode-only"><img alt="봇 플랫폼의 기술" src="README-diagrams/techplatform.svg"></a><a href="README-diagrams/techplatform.dark.svg#gh-dark-mode-only" style="display:none"><img alt="봇 플랫폼의 기술" src="README-diagrams/techplatform.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig techplatform "봇 플랫폼의 기술" box=row
cols a b c d
rows r1 r2 r3 r4
node ev "Slack · GitHub · Jira" "이벤트와 버튼" icon=org col=a row=r1
node model "Claude" "Anthropic Go SDK" icon=model col=b row=r1
node bots "업무 봇 다섯" "Go, ui-qa는 Playwright" icon=quality col=c row=r1
node guard "bot-guard" "Rust, MCP, SQLite" icon=key col=d row=r1
node runtime "bot-runtime" "Go, Temporal SDK" icon=server col=a row=r2
node onto "ontology" "Go, HTTP API" icon=graph col=b row=r2
node approval "bot-approval" "Go, Ed25519 서명" icon=approve col=c row=r2
node record "bot-record" "Go, OpenTelemetry" icon=metrics col=d row=r2
node temporal "Temporal" "끊긴 실행 잇기" icon=topic col=a row=r3
node pg "PostgreSQL 18" "CloudNativePG, PgBouncer" icon=storage col=b row=r3
node os "OpenSearch" "감사 로그" icon=storage col=c row=r3
node otel "OTel Collector" "OTLP 수집" icon=pipeline col=d row=r3
node deploy "설치" "Helm, Argo CD, Compose" icon=deploy col=a row=r4
node s3 "S3 호환 저장소" "SeaweedFS" icon=storage col=b row=r4
node prom "Prometheus" "Alertmanager 경보" icon=alarm col=c row=r4
node lf "Langfuse" "ClickHouse, Valkey" icon=metrics col=d row=r4
zone base "bot-deploy" kind=ours : temporal pg s3 otel os deploy prom lf
ev -> runtime "HTTP, WebSocket" k=ctrl
runtime -> model "HTTPS" k=ctrl
runtime -> bots "작업" k=ctrl
runtime -> temporal "gRPC"
runtime -> pg "SQL"
runtime -> onto "제안" k=ctrl
onto -> pg "SQL"
onto -> approval "접수" k=ctrl
approval -> pg "SQL"
approval -> guard "승인 문서" k=ctrl
record -> otel "OTLP"
otel -> lf "trace"
pg -> s3 "백업"
pg -> os "pgAudit"
legend line data "테스트 환경에서 확인"
legend line ctrl "운영 전"
```

</details>
<!-- /archdeck:figure -->

<!-- archdeck:figure -->
<a href="README-diagrams/techtools.svg#gh-light-mode-only"><img alt="개발 도구의 기술" src="README-diagrams/techtools.svg"></a><a href="README-diagrams/techtools.dark.svg#gh-dark-mode-only" style="display:none"><img alt="개발 도구의 기술" src="README-diagrams/techtools.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig techtools "개발 도구의 기술" box=row
cols a b c d
rows r1 r2 r3
node kkaebi "kkaebi" "Rust, wgpu" icon=screen col=a row=r1
node jang "jangseung" "TypeScript, Rust" icon=platform col=b row=r1
node cli "AI 코딩 CLI" "Claude Code, Codex" icon=lucide:bot col=c row=r1
node box "Docker 샌드박스" "세션마다 따로" icon=approve col=d row=r1
node wiki "llm-wiki" "Python, Markdown" icon=standard col=a row=r2
node factory "software-factory" "Go, Rust, SQLite" icon=pipeline col=b row=r2
node ask "ask-teammate" "Rust, git 이력" icon=agent col=c row=r2
node git "GitHub" "이슈와 PR" icon=org col=d row=r2
node dc "data-check" "Python, DuckDB, PyIceberg" icon=quality col=a row=r3
node data "Kafka · Flink · Iceberg" "진단할 파이프라인" icon=topic col=b row=r3
node ic "incident-check" "Python, MCP" icon=metrics col=c row=r3
node ai "문제를 푸는 AI" "Claude Code, Codex" icon=model col=d row=r3
kkaebi -> jang "PTY"
jang -> cli "PTY"
jang -> box "서비스 실행"
factory -> cli "프로세스"
ask -> cli "프로세스"
wiki -> factory "규범" k=rule
factory -> git "HTTPS"
dc -> data "읽기" k=rule
ai -> ic "MCP"
legend line data "실행, 전송"
legend line rule "읽기"
```

</details>
<!-- /archdeck:figure -->

| 저장소 | 언어 | 주로 쓰는 기술 |
|---|---|---|
| [jangseung](#jangseung) | TypeScript, Rust | Node.js, axum, napi-rs, xterm headless, Docker, Chromium(CDP) |
| [kkaebi](#kkaebi) | Rust | winit, wgpu, alacritty_terminal, portable-pty, swash |
| [ask-teammate](#ask-teammate) | Rust | git 명령, serde, SQLite, HPKE, Claude Code |
| [software-factory](#software-factory) | Go, Rust | SQLite, Docker, axum, MCP, Claude Code, Codex CLI |
| [ontology](#ontology) | Go | PostgreSQL, Temporal, OpenTelemetry, S3 Object Lock, JSON Schema |
| [llm-wiki](#llm-wiki) | Python | Markdown, SQLite FTS5, git, GitHub CLI |
| [data-check](#data-check) | Python | PyIceberg, DuckDB, confluent-kafka, Flink REST API |
| [incident-check](#incident-check) | Python | MCP Python SDK, psycopg, YAML, Docker Compose |
| [review-bot](#review-bot) | Go | GitHub Actions 재사용 워크플로, GitHub CLI, YAML |
| [deploy-check](#deploy-check) | Go | Hurl, Kubernetes Job, PostgreSQL, GitHub REST API |
| [ui-qa](#ui-qa) | Go, TypeScript | Playwright, Chromium, Temporal, YAML |
| [ops-board](#ops-board) | Go | Prometheus, Tempo, OpenTelemetry Collector, DDSketch, SQLite |
| [work-bot](#work-bot) | Go | Slack Block Kit, YAML, llm-wiki 검색, JSON Lines |
| [bot-runtime](#bot-runtime) | Go | Temporal, PostgreSQL, Anthropic Go SDK, Slack Socket Mode, OpenTelemetry |
| [bot-approval](#bot-approval) | Go | Ed25519, HMAC-SHA256, PostgreSQL, SQLite, Slack Block Kit |
| [bot-guard](#bot-guard) | Rust | ed25519-dalek, SQLite, sandbox-runtime(bubblewrap, Seatbelt), MCP |
| [bot-record](#bot-record) | Go | OpenTelemetry(OTLP), Langfuse API, SQLite, JSON Lines |
| [bot-deploy](#bot-deploy) | Go, Bash, Python | Helm, Docker Compose, Argo CD, CloudNativePG, Temporal, Langfuse, OpenSearch, Envoy |

## 지금 상태

| 묶음 | 저장소 | 상태 |
|---|---|---|
| 직접 쓰는 도구 | [jangseung](#jangseung), [kkaebi](#kkaebi) | 설치해서 쓸 수 있음. 1.0 전. 2027-01-01 기준 jangseung 0.7.0, kkaebi 0.142.0 |
| 동료에게 묻기 | [ask-teammate](#ask-teammate) | 개발 중. 내 저장소와 기록으로 답하는 명령과 동료에게 묻는 명령, 중계 서버의 첫 판이 있음 |
| 일감에서 PR까지 | [software-factory](#software-factory), [ontology](#ontology), [llm-wiki](#llm-wiki) | 명령줄 도구로 쓸 수 있음 |
| 같은 줄을 고치는 동료 알림 | [overlap-check](https://github.com/ai-workkit/overlap-check) | 쓸 수 있는 코드 없음. 도움이 되는지 공개 저장소로 재는 중 |
| 데이터 파이프라인 | [data-check](#data-check), [incident-check](#incident-check) | 명령줄 도구로 쓸 수 있음. 첫 판 |
| 업무 봇 | [review-bot](#review-bot), [deploy-check](#deploy-check), [ui-qa](#ui-qa), [ops-board](#ops-board), [work-bot](#work-bot) | 테스트와 로컬 데모로 확인하는 단계. 실제 서비스 연결 전 |
| 봇 공용 기반 | [bot-runtime](#bot-runtime), [bot-approval](#bot-approval), [bot-guard](#bot-guard), [bot-record](#bot-record), [bot-deploy](#bot-deploy) | 테스트 환경에서 확인하는 단계. 서비스 이미지는 아직 발행하지 않음 |

시간이나 비용을 얼마나 줄였는지는 아직 재지 않음. 업무 봇과 공용 기반의 「달라지는 점」은 운영을 시작했을 때의 목표임.

## 직접 쓰는 도구

### jangseung

[저장소](https://github.com/ai-workkit/jangseung) · 여러 AI 코딩 에이전트의 작업을 한 터미널에서 맡기고 검증하는 작업대

- **불편했던 일**
  - 에이전트가 틀린 코드를 두고도 완료라고 보고함
  - 터미널 창이 늘면 어느 AI가 답을 기다리는지 하나씩 열어 봐야 함
  - 여러 AI가 같은 폴더를 고치면 변경이 섞임
- **쓰는 곳:** AI에게 기능 추가나 버그 수정을 맡길 때. 여러 프로젝트를 동시에 진행할 때
- **자동으로 하는 일**
  - 세션마다 Git 작업 폴더와 서비스용 Docker 샌드박스를 따로 만듦
  - 작업이 끝나면 서비스를 다시 띄우고 API 계약, 화면, 테스트를 확인
  - 통과한 변경은 체크포인트로 저장하고 실패한 이유는 에이전트에게 돌려보냄
- **달라지는 점**
  - 사람은 답을 기다리는 세션과 검증에 실패한 세션부터 보면 됨
  - 통과한 시점으로 언제든 롤백할 수 있음
- **남은 일:** Claude Code를 지원함. 다른 CLI는 실험 단계. 세션을 돌리는 서버를 Node에서 Rust로 옮기는 중

<!-- archdeck:figure -->
<a href="README-diagrams/jangseung.svg#gh-light-mode-only"><img alt="jangseung 내부" src="README-diagrams/jangseung.svg"></a><a href="README-diagrams/jangseung.dark.svg#gh-dark-mode-only" style="display:none"><img alt="jangseung 내부" src="README-diagrams/jangseung.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig jangseung "jangseung 내부" box=row
cols a b c
rows r1 r2 r3
node user "사람" "요청과 확인" icon=person col=a row=r1
node desk "1. 작업대" "세션 카드와 터미널" icon=screen col=b row=r1
node studio "2. 스튜디오 서버" "세션 관리" icon=server col=c row=r1
node cli "3. AI 코딩 CLI" "세션마다 하나" icon=lucide:bot col=c row=r2
node work "4. 작업 복사본" "Git 복제본" icon=file col=c row=r3
node gate "5. 검증 게이트" "재시작, 계약, 화면, 테스트" icon=quality col=b row=r3
node point "6. 체크포인트" "통과분, 사람이 PR로" icon=storage col=a row=r3
zone app "jangseung" kind=ours : desk studio cli work gate point
user -> desk
desk -> studio "요청"
studio -> cli "실행"
cli -> work "코드 수정"
work -> gate "끝났다고 할 때"
gate -> point "통과"
gate -> cli "실패 이유" k=dlq
legend line data "진행"
legend line dlq "실패"
```

</details>
<!-- /archdeck:figure -->

### kkaebi

[저장소](https://github.com/ai-workkit/kkaebi) · 한글과 AI 코딩 CLI에 맞춘 Rust 터미널. macOS 중심이고 리눅스와 윈도우용도 있음

- **불편했던 일**
  - macOS 한글 입력기로 조합하던 중에 스페이스나 Enter가 사라짐
  - AI CLI가 일을 끝냈는지 보려고 탭을 계속 오가야 함
- **쓰는 곳:** 터미널에서 한글로 AI에게 요청할 때. 장승의 작업대를 띄울 때
- **자동으로 하는 일**
  - AI CLI가 보내는 「일하는 중, 기다림, 끝남」을 탭에 표시하고 안 보던 탭이면 알림
  - `btctl`로 탭 열기, 글 넣기, 화면 읽기를 스크립트로 처리
- **달라지는 점**
  - 긴 작업을 맡기고 다른 일을 하다가 알림이 오면 돌아옴
  - 매일 여는 탭과 칸의 배치를 파일 하나로 불러옴
- **남은 일:** 1.0 정식 버전 준비

<!-- archdeck:figure -->
<a href="README-diagrams/kkaebi.svg#gh-light-mode-only"><img alt="kkaebi 내부" src="README-diagrams/kkaebi.svg"></a><a href="README-diagrams/kkaebi.dark.svg#gh-dark-mode-only" style="display:none"><img alt="kkaebi 내부" src="README-diagrams/kkaebi.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig kkaebi "kkaebi 내부" box=row
cols a b c
rows r1 r2
node key "키보드" "한글 입력" icon=person col=a row=r1
node script "스크립트" "btctl" icon=file col=a row=r2
node app "앱" "창, 탭, 분할, 알림" icon=platform col=b row=r1
node term "터미널 엔진" "글자와 화면 상태" icon=server col=b row=r2
node prog "셸과 AI CLI" "글자와 상태 신호" icon=lucide:terminal col=c row=r2
node draw "그리기" "GPU 또는 CPU" icon=screen col=c row=r1
zone k "kkaebi" kind=ours : app term draw
key -> app
script -> app "조종"
app -> term "입력, 상태" end=both
term -> prog "입출력" end=both
app -> draw "화면"
legend line data "흐름"
```

</details>
<!-- /archdeck:figure -->

### ask-teammate

[저장소](https://github.com/ai-workkit/ask-teammate) · 동료에게 묻기 전에 저장소와 지난 AI 대화에서 근거가 붙은 답을 찾는 도구

- **불편했던 일**
  - AI가 일하다 모르는 것을 만나면 동료에게 묻고 기다렸다가 답을 AI에게 옮겨 적음
  - 전에 들은 답이나 문서가 지금 코드에서도 맞는지 확인하는 사람이 없음
- **쓰는 곳:** 처음 보는 코드의 규칙이나 까닭을 물을 때. 문서와 답의 근거가 낡았는지 볼 때
- **자동으로 하는 일**
  - 질문의 낱말로 저장소를 찾고 관련 줄만 AI에게 보내 답을 받음
  - 원하면 이 저장소에서 나눈 내 Claude Code와 Codex 대화도 찾음
  - 답마다 근거 파일과 줄을 붙이고 저장소에 없는 근거를 댄 문장은 뺌
  - 근거가 그 뒤 바뀌었는지 AI 없이 git 이력으로 판정. 남겨 둔 지난 답도 다시 찾을 때마다 판정
  - 저장소에 답이 없으면 질문을 암호화해 동료에게 보냄. 동료의 AI가 쓴 초안은 동료가 확인해야 나감
- **달라지는 점**
  - 코드에 답이 있는 질문은 동료를 부르기 전에 풀 수 있음
  - 비밀값과 이메일, 전화번호를 가린 뒤 AI에게 보냄. 가림이 놓치는 모양은 문서에 적어 둠
- **남은 일:** 회사 계정 로그인과 같은 코드를 고칠 때의 알림은 아직 없음. 중계 서버는 외부 보안 검토를 받지 않음. 실제 팀에서 써 보지 않음

<!-- archdeck:figure -->
<a href="README-diagrams/askteammate.svg#gh-light-mode-only"><img alt="ask-teammate 내부" src="README-diagrams/askteammate.svg"></a><a href="README-diagrams/askteammate.dark.svg#gh-dark-mode-only" style="display:none"><img alt="ask-teammate 내부" src="README-diagrams/askteammate.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig askteammate "ask-teammate 내부" box=row
cols a b c
rows r1 r2 r3 r4
node user "사람" "질문" icon=person col=b row=r1
node repo "내 저장소" "코드, git 이력" icon=storage col=a row=r2
node rec "내 AI 대화" "허락할 때만 읽음" icon=file col=a row=r3
node find "1. 찾기" "관련 줄과 말" icon=clean col=b row=r2
node mask "2. 가림" "비밀값, 연락처" icon=key col=c row=r2
node ai "3. 답하는 AI" "도구 없이 글만" icon=lucide:bot col=c row=r3
node check "4. 근거 확인" "규칙 코드만" icon=quality col=b row=r3
node ans "답" "파일과 줄 번호" icon=contract col=b row=r4
zone z "ask-teammate" kind=ours : find mask check
user -> find "질문"
repo -> find
rec -> find
find -> mask "조각"
mask -> ai "가린 조각"
ai -> check "문장과 근거"
check -> ans "근거가 있는 문장"
legend line data "흐름"
```

</details>
<!-- /archdeck:figure -->

## 일감에서 PR까지

### software-factory

[저장소](https://github.com/ai-workkit/software-factory) · 일감을 코딩 에이전트에게 맡기고 검증을 통과한 결과만 PR로 올리는 도구

- **불편했던 일**
  - 에이전트에게 작은 일을 하나 맡길 때마다 지시, 테스트 실행, 재시도, PR 작성을 사람이 이어 줘야 함
  - 규칙 파일에 적은 부탁은 에이전트가 어길 수 있음
- **쓰는 곳:** 할 일이 이슈로 정리돼 있고 테스트 명령이 있는 저장소
- **자동으로 하는 일**
  - 이슈를 읽고 빠진 내용을 확인한 뒤 설정에 따라 컨테이너나 호스트에서 구현
  - 저장소가 정한 검증 명령을 직접 실행하고 종료 코드로 판정
  - 판정 기준이나 CI 설정을 건드린 변경은 중단
  - 시도한 기록을 모두 저널에 저장
  - PR을 올리기 전에 열린 PR과 같은 줄을 고쳤는지 확인. 설정으로 켬
  - 같은 일감을 두 설정으로 돌려 결과를 비교. 지침 파일의 효과를 재는 예시 포함
- **달라지는 점**
  - 사람의 일이 일감 쓰기와 PR 검토로 줄어듦
  - 실패한 시도도 이유가 남아 다음 지시를 고칠 근거가 됨
- **남은 일:** Rust 버전은 프로젝트를 하나씩 넘겨 쓸 수 있고 기본은 아직 Go. 겹친 줄 확인, 여러 일감의 계획 파일, 현황 페이지는 Rust 버전에만 있음

<!-- archdeck:figure -->
<a href="README-diagrams/factory.svg#gh-light-mode-only"><img alt="software-factory 내부" src="README-diagrams/factory.svg"></a><a href="README-diagrams/factory.dark.svg#gh-dark-mode-only" style="display:none"><img alt="software-factory 내부" src="README-diagrams/factory.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig factory "software-factory 내부" box=row
cols a b c
rows r0 r1 r2 r3
node norm "llm-wiki" "규범, 실행 기록" icon=standard col=c row=r0
node issue "일감" "이슈" icon=contract col=a row=r1
node pick "1. 일감 접수" "빠진 절 확인" icon=sink col=b row=r1
node agent "2. 코딩 에이전트" "컨테이너 또는 호스트" icon=lucide:bot col=c row=r1
node verify "3. 검증" "보호 경로, 검증 명령" icon=quality col=c row=r2
node review "4. 리뷰" "설정하면 실행" icon=approve col=b row=r2
node pr "5. PR" "병합은 사람" icon=deploy col=a row=r2
node journal "저널" "모든 시도" icon=storage col=c row=r3
zone f "software-factory" kind=ours : pick agent verify review journal
issue -> pick
norm -> agent "규범, 기록" end=both k=rule
pick -> agent "맡김"
agent -> verify "변경"
verify -> agent "실패하면 다시" k=dlq
verify -> review "통과"
review -> pr "올림"
verify -> journal "단계마다 기록"
legend line data "진행"
legend line dlq "실패"
legend line rule "읽기와 쓰기"
```

</details>
<!-- /archdeck:figure -->

### ontology

[저장소](https://github.com/ai-workkit/ontology) · 일감, 실행, PR, 배포, 사람을 서로 이어 놓고 조회하는 도구

- **불편했던 일**
  - 「이 배포에 어떤 PR이 들어갔고 누가 승인했나」에 답하려면 GitHub, 배포 도구, 메신저를 차례로 뒤져야 함
  - 저장소마다 같은 대상을 다른 이름으로 부름
- **쓰는 곳:** 멈춘 일감 찾기. 장애와 관련된 배포와 PR 추적. 봇이 답의 근거를 찾을 때
- **자동으로 하는 일**
  - GitHub, Jira, Slack, 알림에서 같은 대상을 찾아 하나로 묶음
  - 객체 24종과 그 관계를 YAML 정의대로 검사
  - 봇이 할 수 있는 동작의 이름과 승인 조건을 한곳에서 관리
  - 봇의 제안을 받아 대상과 근거를 확인하고 bot-approval에 넘김
- **달라지는 점**
  - 흩어진 기록을 명령 한 번으로 조회
  - bot-guard는 ontology의 동작 정의를 버전 고정해 씀
- **남은 일:** 봇이 쓰는 API는 테스트와 로컬 연결까지 확인함. 배포한 환경에서는 써 보지 않음

<!-- archdeck:figure -->
<a href="README-diagrams/ontology.svg#gh-light-mode-only"><img alt="ontology 내부" src="README-diagrams/ontology.svg"></a><a href="README-diagrams/ontology.dark.svg#gh-dark-mode-only" style="display:none"><img alt="ontology 내부" src="README-diagrams/ontology.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig ontology "ontology 내부" box=row
cols a b c
rows r1 r2 r3 r4
node guard "bot-guard" "동작 정의를 고정해 씀" icon=key col=a row=r1
node defs "정의" "객체, 관계, 동작" icon=contract col=b row=r1
node src "GitHub, Jira, Slack" "이슈, PR, 스레드, 알림" icon=org col=a row=r2
node collect "수집기" "같은 대상끼리 묶음" icon=sink col=b row=r2
node store "객체 저장소" "PostgreSQL" icon=storage col=c row=r2
node approval "bot-approval" "승인과 서명" icon=approve col=a row=r3
node api "API" "질의와 제안 접수" icon=endpoint col=b row=r3
node use "사람" "질문" icon=person col=a row=r4
node cli "명령줄 조회" "저널이나 API, 읽기 전용" icon=lucide:terminal col=b row=r4
node journal "저널" "software-factory" icon=storage col=c row=r4
zone o "ontology" kind=ours : defs collect store api cli
defs -> guard "생성 파일"
src -> collect
defs -> collect "규칙" k=rule
collect -> store
store -> api "조회" k=rule
api -> approval "접수, 역할 확인" k=ctrl end=both
use -> cli
cli -> api "조회" k=rule
journal -> cli "읽기" k=rule
legend line data "흐름"
legend line rule "조회"
legend line ctrl "운영 전"
```

</details>
<!-- /archdeck:figure -->

### llm-wiki

[저장소](https://github.com/ai-workkit/llm-wiki) · 에이전트가 배운 것을 쌓고 사람이 고른 규칙과 지난 실행 기록을 다음 작업에 넣는 위키

- **불편했던 일**
  - 새 대화를 열 때마다 AI에게 같은 설명을 되풀이함
  - AI가 정리한 글은 근거가 사라지거나 오래돼도 티가 나지 않음
- **쓰는 곳:** software-factory의 작업 지침, work-bot의 업무 문서 검색
- **자동으로 하는 일**
  - 원본, 관찰, 규범의 세 층으로 나눠 저장
  - 근거 없는 글, 끊어진 링크, 재확인 기한이 지난 글을 검사기가 찾음
  - 실행 기록을 원본으로 들여옴
  - 병합된 코드 변경과 이어진 문서를 찾아 고칠 PR 초안 작성
- **달라지는 점**
  - 한 번 겪은 실수를 다음 작업의 지침으로 씀
  - Markdown 파일과 Python 도구로 돌아가 별도 DB 운영이 필요 없음
- **남은 일:** 실제 운영에서 나온 규범은 아직 0건. 병합 뒤 문서를 고치는 도구는 손으로 돌림

<!-- archdeck:figure -->
<a href="README-diagrams/wiki.svg#gh-light-mode-only"><img alt="llm-wiki 내부" src="README-diagrams/wiki.svg"></a><a href="README-diagrams/wiki.dark.svg#gh-dark-mode-only" style="display:none"><img alt="llm-wiki 내부" src="README-diagrams/wiki.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig wiki "llm-wiki 내부" box=row
cols a b c
rows r0 r1 r2
node lint "검사기" "근거, 링크, 기한" icon=quality col=c row=r0
node runs "1. 실행 기록" "software-factory" icon=storage col=a row=r1
node raw "2. 원본" "raw/, 고치지 않음" icon=file col=b row=r1
node obs "3. 관찰" "wiki/, 에이전트가 씀" icon=standard col=c row=r1
node norm "4. 규범" "norms/, 사람이 고름" icon=approve col=c row=r2
node next "5. 다음 작업" "software-factory" icon=pipeline col=b row=r2
zone w "llm-wiki" kind=ours : raw obs norm lint
runs -> raw "PR로 들임"
raw -> obs "근거"
lint -> obs "검사" k=rule
obs -> norm "사람 승인"
norm -> next "문맥"
legend line data "내용"
legend line rule "검사"
```

</details>
<!-- /archdeck:figure -->

## 데이터 파이프라인

### data-check

[저장소](https://github.com/ai-workkit/data-check) · Flink를 과거로 되돌리기 전에 Iceberg 테이블에 중복이 생기는지 진단하는 도구

- **불편했던 일**
  - Flink를 옛 savepoint에서 다시 시작했더니 이미 들어간 데이터가 한 번 더 쌓임
  - 작업은 정상으로 보이는데 테이블에 새 데이터가 들어오지 않아 원인을 하나씩 찾아야 함
  - 파이프라인 코드를 고치면 결과가 그대로인지 대시보드를 보고 짐작해야 함
- **쓰는 곳:** 잘못된 배포를 롤백하기 전. 테이블 갱신이 멈췄을 때. Flink SQL을 고치거나 DB를 다른 서버로 넘긴 뒤
- **자동으로 하는 일**
  - Iceberg 테이블의 기록과 Flink savepoint를 비교해 먼저 되돌릴 테이블의 시점을 찾음
  - savepoint부터 다시 읽을 Kafka 데이터가 남아 있는지 확인
  - 커밋이 멈춘 작업을 입력이 없는 경우와 막힌 경우로 나누고 막힌 원인을 찾음
  - 두 테이블을 키로 맞춰 빠진 행, 더 생긴 행, 중복, 달라진 값을 셈
- **달라지는 점**
  - 되돌리기 전에 중복이 생기는지 알 수 있음. 근거가 모자라면 판정 불가로 알림
  - 진단은 테이블과 Kafka, Flink를 읽기만 함. 되돌리기는 사람이 안내를 보고 실행
- **남은 일:** 테스트 환경의 Flink 2.1과 Iceberg 1.12로 확인한 단계. 큰 테이블과 실제 운영 환경에서는 써 보지 않음

<!-- archdeck:figure -->
<a href="README-diagrams/datacheck.svg#gh-light-mode-only"><img alt="data-check 내부" src="README-diagrams/datacheck.svg"></a><a href="README-diagrams/datacheck.dark.svg#gh-dark-mode-only" style="display:none"><img alt="data-check 내부" src="README-diagrams/datacheck.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig datacheck "data-check 내부" box=row
cols a b c
rows r1 r2 r3
node pg "원본 DB" "Postgres" icon=storage col=a row=r1
node lake "Iceberg 테이블" "바꾸기 전과 후" icon=storage col=a row=r2
node save "Flink와 Kafka" "savepoint, 작업 상태" icon=pipeline col=a row=r3
node comp "테이블 비교" "키로 맞춰 행마다" icon=quality col=b row=r1
node diag "진단" "되감기, 멈춘 커밋" icon=metrics col=b row=r3
node rep "보고" "통과, 실패, 판정 불가" icon=file col=c row=r2
zone d "data-check" kind=ours : comp diag rep
pg -> comp
lake -> comp
lake -> diag "커밋 기록"
save -> diag
comp -> rep "차이"
diag -> rep "할 일"
legend line data "흐름"
```

</details>
<!-- /archdeck:figure -->

### incident-check

[저장소](https://github.com/ai-workkit/incident-check) · AI에게 주는 규칙을 바꾸기 전후를 DB와 데이터 파이프라인 장애 문제로 비교하는 도구

- **불편했던 일**
  - 규칙 파일에 한 줄을 더한 뒤 AI의 답이 나아졌는지 나빠졌는지 알기 어려움
  - AI의 장애 분석은 그럴듯하게 읽혀서 맞았는지 가려내기 어려움
  - 비교할 때마다 같은 장애를 다시 일으켜야 함
- **쓰는 곳:** 장애 분석을 맡긴 AI의 규칙을 고칠 때. 내 시스템의 장애를 문제로 남길 때
- **자동으로 하는 일**
  - 장애 때의 DB 조회 결과, Kafka와 Flink 상태, 로그를 파일로 얼려 둠
  - AI에게 알림과 증거만 주고 원인, 근거, 조치를 받음
  - 정답과 맞는지, 근거로 댄 증거를 실제로 읽었는지 규칙 코드로 채점
  - 규칙을 바꾸기 전후의 정답과 위험한 조치를 비교해 나빠졌는지 판정. 종료 코드로 CI에서 막을 수 있음
  - 원하면 전후의 비용, 시간, 토큰, 읽은 증거 수도 나란히 보임
- **달라지는 점**
  - 장애 환경을 다시 띄우지 않고 같은 문제를 여러 번 풀게 할 수 있음
  - 서두르게 하는 규칙을 일부러 더해 재 보니 Haiku 5.5의 근거 있는 정답이 25번 중 25번에서 14번으로 줄어듦
- **남은 일:** 들어 있는 사례 14개는 직접 일으킨 장애와 그 증거를 일부만 남긴 문제. 실제 운영 장애로 만든 사례는 없음. 규칙의 작은 차이를 잡는지는 재지 않음

<!-- archdeck:figure -->
<a href="README-diagrams/incidentcheck.svg#gh-light-mode-only"><img alt="incident-check 내부" src="README-diagrams/incidentcheck.svg"></a><a href="README-diagrams/incidentcheck.dark.svg#gh-dark-mode-only" style="display:none"><img alt="incident-check 내부" src="README-diagrams/incidentcheck.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig incidentcheck "incident-check 내부" box=row
cols a b c
rows r1 r2 r3
node sys "장애가 난 시스템" "DB, Kafka, Flink, Iceberg" icon=storage col=a row=r1
node ai "문제를 푸는 AI" "Claude Code, Codex 등" icon=lucide:bot col=a row=r2
node rec "증거 모으기" "읽기만 함" icon=clean col=b row=r1
node srv "문제 내기" "MCP 도구 4개" icon=platform col=b row=r2
node sc "채점과 비교" "규칙 코드만" icon=quality col=b row=r3
node cs "사례" "증거와 정답 파일" icon=file col=c row=r1
node rep "결과" "나빠졌는지 판정" icon=file col=c row=r3
zone i "incident-check" kind=ours : rec srv sc cs rep
sys -> rec
rec -> cs "증거"
cs -> srv "증거만"
srv -> ai "증거"
ai -> srv "답"
srv -> sc "호출 기록"
cs -> sc "정답"
sc -> rep
legend line data "흐름"
```

</details>
<!-- /archdeck:figure -->

## 업무 봇

다섯 봇의 권한은 읽기와 제안까지임. review-bot만 PR 댓글과 자기 규칙을 고치는 PR을 직접 올림. 이슈 생성이나 배포 승격은 사람이 승인한 뒤 bot-guard가 실행함. 제안부터 실행까지는 로컬에서 가짜 GitHub와 Slack으로 확인했고 실제 서비스에는 아직 연결하지 않음.

### review-bot

[저장소](https://github.com/ai-workkit/review-bot) · 여러 저장소가 함께 쓰는 PR 리뷰 봇

- **불편했던 일**
  - AI 리뷰는 틀린 지적과 같은 말의 반복이 섞여 사람이 다시 걸러야 함
  - 지적이 실제로 도움이 됐는지 확인할 기록이 없음
- **쓰는 곳:** PR을 열었을 때. push하기 전에 내 커밋을 볼 때. 리뷰 프롬프트나 모델을 바꾸기 전에 비교할 때
- **자동으로 하는 일**
  - 한 모델이 문제를 찾고 다른 모델이 근거 줄과 반례를 확인
  - 규칙 코드가 파일 내용과 테스트 기록을 대조해 등급을 정함
  - push하기 전의 내 커밋은 모델 키 없이 쓰던 코딩 에이전트로 리뷰
  - 병합 14일, 30일, 90일 뒤 revert와 후속 수정을 보고 다시 채점
- **달라지는 점**
  - PR 작성자는 근거가 확인된 지적만 읽음. PR 댓글 게시는 설정으로 켬
  - 프롬프트와 모델 교체를 정답 PR 세트의 결과로 정함
- **남은 일:** PR 리뷰는 실제 모델 연결 전. 다시 채점할 기록은 매주 자동으로 모으고 지적이 맞았는지는 사람이 확인

<!-- archdeck:figure -->
<a href="README-diagrams/review.svg#gh-light-mode-only"><img alt="review-bot 내부" src="README-diagrams/review.svg"></a><a href="README-diagrams/review.dark.svg#gh-dark-mode-only" style="display:none"><img alt="review-bot 내부" src="README-diagrams/review.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig review "review-bot 내부" box=row
cols a b c
rows r1 r2 r3
node pr "1. PR" "바뀐 코드" icon=contract col=a row=r1
node test "2. 테스트" "비밀값 없음" icon=quality col=b row=r1
node find "2. 지적 모델" "모델 연결 전" icon=lucide:bot col=a row=r2 st=plan
node verify "3. 검증 모델" "모델 연결 전" icon=lucide:bot col=b row=r2 st=plan
node rule "4. 규칙 코드" "파일과 대조" icon=clean col=c row=r2
node out "5. 실행 요약" "작성자가 읽음" icon=screen col=c row=r3
node score "6. 다시 채점" "매주 기록 수집" icon=metrics col=b row=r3
zone r "review-bot" kind=ours : test find verify rule out score
pr -> test k=ctrl
pr -> find k=ctrl
find -> verify "지적"
test -> verify "기록"
verify -> rule "주장"
rule -> out "통과한 지적"
out -> score "병합 뒤" k=ctrl
legend line data "흐름"
legend line ctrl "운영 전"
legend st plan "계획"
```

</details>
<!-- /archdeck:figure -->

### deploy-check

[저장소](https://github.com/ai-workkit/deploy-check) · 배포 직후 기존 기능이 새 버전에서도 되는지 확인하는 봇

- **불편했던 일**
  - 배포할 때마다 주요 기능을 손으로 눌러 봐야 함
  - 배포에 들어간 PR을 모아 공지를 쓰는 일이 반복됨
- **쓰는 곳:** 새 버전을 올린 직후. 운영으로 승격하기 전
- **자동으로 하는 일**
  - 사람이 정한 기대값을 새 버전에 실행
  - 같은 요청을 기존 버전 둘과 새 버전에 보내 새 버전에서만 달라진 응답과 빠진 로그를 찾음. 비교할 응답 헤더는 요청 파일에서 고름
  - 새 버전이 쓴 데이터를 옛 버전이 읽을 수 있는지 버리는 DB에서 확인
  - 두 버전 사이에 병합된 PR로 배포 노트 작성
- **달라지는 점**
  - 사람은 달라진 응답만 보고 승격 여부를 정함
  - 실패하면 관련 있어 보이는 PR이 함께 나와 원인을 좁히기 쉬움
- **남은 일:** 데모 서비스로 확인하는 단계. 실제 서비스의 기대값은 없음. 배포 이벤트를 받는 코드는 있고 실제 클러스터에서는 돌려 보지 않음

<!-- archdeck:figure -->
<a href="README-diagrams/deploycheck.svg#gh-light-mode-only"><img alt="deploy-check 내부" src="README-diagrams/deploycheck.svg"></a><a href="README-diagrams/deploycheck.dark.svg#gh-dark-mode-only" style="display:none"><img alt="deploy-check 내부" src="README-diagrams/deploycheck.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig deploycheck "deploy-check 내부" box=row
cols a b c
rows r0 r1 r2 r3
node expect "기대값" "사람만 바꿈" icon=contract col=c row=r0 st=plan
node push "배포 이벤트" "설정 저장소 push" icon=deploy col=a row=r1
node job "확인 작업" "한 번 쓰고 지움" icon=pipeline col=b row=r1
node run "기대값 실행" "Hurl" icon=quality col=c row=r1
node merged "병합된 PR" "GitHub" icon=org col=a row=r2
node rep "보고와 배포 노트" "PR 번호로 근거" icon=file col=b row=r2
node comp "버전 비교" "따로 실행" icon=clean col=c row=r2
node appr "ontology" "접수 뒤 bot-approval" icon=graph col=b row=r3
zone d "deploy-check" kind=ours : expect job run comp rep
push -> job k=ctrl
expect -> run
job -> run
run -> rep "판정"
comp -> rep "차이"
merged -> rep
rep -> appr "승격 제안" k=ctrl
legend line data "흐름"
legend line ctrl "운영 전"
legend st plan "계획"
```

</details>
<!-- /archdeck:figure -->

### ui-qa

[저장소](https://github.com/ai-workkit/ui-qa) · 고객 화면을 브라우저로 직접 조작해 확인하는 봇

- **불편했던 일**
  - 화면 테스트를 사람이 반복하고 증거 화면도 따로 모아야 함
  - 버튼 이름만 바뀌어도 자동 테스트가 깨짐
  - AI에게 테스트 수리를 맡기면 기대값을 낮춰 통과시킬 수 있음
- **쓰는 곳:** 화면을 바꾼 뒤의 회귀 확인. 기획 문서에서 테스트를 만들 때
- **자동으로 하는 일**
  - 기획 문서로 테스트 초안을 만들고 근거가 없는 내용은 따로 표시
  - 화면 결과를 서버 기록과 대조해 통과, 실패, 판정 불가로 나눔
  - 원하면 통과한 테스트에서도 화면의 JavaScript 오류를 찾아 「확인 필요」로 표시
  - 깨진 테스트의 버튼 찾는 방법을 고쳐 제안. 기대값 변경은 실패로 처리
- **달라지는 점**
  - 사람은 초안 승인과 실패 확인에 시간을 씀
  - 영상과 실행 과정이 남아 실패를 다시 재현하는 수고가 줄어듦
- **남은 일:** 데모 상점으로 확인하는 단계. 실제 모델로 테스트를 고치는 일은 돌려 보지 않음. Temporal에서 일을 받는 전용 워커는 코드까지 있고 배포하지 않음

<!-- archdeck:figure -->
<a href="README-diagrams/uiqa.svg#gh-light-mode-only"><img alt="ui-qa 내부" src="README-diagrams/uiqa.svg"></a><a href="README-diagrams/uiqa.dark.svg#gh-dark-mode-only" style="display:none"><img alt="ui-qa 내부" src="README-diagrams/uiqa.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig uiqa "ui-qa 내부" box=row
cols a b c
rows r1 r2 r3 r4
node spec "1. 기획 문서" icon=file col=a row=r1
node draft "2. 테스트 초안" "모델 호출은 손으로" icon=contract col=b row=r1
node ok "3. 사람 승인" icon=approve col=c row=r1
node log "서버 기록" icon=storage col=a row=r2
node judge "5. 판정" "기록과 대조" icon=quality col=b row=r2
node run "4. 화면 실행" "Playwright" icon=screen col=c row=r2
node ev "6. 증거" "영상, 실행 과정" icon=file col=b row=r3
node why "원인 분류" "실패만" icon=clean col=c row=r3
node heal "수리 제안" "선택자만, 손으로 실행" icon=lucide:wrench col=c row=r4
zone u "ui-qa" kind=ours : ok draft judge run ev why heal
spec -> draft
draft -> ok
ok -> run "승인한 것만"
run -> judge "결과"
log -> judge "요청"
judge -> ev "보관"
judge -> why "실패" k=dlq
why -> heal k=ctrl
legend line data "흐름"
legend line dlq "실패"
legend line ctrl "운영 전"
```

</details>
<!-- /archdeck:figure -->

### ops-board

[저장소](https://github.com/ai-workkit/ops-board) · 관측 데이터에서 고칠 곳과 막을 공격을 찾아 제안하는 봇

- **불편했던 일**
  - 항상 느린 API는 경보가 울리지 않아 아무도 고치지 않음
  - 쓸모없는 알림이 쌓여 중요한 알림이 묻힘
- **쓰는 곳:** 매주 성능 개선 거리를 고를 때. 알림을 정리할 때. 공격으로 보이는 접근이 늘 때
- **자동으로 하는 일**
  - API마다 시간대별 응답 시간을 쌓아 계속 느린 곳을 찾음
  - 느린 구간, 차례로 부르는 호출, 캐시 손실을 근거로 첨부
  - 알림 투표를 모아 끌 알림을 제안
  - 의심스러운 IP의 차단을 제안. 두 사람이 승인해야 실행
  - 경보 규칙을 바꾸기 전에 지난 지표로 놓치는 장애와 줄어드는 알림을 계산
- **달라지는 점**
  - 대시보드를 뒤지는 일이 후보 목록 검토로 바뀜
  - 이슈에 근거가 붙어 있어 조사부터 다시 할 필요가 적음
- **남은 일:** 로컬 데모 환경에서 확인하는 단계. 차단과 이슈 제안은 승인을 거쳐 한 번만 실행되는 것까지 로컬에서 확인함. bot-runtime의 처리기는 운영 워커에 등록하지 않음. 실제 운영 지표로는 써 보지 않음

<!-- archdeck:figure -->
<a href="README-diagrams/opsboard.svg#gh-light-mode-only"><img alt="ops-board 내부" src="README-diagrams/opsboard.svg"></a><a href="README-diagrams/opsboard.dark.svg#gh-dark-mode-only" style="display:none"><img alt="ops-board 내부" src="README-diagrams/opsboard.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig opsboard "ops-board 내부" box=row
cols a b c
rows r0 r1 r2 r3
node prom "Prometheus" "오류 지표" icon=metrics col=c row=r0
node span "span 파일" "OpenTelemetry" icon=file col=a row=r1
node sketch "시간대별 누적" "응답 시간 분포" icon=storage col=b row=r1
node rule "규칙" "늘 느림, 오류 증가" icon=clean col=c row=r1
node board "후보 화면" "읽기 전용" icon=screen col=b row=r2
node ev "근거" "Tempo의 느린 구간" icon=graph col=c row=r2
node access "접근 기록" "게이트웨이" icon=gateway col=a row=r3
node block "공격 탐지" "5분 단위" icon=alarm col=b row=r3
node appr "ontology" "접수 뒤 bot-approval" icon=graph col=c row=r3
zone o "ops-board" kind=ours : sketch rule board ev block
span -> sketch
sketch -> rule
prom -> rule
rule -> ev "후보"
ev -> board
access -> block
ev -> appr "이슈 제안" k=ctrl
block -> appr "차단 제안" k=ctrl
legend line data "흐름"
legend line ctrl "운영 전"
```

</details>
<!-- /archdeck:figure -->

### work-bot

[저장소](https://github.com/ai-workkit/work-bot) · 메신저의 업무 질문에 근거를 붙여 답하는 봇

- **불편했던 일**
  - 같은 질문이 반복되고 담당자는 하던 일을 멈추고 답함
  - AI가 모르는 내용도 아는 것처럼 답하면 다시 확인해야 함
- **쓰는 곳:** 이슈 진행 상황, 문서 위치, 코드 동작을 메신저에서 물을 때
- **자동으로 하는 일**
  - 질문을 이슈 조회, 위키 검색, 코드 조사로 나눔. 확신이 낮으면 되물음
  - 읽기 전용으로 찾아 「확인한 것, 못 한 것, 근거」로 답함
  - 사람이 누른 버튼으로 답을 채점하고 주간 보고 작성
- **달라지는 점**
  - 담당자는 봇이 못 찾은 질문에 집중
  - 답마다 근거 링크가 있어 바로 확인 가능
- **남은 일:** bot-runtime에 연결했고 봇은 꺼 둠. 질문을 받아 답을 올리는 것까지 가짜 Slack으로 확인함. 코드 조사를 에이전트에 맡기는 길은 bot-runtime에 있고 work-bot에서는 켜지 않음. 아침 현황판은 파일로 만들 수 있고 게시할 곳은 정하지 않음

<!-- archdeck:figure -->
<a href="README-diagrams/workbot.svg#gh-light-mode-only"><img alt="work-bot 내부" src="README-diagrams/workbot.svg"></a><a href="README-diagrams/workbot.dark.svg#gh-dark-mode-only" style="display:none"><img alt="work-bot 내부" src="README-diagrams/workbot.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig workbot "work-bot 내부" box=row
cols a b c
rows r1 r2 r3 r4
node msg "질문" "메신저" icon=person col=a row=r1
node route "길 고르기" "규칙, 모델은 연결 전" icon=clean col=b row=r1
node ask "되묻기" "확신이 낮을 때" icon=alarm col=c row=r1
node issue "이슈 조회" "ontology" icon=contract col=a row=r2
node wiki "위키 검색" "llm-wiki" icon=standard col=b row=r2
node code "코드 조사" "읽기 전용 에이전트" icon=lucide:bot col=c row=r2 st=plan
node card "답 카드" "확인한 것, 못 한 것, 근거" icon=screen col=b row=r3
node score "채점" "사람의 버튼" icon=metrics col=b row=r4
zone w "work-bot" kind=ours : route ask issue wiki code card score
msg -> route k=ctrl
route -> ask
route -> issue
route -> wiki
route -> code k=ctrl
issue -> card
wiki -> card
code -> card k=ctrl
card -> score "반응" k=ctrl
legend line data "흐름"
legend line ctrl "운영 전"
legend st plan "계획"
```

</details>
<!-- /archdeck:figure -->

## 봇 공용 기반

### bot-runtime

[저장소](https://github.com/ai-workkit/bot-runtime) · 봇을 정의 파일 하나로 올려 함께 돌리는 실행 환경

- **불편했던 일**
  - 봇을 만들 때마다 서버, 이벤트 수신, 중복 처리, 재시도를 다시 만들어야 함
  - 봇이 늘면 토큰과 비용을 누가 얼마나 쓰는지 알기 어려움
- **쓰는 곳:** Slack, GitHub, Jira의 이벤트로 움직이는 모든 봇
- **자동으로 하는 일**
  - 이벤트의 서명과 중복을 확인하고 맡을 봇에 전달
  - 봇마다 동시 실행 수, 하루 실행 수, 토큰, 비용의 상한 적용
  - 중간에 끊긴 실행을 Temporal이 이어서 처리
- **달라지는 점**
  - 새 봇은 정의와 고유한 판단만 만들면 됨
  - 비용 상한과 기록 방식을 한곳에서 바꿈
- **남은 일:** 제안을 내고 승인 카드를 올리는 연결까지 가짜 Slack과 온톨로지로 확인함. 실제 Slack 앱과 모델 연결, 이미지 발행이 남음

<!-- archdeck:figure -->
<a href="README-diagrams/runtime.svg#gh-light-mode-only"><img alt="bot-runtime 내부" src="README-diagrams/runtime.svg"></a><a href="README-diagrams/runtime.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-runtime 내부" src="README-diagrams/runtime.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig runtime "bot-runtime 내부" box=row
cols a b c d
rows r1 r2 r3 r4
node ev "Slack · GitHub · Jira" icon=org col=a row=r1
node gw "1. 관문" "서명, 중복 확인" icon=gateway col=b row=r1
node inbox "2. 받은 이벤트" "PostgreSQL" icon=storage col=c row=r1
node onto "ontology" "제안을 받아 승인 요청" icon=graph col=d row=r2
node appr "bot-approval" "승인 처리" icon=approve col=a row=r2
node disp "3. 디스패처" "맡을 봇 고르기" icon=pipeline col=c row=r2
node pub "6. 게시기" "원래 자리로만" icon=screen col=b row=r4
node worker "5. 공용 워커" "실행 수와 비용 상한" icon=server col=b row=r3
node queue "4. 작업 큐" "Temporal" icon=topic col=c row=r3
node rec "bot-record" "실행 기록" icon=metrics col=a row=r3
node def "봇 정의" "권한, 도구, 상한" icon=contract col=b row=r2
zone r "bot-runtime" kind=ours : gw inbox disp queue worker pub def
ev -> gw k=ctrl
gw -> inbox "저장"
inbox -> disp
disp -> queue "작업"
queue -> worker
def -> disp k=rule
worker -> pub "답"
gw -> appr "버튼" k=ctrl
worker -> rec k=ctrl
disp -> onto "제안" k=ctrl
legend line data "흐름"
legend line rule "참고"
legend line ctrl "운영 전"
```

</details>
<!-- /archdeck:figure -->

### bot-approval

[저장소](https://github.com/ai-workkit/bot-approval) · 봇이 제안한 일을 사람이 승인했는지 확인하고 서명하는 저장소

- **불편했던 일**
  - 봇에 권한을 주면 사고가 걱정되고 권한을 빼면 사람이 모든 일을 직접 해야 함
  - 메신저의 「승인」 한마디로는 누가 어느 버전을 승인했는지 확인하기 어려움
- **쓰는 곳:** 이슈 생성, 배포 승격, 알림 끄기, IP 차단처럼 실제로 무언가 바뀌는 일
- **자동으로 하는 일**
  - 버튼을 누른 순간 승인 권한을 다시 확인
  - 자기 제안의 승인을 거절하고 위험한 일은 두 사람의 승인을 받음
  - 승인을 기한에 묶어 한 번만 쓰게 함
- **달라지는 점**
  - 사람은 내용을 보고 버튼만 누름
  - 승인 기록이 서명된 문서로 남아 나중에 확인 가능
- **남은 일:** 승인 문서를 bot-guard에 자동으로 넘기기, 실행 결과 알림, 이미지 발행

<!-- archdeck:figure -->
<a href="README-diagrams/approval.svg#gh-light-mode-only"><img alt="bot-approval 내부" src="README-diagrams/approval.svg"></a><a href="README-diagrams/approval.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-approval 내부" src="README-diagrams/approval.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig approval "bot-approval 내부" box=row
cols a b c
rows r1 r2 r3
node bot "1. 봇" "bot-runtime이 제출" icon=server col=a row=r1
node onto "2. ontology" "제안 원본" icon=graph col=b row=r1
node gate "3. 제안 접수" "ID를 받아 고정" icon=sink col=c row=r1
node human "4. 승인자" "버튼, bot-runtime 전달" icon=person col=a row=r2
node rule "5. 승인 규칙" "권한, 인원, 기한" icon=clean col=b row=r2
node state "승인 상태" "SQLite, PostgreSQL" icon=storage col=c row=r2
node guard "7. bot-guard" "실행" icon=key col=a row=r3
node sign "6. 서명" "ed25519" icon=key col=b row=r3
zone a "bot-approval" kind=ours : gate rule state sign
bot -> onto "제안" k=ctrl
onto -> gate "접수" k=ctrl
gate -> state "저장"
human -> rule "승인" k=ctrl
rule -> state "대조" k=rule
rule -> sign "조건 충족"
sign -> guard "승인 문서" k=ctrl
legend line data "흐름"
legend line rule "확인"
legend line ctrl "운영 전"
```

</details>
<!-- /archdeck:figure -->

### bot-guard

[저장소](https://github.com/ai-workkit/bot-guard) · 승인된 일만 실행하는 Rust 실행기. 이슈 생성, 배포 승격 같은 변경의 토큰은 이 저장소만 씀

- **불편했던 일**
  - 봇마다 변경 토큰을 나눠 주면 하나만 뚫려도 피해가 커짐
  - 에이전트가 읽은 글에 숨은 지시를 따라 엉뚱한 명령을 실행할 수 있음
- **쓰는 곳:** 승인된 변경의 실행. 외부 글과 코드를 읽는 에이전트의 격리
- **자동으로 하는 일**
  - 서명, 기한, 허용 목록을 확인하고 한 번만 실행
  - 실행한 결과를 다시 읽어 실제로 바뀌었는지 확인
  - 에이전트를 토큰 없이 정해진 폴더와 네트워크 안에서 실행
- **달라지는 점**
  - 토큰 관리와 보안 검토를 저장소 하나에 모음
  - 새 봇을 더해도 변경 권한은 늘지 않음
- **남은 일:** 승인 문서는 아직 명령에 파일로 넘겨야 함. IP 차단은 차단 목록 파일까지 확인했고 실제 게이트웨이는 정하지 않음. 실제 토큰으로는 돌려 보지 않음

<!-- archdeck:figure -->
<a href="README-diagrams/guard.svg#gh-light-mode-only"><img alt="bot-guard 내부" src="README-diagrams/guard.svg"></a><a href="README-diagrams/guard.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-guard 내부" src="README-diagrams/guard.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig guard "bot-guard 내부" box=row
cols a b c
rows r1 r2 r3 r4
node onto "ontology" "동작 정의, 버전 고정" icon=graph col=b row=r1
node doc "승인 문서" "bot-approval" icon=contract col=a row=r2
node exec "실행기" "서명, 허용 목록, 1회" icon=key col=b row=r2
node ext "외부 시스템" "GitHub, 경보, 설정 저장소" icon=org col=c row=r3
node rec "실행 기록" "bot-record 형식" icon=metrics col=c row=r2
node agent "에이전트" "토큰 없음" icon=lucide:bot col=a row=r3
node box "샌드박스" "폴더와 네트워크 제한" icon=approve col=b row=r3
node proxy "읽기 프록시" "허용한 조회만" icon=gateway col=b row=r4
zone g "bot-guard" kind=ours : exec box proxy
onto -> exec
doc -> exec k=ctrl
exec -> ext "실행, 확인" k=ctrl
exec -> rec "JSON"
agent -> box "안에서 실행"
box -> proxy "읽기" k=rule
proxy -> ext "조회" k=ctrl
legend line data "흐름"
legend line rule "읽기"
legend line ctrl "운영 전"
```

</details>
<!-- /archdeck:figure -->

### bot-record

[저장소](https://github.com/ai-workkit/bot-record) · 봇의 실행을 같은 형식으로 남기고 다시 채점하는 기록 저장소

- **불편했던 일**
  - 봇이 쓸모 있는지를 느낌으로 판단하게 됨
  - 기록이 빠진 실행은 문제가 없었던 것처럼 보임
- **쓰는 곳:** 봇의 정확도 비교. 봇을 계속 쓸지 정할 때. 빠진 실행을 찾을 때
- **자동으로 하는 일**
  - 실행, 제안, 판정을 공통 형식으로 저장
  - 봇을 부른 수와 기록된 수를 날마다 대조
  - 봇마다 주간 실행 수, 토큰, 비용을 더하는 명령
  - 병합, revert, 채택 결과로 봇의 판정을 다시 채점
- **달라지는 점**
  - 서로 다른 봇을 같은 기준으로 비교
  - 잘 맞는 봇에 일을 더 맡기고 틀리는 봇은 고칠 근거가 생김
- **남은 일:** 대조 명령은 있고 날마다 자동으로 돌리는 구성은 없음. 사람의 결과가 쌓인 운영 기록도 아직 없음

<!-- archdeck:figure -->
<a href="README-diagrams/record.svg#gh-light-mode-only"><img alt="bot-record 내부" src="README-diagrams/record.svg"></a><a href="README-diagrams/record.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-record 내부" src="README-diagrams/record.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig record "bot-record 내부" box=row
cols a b c
rows r1 r2 r3 r4
node bots "bot-runtime" "bot-approval도 전송" icon=server col=a row=r1
node schema "공통 형식" "실행, 제안, 판정" icon=contract col=b row=r1
node otel "기록 내보내기" "OpenTelemetry" icon=pipeline col=c row=r1
node sf "software-factory" "저널 변환" icon=file col=a row=r2
node call "호출 기록" "bot-runtime이 만듦" icon=file col=b row=r2
node recon "일일 대조" "빠진 기록 찾기" icon=quality col=b row=r3
node lf "Langfuse" "기록 저장, 따로 설치" icon=storage col=c row=r3
node score "다시 채점" "판정 함수" icon=metrics col=b row=r4
node result "사람의 결과" "병합, revert, 채택" icon=person col=a row=r4
zone r "bot-record" kind=ours : schema otel lf call recon score
bots -> schema "실행" k=ctrl
sf -> schema
schema -> otel
otel -> lf k=ctrl
call -> recon k=ctrl
lf -> recon k=ctrl
result -> score k=ctrl
lf -> score "봇의 판정" k=ctrl
legend line data "흐름"
legend line ctrl "운영 전"
```

</details>
<!-- /archdeck:figure -->

### bot-deploy

[저장소](https://github.com/ai-workkit/bot-deploy) · 봇이 쓸 DB, Temporal, 관측 도구를 쿠버네티스, 일반 서버, 개인 맥에 올리는 배포 저장소

- **불편했던 일**
  - 환경마다 설치 방법이 다르면 개인 맥에서 되던 봇이 서버에서 멈춤
  - DB 백업은 복구해 보기 전까지 쓸 수 있는지 모름
- **쓰는 곳:** 봇 플랫폼의 첫 설치와 버전 올리기. 개인 맥에서 미리 돌려 볼 때
- **자동으로 하는 일**
  - 같은 이미지와 설정 이름으로 세 환경에 배포
  - 환경 사이의 값이 허용한 만큼만 다른지 검사
  - PostgreSQL과 Temporal의 백업, 복구 확인, 경보를 함께 설치
- **달라지는 점**
  - 개인 맥에서 확인한 구성을 서버에서도 그대로 씀
  - 장애가 나면 정해 둔 복구 절차를 따름
- **남은 일:** 봇 서비스의 차트는 bot-runtime과 bot-approval에 있고 이 저장소의 배포 대상에는 아직 없음. Argo CD로 실제 클러스터에 적용하는 확인은 남아 있음

<!-- archdeck:figure -->
<a href="README-diagrams/deploy.svg#gh-light-mode-only"><img alt="bot-deploy 내부" src="README-diagrams/deploy.svg"></a><a href="README-diagrams/deploy.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-deploy 내부" src="README-diagrams/deploy.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig deploy "bot-deploy 내부" box=row
cols a b c
rows r1 r2 r3 r4
node bots "봇 서비스" "배포 대상 추가 전" icon=server col=a row=r1 st=plan
node helm "Helm" "DB, Temporal, 관측" icon=deploy col=b row=r1
node k8s "쿠버네티스" icon=org col=c row=r1
node ver "버전 표" "이미지와 차트 고정" icon=contract col=a row=r2
node check "일치 검사" "CI, 환경별 차이" icon=quality col=b row=r2
node comp "Docker Compose" "DB, Temporal, 관측" icon=deploy col=b row=r3
node srv "일반 서버" icon=server col=c row=r3
node mac "개인 맥" icon=screen col=c row=r4
zone d "bot-deploy" kind=ours : ver check helm comp
bots -> helm k=ctrl
ver -> check
helm -> check "대조" k=rule
comp -> check "대조" k=rule
helm -> k8s "배포"
comp -> srv "배포"
comp -> mac
legend line data "흐름"
legend line rule "검사"
legend line ctrl "운영 전"
legend st plan "계획"
```

</details>
<!-- /archdeck:figure -->

---

설치용 저장소: [homebrew-jangseung](https://github.com/ai-workkit/homebrew-jangseung), [homebrew-tap](https://github.com/ai-workkit/homebrew-tap)(kkaebi), [scoop-bucket](https://github.com/ai-workkit/scoop-bucket)(kkaebi). 그림 도구: [archdeck](https://github.com/dj258255/archdeck)

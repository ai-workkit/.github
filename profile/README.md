# bot-loop

AI에게 실제 업무를 맡길 때 필요한 도구를 만듭니다. AI가 한 일은 「다 했습니다」라는 말 대신 실제 결과로 확인하고, 되돌리기 어려운 일은 사람이 승인한 것만 실행합니다.

## 전체 구조

사람이 일을 맡기는 길은 둘입니다. 개발 일은 장승과 software-factory가 맡고, 리뷰·배포 확인·문의 같은 반복 업무는 봇이 맡습니다. 한 일은 모두 기록으로 남기고, 사람이 고른 규칙만 다음 일에 다시 씁니다.

<!-- archdeck:figure -->
<a href="README-diagrams/overview.svg#gh-light-mode-only"><img alt="bot-loop 전체 구조" src="README-diagrams/overview.svg"></a><a href="README-diagrams/overview.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-loop 전체 구조" src="README-diagrams/overview.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig overview "bot-loop 전체 구조" box=row
cols ask do check act keep
rows r1 r2 r3 r4 r5
node person   "사람" "일을 맡기고 승인" col=ask row=r2 icon=person
node event    "Slack · GitHub · Jira" "질문, PR, 배포" col=ask row=r4 icon=org
node kkaebi   "kkaebi" "터미널" col=ask row=r1 icon=screen
node jangseung "jangseung" "에이전트 작업대" col=do row=r1 icon=platform
node factory  "software-factory" "일감을 PR로" col=do row=r2 icon=pipeline
node runtime  "bot-runtime" "봇 실행" col=do row=r4 icon=server
node bots     "업무 봇 다섯" "리뷰, 배포, 화면, 관측, 문의" col=check row=r4 icon=quality
node approval "bot-approval" "사람 승인과 서명" col=check row=r3 icon=approve
node guard    "bot-guard" "승인한 것만 실행" col=act row=r3 icon=key
node pr       "검증된 PR" "병합은 사람" col=act row=r1 icon=contract
node record   "bot-record" "기록과 다시 채점" col=act row=r4 icon=metrics
node ontology "ontology" "기록을 이어서 조회" col=keep row=r3 icon=graph
node wiki     "llm-wiki" "다음 일에 쓸 규칙" col=keep row=r2 icon=standard
person -> kkaebi k=ctrl
kkaebi -> jangseung "작업 요청" k=ctrl
person -> factory "일감" k=ctrl
jangseung -> pr "게이트 통과"
factory -> pr "검증 통과"
event -> runtime "이벤트" k=evt
runtime -> bots "작업" k=ctrl
bots -> approval "제안" k=evt
approval -> guard "서명한 승인" k=ctrl
bots -> record "실행 기록" k=met
guard -> record "실행 결과" k=met
guard -> ontology "허용된 동작" k=rule
record -> ontology "봇 기록" k=met
wiki -> factory "규범" k=rule
legend line ctrl "지시"
legend line evt "이벤트, 제안"
legend line data "결과물"
legend line met "기록"
legend line rule "참고"
```

</details>
<!-- /archdeck:figure -->

## 지금 상태

| 묶음 | 저장소 | 상태 |
|---|---|---|
| 직접 쓰는 도구 | [jangseung](#jangseung), [kkaebi](#kkaebi) | 설치해서 쓸 수 있음. 1.0 전 |
| 일감에서 PR까지 | [software-factory](#software-factory), [ontology](#ontology), [llm-wiki](#llm-wiki) | 명령줄 도구로 쓸 수 있음 |
| 업무 봇 | [review-bot](#review-bot), [deploy-check](#deploy-check), [ui-qa](#ui-qa), [ops-board](#ops-board), [work-bot](#work-bot) | 개발 중. 상시 운영 전 |
| 봇 공용 기반 | [bot-runtime](#bot-runtime), [bot-approval](#bot-approval), [bot-guard](#bot-guard), [bot-record](#bot-record), [bot-deploy](#bot-deploy) | 개발 중. 상시 운영 전 |

## 직접 쓰는 도구

### jangseung

[저장소](https://github.com/bot-loop/jangseung) · 여러 AI 코딩 에이전트를 한 터미널에서 돌리고, 검증을 통과한 변경만 남깁니다.

- 세션마다 따로 떼어 낸 Git 작업 폴더와 Docker 샌드박스를 줍니다.
- 에이전트가 끝났다고 하면 서비스를 다시 띄우고 API 계약, 화면, 테스트를 직접 확인합니다.
- 통과한 변경은 체크포인트로 남기고, 실패한 변경은 되돌립니다.
- 작업대에서 답을 기다리는 세션, 실패, 토큰과 구독 사용량을 함께 봅니다.
- **아직:** Claude Code를 지원하고, 다른 CLI는 실험 단계입니다.

<!-- archdeck:figure -->
<a href="README-diagrams/jangseung.svg#gh-light-mode-only"><img alt="jangseung 내부" src="README-diagrams/jangseung.svg"></a><a href="README-diagrams/jangseung.dark.svg#gh-dark-mode-only" style="display:none"><img alt="jangseung 내부" src="README-diagrams/jangseung.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig jangseung "jangseung 내부" box=row
cols a b c d
rows r1 r2
node user "사람" "요청과 확인" icon=person col=a row=r1
node desk "작업대" "세션 카드와 터미널" icon=screen col=b row=r1
node studio "스튜디오 서버" "세션 관리" icon=server col=c row=r1
node cli "AI 코딩 CLI" "세션마다 하나" icon=lucide:bot col=d row=r1
node work "작업 복사본" "Git, 샌드박스" icon=file col=d row=r2
node gate "검증 게이트" "재시작, 계약, 화면, 테스트" icon=quality col=c row=r2
node point "체크포인트" "통과한 변경만" icon=storage col=b row=r2
zone app "jangseung" kind=ours : desk studio cli work gate point
user -> desk k=ctrl
desk -> studio "요청" k=sync
studio -> cli "실행" k=ctrl
cli -> work "코드 수정"
work -> gate "끝났다고 할 때" k=evt
gate -> point "통과"
gate -> cli "실패 이유" k=dlq
legend line ctrl "지시"
legend line data "변경"
legend line dlq "실패"
```

</details>
<!-- /archdeck:figure -->

### kkaebi

[저장소](https://github.com/bot-loop/kkaebi) · Rust로 만든 터미널입니다. macOS가 중심이고 리눅스와 윈도우용도 있습니다.

- 한글을 조합하다가 글자가 사라지거나 옆 글자를 덮는 문제를 막습니다.
- AI 코딩 CLI가 보내는 「일하는 중, 기다림, 끝남」을 탭에 표시하고 알립니다.
- `btctl`로 탭을 열고 글을 넣고 화면을 읽는 일을 스크립트로 합니다.
- 붙여넣는 글에 숨은 제어 문자를 막고, 클립보드를 읽으려 하면 먼저 묻습니다.

<!-- archdeck:figure -->
<a href="README-diagrams/kkaebi.svg#gh-light-mode-only"><img alt="kkaebi 내부" src="README-diagrams/kkaebi.svg"></a><a href="README-diagrams/kkaebi.dark.svg#gh-dark-mode-only" style="display:none"><img alt="kkaebi 내부" src="README-diagrams/kkaebi.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig kkaebi "kkaebi 내부" box=row
node key "키보드" "한글 입력" icon=person
node prog "셸과 AI CLI" "글자와 상태 신호" icon=lucide:terminal
node script "스크립트" "btctl" icon=file
node app "앱" "창, 탭, 분할, 설정" icon=platform
node term "터미널 엔진" "글자와 화면 상태" icon=server
node draw "그리기" "GPU" icon=screen
zone k "kkaebi" kind=ours : app term draw
key -> app k=ctrl
script -> app "조종" k=ctrl
app -> prog "입력"
prog -> term "출력"
term -> draw "바뀐 줄"
legend line ctrl "조작"
legend line data "글자"
```

</details>
<!-- /archdeck:figure -->

## 일감에서 PR까지

### software-factory

[저장소](https://github.com/bot-loop/software-factory) · 일감을 받아 코딩 에이전트에게 맡기고, 검증을 통과한 것만 PR로 올립니다.

- 검증 명령은 대상 저장소가 `.factory.yaml`에 정합니다. 에이전트의 말이 아니라 종료 코드로 판정합니다.
- 에이전트가 판정 기준이나 CI 설정을 바꾸면 멈춥니다.
- Docker 방식에서는 push 권한이 있는 토큰을 에이전트에게 주지 않습니다.
- 모든 시도를 저널에 남기고, 병합은 사람이 합니다.
- **아직:** Go로 만든 것을 Rust로 옮기는 중입니다.

<!-- archdeck:figure -->
<a href="README-diagrams/factory.svg#gh-light-mode-only"><img alt="software-factory 내부" src="README-diagrams/factory.svg"></a><a href="README-diagrams/factory.dark.svg#gh-dark-mode-only" style="display:none"><img alt="software-factory 내부" src="README-diagrams/factory.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig factory "software-factory 내부" box=row
cols a b c d e f
rows r1 r2 r3
node issue "일감" "이슈" icon=contract col=a row=r2
node norm "규범" "llm-wiki" icon=standard col=c row=r1
node pick "일감 접수" "빠진 절 확인" icon=sink col=b row=r2
node agent "코딩 에이전트" "격리된 컨테이너" icon=lucide:bot col=c row=r2
node verify "검증" "저장소가 정한 명령" icon=quality col=d row=r2
node review "리뷰" "한 번 더 확인" icon=approve col=e row=r2
node pr "PR" "병합은 사람" icon=deploy col=f row=r2
node journal "저널" "모든 시도" icon=storage col=d row=r3
zone f "software-factory" kind=ours : pick agent verify review journal
issue -> pick k=evt
norm -> agent "문맥" k=rule
pick -> agent "맡김" k=ctrl
agent -> verify "변경"
verify -> review "통과"
review -> pr "올림"
verify -> journal "기록" k=met
legend line data "변경"
legend line met "기록"
legend line rule "참고"
```

</details>
<!-- /archdeck:figure -->

### ontology

[저장소](https://github.com/bot-loop/ontology) · 일감, 실행, PR, 배포, 사람을 객체와 관계로 이어 무슨 일이 있었는지 찾습니다.

- 객체 21종과 관계, 할 수 있는 동작을 YAML로 정의합니다.
- software-factory의 저널을 읽어 「올렸지만 병합되지 않은 실행」 같은 질문에 답합니다.
- 이슈 생성, 배포 승격, IP 차단처럼 허용된 동작의 이름과 조건을 한곳에 둡니다. 승인과 실행 저장소가 이 정의를 씁니다.
- **아직:** 동작은 제안까지만 합니다. 실행은 사람의 승인을 거쳐 bot-guard가 합니다.

<!-- archdeck:figure -->
<a href="README-diagrams/ontology.svg#gh-light-mode-only"><img alt="ontology 내부" src="README-diagrams/ontology.svg"></a><a href="README-diagrams/ontology.dark.svg#gh-dark-mode-only" style="display:none"><img alt="ontology 내부" src="README-diagrams/ontology.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig ontology "ontology 내부" box=row
cols a b c
rows r1 r2 r3 r4
node journal "저널" "software-factory" icon=storage col=c row=r4
node src "GitHub, 봇 기록" "일하는 흔적" icon=org col=a row=r2
node collect "수집기" "같은 대상끼리 묶음" icon=sink col=b row=r2
node defs "정의" "객체, 관계, 동작" icon=contract col=b row=r1
node store "객체 저장소" "PostgreSQL" icon=storage col=c row=r2
node api "조회 API" "권한 확인" icon=endpoint col=b row=r3
node cli "명령줄 조회" "저널 읽기 전용" icon=lucide:terminal col=b row=r4
node use "사람과 봇" "질문" icon=person col=a row=r3
zone o "ontology" kind=ours : collect defs store api cli
src -> collect
collect -> store
defs -> collect "규칙" k=rule
api -> store "조회" k=rule
use -> api k=sync
use -> cli k=sync
cli -> journal "읽기" k=rule
legend line data "저장"
legend line rule "읽기"
legend line sync "질문"
```

</details>
<!-- /archdeck:figure -->

### llm-wiki

[저장소](https://github.com/bot-loop/llm-wiki) · 에이전트가 배운 것을 쓰고, 다음 작업에 쓸 규칙은 사람이 고릅니다.

- 원본, 관찰, 규범의 세 층으로 나눕니다. 원본은 고치지 않습니다.
- 검사기가 근거 없는 글, 끊어진 링크, 원본이 바뀐 글을 찾습니다.
- 벡터 DB 없이 Markdown 파일과 검색 도구만 씁니다.
- **아직:** 실제 운영에서 나온 규범은 없습니다.

<!-- archdeck:figure -->
<a href="README-diagrams/wiki.svg#gh-light-mode-only"><img alt="llm-wiki 내부" src="README-diagrams/wiki.svg"></a><a href="README-diagrams/wiki.dark.svg#gh-dark-mode-only" style="display:none"><img alt="llm-wiki 내부" src="README-diagrams/wiki.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig wiki "llm-wiki 내부" box=row
cols a b c d e
rows r1 r2
node runs "실행 기록" "software-factory" icon=storage col=a row=r1
node raw "원본" "raw/, 고치지 않음" icon=file col=b row=r1
node obs "관찰" "wiki/, 에이전트가 씀" icon=standard col=c row=r1
node lint "검사기" "근거, 링크, 기한" icon=quality col=c row=r2
node norm "규범" "norms/, 사람이 고름" icon=approve col=d row=r1
node next "다음 작업" "문맥으로 들어감" icon=pipeline col=e row=r1
zone w "llm-wiki" kind=ours : raw obs norm lint
runs -> raw "모음"
raw -> obs "근거"
lint -> obs "검사" k=rule
obs -> norm "사람이 승인" k=ctrl
norm -> next
legend line data "내용"
legend line rule "검사"
legend line ctrl "승인"
```

</details>
<!-- /archdeck:figure -->

## 업무 봇

다섯 봇 모두 바꿀 권한이 없습니다. 확인한 결과와 제안만 내고, 판정은 모델이 아니라 규칙 코드가 합니다.

### review-bot

[저장소](https://github.com/bot-loop/review-bot) · 여러 저장소가 함께 쓰는 PR 리뷰 봇입니다.

- 한 모델이 문제를 찾고, 다른 모델이 근거 줄과 반례를 확인합니다.
- 규칙 코드가 그 주장을 파일 내용과 테스트 기록에 대조합니다.
- 병합된 뒤 14일, 30일, 90일에 되돌림과 후속 수정을 보고 지적이 맞았는지 다시 채점합니다.
- 댓글만 달고 병합을 막지 않습니다.
- **아직:** 실제 모델을 연결하기 전입니다.

<!-- archdeck:figure -->
<a href="README-diagrams/review.svg#gh-light-mode-only"><img alt="review-bot 내부" src="README-diagrams/review.svg"></a><a href="README-diagrams/review.dark.svg#gh-dark-mode-only" style="display:none"><img alt="review-bot 내부" src="README-diagrams/review.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig review "review-bot 내부" box=row
cols a b c d e
rows r1 r2 r3
node pr "PR" "바뀐 코드" icon=contract col=a row=r2
node test "테스트" "비밀값 없음" icon=quality col=b row=r1
node find "지적 모델" "문제 찾기" icon=lucide:bot col=b row=r2
node verify "검증 모델" "근거와 반례" icon=lucide:bot col=c row=r2
node rule "규칙 코드" "파일과 대조" icon=clean col=d row=r2
node out "리뷰 결과" "댓글만" icon=screen col=e row=r2
node score "다시 채점" "병합 뒤 90일까지" icon=metrics col=d row=r3
zone r "review-bot" kind=ours : test find verify rule score
pr -> test
pr -> find
find -> verify "지적"
test -> rule "기록"
verify -> rule "주장"
rule -> out "통과한 지적"
out -> score "사람의 반응" k=met
legend line data "내용"
legend line met "결과"
```

</details>
<!-- /archdeck:figure -->

### deploy-check

[저장소](https://github.com/bot-loop/deploy-check) · 배포 직후 기존 기능이 새 버전에서도 되는지 확인합니다.

- 사람이 정한 기대값을 Hurl로 실행합니다. 기대값은 사람만 바꿉니다.
- 같은 요청을 기존 버전 둘과 새 버전에 보내, 새 버전에서만 달라진 응답을 찾습니다.
- 병합된 PR로 배포 노트를 만들고, 통과하면 승격을 제안합니다.
- **아직:** 실제 서비스의 기대값은 없습니다. 데모 서비스로 확인합니다.

<!-- archdeck:figure -->
<a href="README-diagrams/deploycheck.svg#gh-light-mode-only"><img alt="deploy-check 내부" src="README-diagrams/deploycheck.svg"></a><a href="README-diagrams/deploycheck.dark.svg#gh-dark-mode-only" style="display:none"><img alt="deploy-check 내부" src="README-diagrams/deploycheck.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig deploycheck "deploy-check 내부" box=row
cols a b c d e
rows r1 r2 r3
node push "배포 이벤트" "bot-runtime" icon=deploy col=a row=r2
node job "확인 작업" "한 번 쓰고 지움" icon=pipeline col=b row=r2
node expect "기대값" "사람만 바꿈" icon=contract col=a row=r1
node run "기대값 실행" "Hurl" icon=quality col=c row=r1
node comp "버전 비교" "기존 둘과 새 버전" icon=clean col=c row=r3
node rep "보고와 배포 노트" "PR 번호로 근거" icon=file col=d row=r2
node appr "bot-approval" "승격 제안" icon=approve col=e row=r2
zone d "deploy-check" kind=ours : job run comp rep
push -> job k=evt
expect -> run k=rule
job -> run k=ctrl
job -> comp k=ctrl
run -> rep "판정"
comp -> rep "차이"
rep -> appr "통과하면" k=evt
legend line ctrl "실행"
legend line data "결과"
legend line evt "이벤트, 제안"
legend line rule "참고"
```

</details>
<!-- /archdeck:figure -->

### ui-qa

[저장소](https://github.com/bot-loop/ui-qa) · 화면을 직접 조작해 기능을 확인합니다.

- 기획 문서에서 테스트 초안을 만들고, 사람이 승인한 것만 돌립니다.
- 화면만 보지 않고 서버 기록과 대조해 통과, 실패, 판정 불가를 정합니다.
- 화면이 바뀌어 테스트가 깨지면 버튼 찾는 방법만 고치자고 제안합니다. 기대값을 바꾸면 실패로 봅니다.
- 실패 원인을 제품, 테스트, 환경, 불안정 넷으로 나눕니다.
- **아직:** 데모 상점으로 확인하는 단계입니다.

<!-- archdeck:figure -->
<a href="README-diagrams/uiqa.svg#gh-light-mode-only"><img alt="ui-qa 내부" src="README-diagrams/uiqa.svg"></a><a href="README-diagrams/uiqa.dark.svg#gh-dark-mode-only" style="display:none"><img alt="ui-qa 내부" src="README-diagrams/uiqa.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig uiqa "ui-qa 내부" box=row
cols a b c d e
rows r1 r2 r3
node spec "기획 문서" icon=file col=a row=r2
node draft "테스트 초안" "근거 없는 것은 따로" icon=contract col=b row=r2
node ok "사람 승인" icon=approve col=b row=r1
node run "화면 실행" "Playwright" icon=screen col=c row=r2
node log "서버 기록" icon=storage col=d row=r1
node judge "판정" "기록과 대조" icon=quality col=d row=r2
node ev "증거" "영상, 실행 과정" icon=file col=e row=r2
node why "원인 분류" "네 가지" icon=clean col=e row=r3
zone u "ui-qa" kind=ours : draft run judge ev why
spec -> draft
draft -> ok k=evt
ok -> run "승인한 것만" k=ctrl
run -> judge "화면 결과"
log -> judge "실제 요청"
judge -> ev "보관"
judge -> why "실패" k=dlq
legend line data "내용"
legend line ctrl "실행"
legend line dlq "실패"
```

</details>
<!-- /archdeck:figure -->

### ops-board

[저장소](https://github.com/bot-loop/ops-board) · 경보는 울리지 않지만 늘 느린 곳과 공격을 찾아 제안합니다.

- API마다 시간대별 응답 시간을 쌓아 「계속 느린 곳」을 규칙으로 찾습니다.
- 후보마다 느린 구간, 차례로 부르는 호출, 캐시 손실을 근거로 붙입니다.
- 사람의 투표를 모아 쓸모없는 알림을 끄자고 제안합니다.
- 공격으로 보이는 IP 차단은 두 사람이 승인해야 합니다.
- **아직:** 로컬 데모 환경에서 확인합니다.

<!-- archdeck:figure -->
<a href="README-diagrams/opsboard.svg#gh-light-mode-only"><img alt="ops-board 내부" src="README-diagrams/opsboard.svg"></a><a href="README-diagrams/opsboard.dark.svg#gh-dark-mode-only" style="display:none"><img alt="ops-board 내부" src="README-diagrams/opsboard.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig opsboard "ops-board 내부" box=row
node obs "관측 데이터" "Prometheus, Tempo" icon=metrics
node access "접근 기록" "게이트웨이" icon=gateway
node sketch "시간대별 누적" "응답 시간 분포" icon=storage
node rule "규칙" "늘 느림, 오류 증가" icon=clean
node block "공격 탐지" "5분 단위" icon=alarm
node ev "근거" "느린 구간" icon=graph
node board "후보 화면" "읽기 전용" icon=screen
node appr "bot-approval" "이슈, 차단 제안" icon=approve
zone o "ops-board" kind=ours : sketch rule block ev board
obs -> sketch
sketch -> rule
rule -> ev "후보"
ev -> board
access -> block
board -> appr "이슈로 만들기" k=evt
block -> appr "차단, 2인 승인" k=evt
legend line data "데이터"
legend line evt "제안"
```

</details>
<!-- /archdeck:figure -->

### work-bot

[저장소](https://github.com/bot-loop/work-bot) · 메신저에서 받은 업무 질문에 근거를 붙여 답합니다.

- 규칙으로 먼저 나누고, 모르면 작은 모델이 고르고, 그래도 확신이 낮으면 되묻습니다.
- 이슈, 위키, 코드를 읽기 전용으로 찾습니다.
- 답은 「확인한 것, 못 한 것, 근거」로 나눠 적습니다.
- 사람이 누른 버튼으로 답이 맞았는지 채점합니다.
- **아직:** 아침 현황판은 계획 단계입니다.

<!-- archdeck:figure -->
<a href="README-diagrams/workbot.svg#gh-light-mode-only"><img alt="work-bot 내부" src="README-diagrams/workbot.svg"></a><a href="README-diagrams/workbot.dark.svg#gh-dark-mode-only" style="display:none"><img alt="work-bot 내부" src="README-diagrams/workbot.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig workbot "work-bot 내부" box=row
node msg "질문" "bot-runtime이 전달" icon=person
node route "길 고르기" "규칙, 작은 모델" icon=clean
node ask "되묻기" "확신이 낮을 때" icon=alarm
node issue "이슈 조회" icon=contract
node wiki "위키 검색" "llm-wiki" icon=standard
node code "코드 조사" "읽기 전용 에이전트" icon=lucide:bot
node card "답 카드" "확인한 것, 못 한 것, 근거" icon=screen
node score "채점" "사람의 버튼" icon=metrics
zone w "work-bot" kind=ours : route ask issue wiki code card score
msg -> route k=evt
route -> ask k=ctrl
route -> issue k=ctrl
route -> wiki k=ctrl
route -> code k=ctrl
issue -> card
wiki -> card
code -> card
card -> score "반응" k=met
legend line ctrl "맡김"
legend line data "근거"
legend line met "결과"
```

</details>
<!-- /archdeck:figure -->

## 봇 공용 기반

### bot-runtime

[저장소](https://github.com/bot-loop/bot-runtime) · 봇마다 서버를 띄우지 않고, 정의 파일 하나로 봇을 올립니다.

- Slack, GitHub, Jira의 이벤트를 받아 서명을 확인하고 중복을 거릅니다.
- 봇마다 동시 실행 수, 하루 실행 수, 토큰, 비용의 상한을 지킵니다.
- 실행이 중간에 끊겨도 Temporal이 이어서 돌립니다.
- 결과는 원래 스레드나 PR에만 올립니다.
- **아직:** 봇의 제안을 승인으로 넘기는 연결을 만드는 중입니다.

<!-- archdeck:figure -->
<a href="README-diagrams/runtime.svg#gh-light-mode-only"><img alt="bot-runtime 내부" src="README-diagrams/runtime.svg"></a><a href="README-diagrams/runtime.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-runtime 내부" src="README-diagrams/runtime.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig runtime "bot-runtime 내부" box=row
cols a b c d e
rows r1 r2
node ev "Slack · GitHub · Jira" icon=org col=a row=r1
node gw "관문" "서명, 중복 확인" icon=gateway col=b row=r1
node inbox "받은 이벤트" "PostgreSQL" icon=storage col=c row=r1
node disp "디스패처" "맡을 봇과 예산" icon=pipeline col=d row=r1
node def "봇 정의" "권한, 도구, 상한" icon=contract col=e row=r1
node queue "작업 큐" "Temporal" icon=topic col=d row=r2
node worker "공용 워커" "봇 실행" icon=server col=c row=r2
node pub "게시기" "원래 자리로만" icon=screen col=b row=r2
zone r "bot-runtime" kind=ours : gw inbox disp def queue worker pub
ev -> gw k=evt
gw -> inbox "저장"
inbox -> disp "새 이벤트"
def -> disp k=rule
disp -> queue "작업" k=ctrl
queue -> worker k=ctrl
worker -> pub "답"
legend line evt "이벤트"
legend line data "저장, 결과"
legend line ctrl "작업"
legend line rule "참고"
```

</details>
<!-- /archdeck:figure -->

### bot-approval

[저장소](https://github.com/bot-loop/bot-approval) · 봇의 제안을 사람이 승인했는지 확인하고 서명합니다.

- 버튼을 누른 순간에 승인 권한을 다시 확인합니다.
- 제안한 사람은 자기 제안을 승인할 수 없습니다. 위험한 일은 두 사람이 승인합니다.
- 승인은 정해진 커밋과 기한에만 유효하고 한 번만 쓸 수 있습니다.
- **아직:** 승인 카드 보내기와 결과 알림을 만드는 중입니다.

<!-- archdeck:figure -->
<a href="README-diagrams/approval.svg#gh-light-mode-only"><img alt="bot-approval 내부" src="README-diagrams/approval.svg"></a><a href="README-diagrams/approval.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-approval 내부" src="README-diagrams/approval.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig approval "bot-approval 내부" box=row
cols a b c d
rows r1 r2
node bot "봇" "동작, 대상, 이유" icon=server col=a row=r1
node gate "제안 접수" "내용을 고정" icon=sink col=b row=r1
node human "승인자" "버튼" icon=person col=a row=r2
node rule "승인 규칙" "권한, 인원, 기한" icon=clean col=b row=r2
node state "승인 상태" "SQLite, PostgreSQL" icon=storage col=c row=r1
node sign "서명" "ed25519" icon=key col=c row=r2
node guard "bot-guard" "실행" icon=approve col=d row=r2
zone a "bot-approval" kind=ours : gate rule state sign
bot -> gate "제안" k=evt
gate -> state "저장"
human -> rule "승인" k=ctrl
rule -> state "대조" k=rule
rule -> sign "조건 충족" k=ctrl
sign -> guard "승인 문서"
legend line evt "제안"
legend line ctrl "승인"
legend line data "저장, 문서"
legend line rule "확인"
```

</details>
<!-- /archdeck:figure -->

### bot-guard

[저장소](https://github.com/bot-loop/bot-guard) · 바꿀 권한이 있는 토큰을 가진 유일한 저장소입니다. Rust로 만들었습니다.

- **실행기:** 서명된 승인만 받아 허용된 동작을 한 번 실행하고, 결과를 다시 읽어 확인합니다.
- **샌드박스:** 에이전트를 토큰 없이, 정해진 폴더와 네트워크 안에서만 돌립니다.
- **읽기 프록시:** 에이전트가 읽기 토큰도 직접 갖지 않게 합니다.
- **아직:** IP 차단은 실제로 적용됐는지 읽는 기능이 없어 켜지 않습니다.

<!-- archdeck:figure -->
<a href="README-diagrams/guard.svg#gh-light-mode-only"><img alt="bot-guard 내부" src="README-diagrams/guard.svg"></a><a href="README-diagrams/guard.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-guard 내부" src="README-diagrams/guard.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig guard "bot-guard 내부" box=row
node doc "승인 문서" "bot-approval" icon=contract
node agent "에이전트" "토큰 없음" icon=lucide:bot
node exec "실행기" "서명, 허용 목록, 1회" icon=key
node box "샌드박스" "폴더와 네트워크 제한" icon=approve
node proxy "읽기 프록시" "허용한 조회만" icon=gateway
node ext "GitHub, 경보 설정" "실제로 바뀌는 곳" icon=org
node rec "bot-record" "실행 결과" icon=metrics
zone g "bot-guard" kind=ours : exec box proxy
doc -> exec k=ctrl
exec -> ext "실행하고 다시 읽음" k=sync
agent -> box "안에서만 실행" k=ctrl
box -> proxy "읽기 요청" k=rule
proxy -> ext "조회" k=rule
exec -> rec "기록" k=met
legend line ctrl "실행"
legend line sync "변경"
legend line rule "읽기"
legend line met "기록"
```

</details>
<!-- /archdeck:figure -->

### bot-record

[저장소](https://github.com/bot-loop/bot-record) · 모든 봇이 같은 형식으로 기록하고, 사람이 내린 결과로 다시 채점합니다.

- 실행 기록, 제안, 판정의 공통 형식을 정합니다.
- 봇이 불린 수와 기록된 수를 날마다 대조해, 빠진 기록을 정상으로 보지 않습니다.
- 병합, 되돌림, 채택 같은 결과로 봇의 판정이 맞았는지 봅니다.
- 봇 전체의 설계 문서도 여기에 있습니다.

<!-- archdeck:figure -->
<a href="README-diagrams/record.svg#gh-light-mode-only"><img alt="bot-record 내부" src="README-diagrams/record.svg"></a><a href="README-diagrams/record.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-record 내부" src="README-diagrams/record.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig record "bot-record 내부" box=row
cols a b c d e
rows r1 r2
node bots "모든 봇" icon=server col=a row=r1
node schema "공통 형식" "실행, 제안, 판정" icon=contract col=b row=r1
node otel "기록 내보내기" "OpenTelemetry" icon=pipeline col=c row=r1
node lf "기록 저장소" "Langfuse" icon=storage col=d row=r1
node call "호출 기록" "불린 횟수" icon=file col=b row=r2
node recon "일일 대조" "빠진 기록 찾기" icon=quality col=c row=r2
node result "사람의 결과" "병합, 되돌림, 채택" icon=person col=e row=r2
node score "다시 채점" icon=metrics col=d row=r2
zone r "bot-record" kind=ours : schema otel lf call recon score
bots -> schema "실행"
schema -> otel
otel -> lf k=met
bots -> call k=met
call -> recon "호출 수"
lf -> recon "기록 수"
result -> score
lf -> score "봇의 판정"
legend line data "내용"
legend line met "기록"
```

</details>
<!-- /archdeck:figure -->

### bot-deploy

[저장소](https://github.com/bot-loop/bot-deploy) · 봇 플랫폼을 쿠버네티스, 일반 서버, 개인 맥에 같은 이미지와 설정으로 올립니다.

- PostgreSQL과 Temporal의 설치, 백업, 복구, 경보를 함께 둡니다.
- 세 환경의 값이 허용한 만큼만 다른지 검사합니다.
- 구성 요소마다 나갈 수 있는 외부 주소를 정해 둡니다.
- **아직:** Argo CD로 실제 클러스터에 적용해 보지는 않았습니다.

<!-- archdeck:figure -->
<a href="README-diagrams/deploy.svg#gh-light-mode-only"><img alt="bot-deploy 내부" src="README-diagrams/deploy.svg"></a><a href="README-diagrams/deploy.dark.svg#gh-dark-mode-only" style="display:none"><img alt="bot-deploy 내부" src="README-diagrams/deploy.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig deploy "bot-deploy 내부" box=row
cols a b c d
rows r1 r2 r3
node ver "버전 표" "이미지와 차트 고정" icon=contract col=a row=r1
node check "일치 검사" "환경별 차이" icon=quality col=b row=r1
node helm "Helm" icon=deploy col=c row=r1
node comp "Docker Compose" icon=deploy col=c row=r2
node k8s "쿠버네티스" icon=org col=d row=r1
node srv "일반 서버" icon=server col=d row=r2
node mac "개인 맥" icon=screen col=d row=r3
node base "함께 올리는 것" "봇, PostgreSQL, Temporal" icon=storage col=a row=r2
zone d "bot-deploy" kind=ours : ver check helm comp base
ver -> check k=rule
base -> check
check -> helm k=ctrl
check -> comp k=ctrl
helm -> k8s k=ctrl
comp -> srv k=ctrl
comp -> mac k=ctrl
legend line ctrl "배포"
legend line data "구성"
legend line rule "참고"
```

</details>
<!-- /archdeck:figure -->

---

설치용 저장소: [homebrew-jangseung](https://github.com/bot-loop/homebrew-jangseung), [homebrew-tap](https://github.com/bot-loop/homebrew-tap)(kkaebi), [scoop-bucket](https://github.com/bot-loop/scoop-bucket)(kkaebi). 그림은 [archdeck](https://github.com/dj258255/archdeck)으로 그렸습니다.

# bot-loop

AI가 한 일을 「다 했습니다」라는 말 대신 실제 결과로 확인하고, 되돌리기 어려운 일은 사람이 승인한 것만 실행하는 도구를 만듭니다.

## 먼저 볼 것

| 저장소 | 하는 일 |
|---|---|
| [장승 jangseung](https://github.com/bot-loop/jangseung) | 여러 AI 코딩 에이전트를 한 터미널에서 돌리고, 테스트와 화면으로 검증한 변경만 남깁니다 |
| [깨비 kkaebi](https://github.com/bot-loop/kkaebi) | 한글 입력이 깨지지 않는 Rust 터미널입니다. macOS와 윈도우에서 씁니다 |

둘 다 지금 설치해 쓸 수 있고 1.0 전입니다. 설치 방법은 각 저장소에 있습니다.

## 봇이 일하는 순서

```mermaid
flowchart LR
  A[이벤트<br/>Slack · GitHub] --> B[bot-runtime<br/>봇 실행]
  B --> C[bot-approval<br/>사람이 승인]
  C --> D[bot-guard<br/>승인한 것만 실행]
  B --> E[bot-record<br/>기록]
  D --> E
  E --> F[사람이 내린 결과로<br/>봇의 판정을 다시 채점]
```

봇은 바꿀 권한을 갖지 않고 제안만 합니다. 봇 플랫폼은 개발 중이며 아직 상시로 운영하지 않습니다.

## 저장소

**봇**

| 저장소 | 하는 일 |
|---|---|
| [review-bot](https://github.com/bot-loop/review-bot) | PR을 리뷰하고, 병합된 뒤 그 지적이 맞았는지 다시 채점합니다 |
| [deploy-check](https://github.com/bot-loop/deploy-check) | 배포 뒤 기존 기능이 그대로 동작하는지 확인하고 배포 노트를 만듭니다 |
| [ui-qa](https://github.com/bot-loop/ui-qa) | 화면을 직접 조작해 확인합니다. 기대값은 사람만 바꿉니다 |
| [ops-board](https://github.com/bot-loop/ops-board) | 늘 느린 API를 찾아 이슈 후보로 올리고 공격 차단을 제안합니다 |
| [work-bot](https://github.com/bot-loop/work-bot) | 메신저 질문에 근거를 붙여 답합니다 |

**봇이 함께 쓰는 부품**

| 저장소 | 하는 일 |
|---|---|
| [bot-runtime](https://github.com/bot-loop/bot-runtime) | 이벤트를 받아 봇을 돌리고 중복과 예산을 관리합니다 |
| [bot-approval](https://github.com/bot-loop/bot-approval) | 사람이 승인했는지 확인하고 서명합니다 |
| [bot-guard](https://github.com/bot-loop/bot-guard) | 서명된 승인만 받아 허용된 동작을 실행합니다 |
| [bot-record](https://github.com/bot-loop/bot-record) | 공통 기록 형식과 전체 설계가 있습니다 |
| [bot-deploy](https://github.com/bot-loop/bot-deploy) | 봇 플랫폼을 쿠버네티스, 일반 서버, 개인 맥에 배포합니다 |

**일감에서 PR까지**

| 저장소 | 하는 일 |
|---|---|
| [software-factory](https://github.com/bot-loop/software-factory) | 일감을 코딩 에이전트에게 맡기고 검증을 통과한 것만 PR로 올립니다. 병합은 사람이 합니다 |
| [ontology](https://github.com/bot-loop/ontology) | software-factory의 기록을 이어서 무슨 일이 있었는지 찾아봅니다 |
| [llm-wiki](https://github.com/bot-loop/llm-wiki) | 에이전트가 배운 것을 쓰고, 다음 작업에 쓸 규칙은 사람이 고릅니다 |

`homebrew-tap`, `homebrew-jangseung`, `scoop-bucket`은 깨비와 장승의 설치용 저장소입니다.

# 오픈런 (OpenRun) · Mermaid 기여 프로젝트

2026-2학기 공개소프트웨어실습 3조의 오픈소스 기여 기록입니다.

- 기여 저장소: [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid)
- 주제: **작성한 대로 그려지지 않는 다이어그램 문법 버그 수정**
- 팀원: [@llmdlng](https://github.com/llmdlng) · [@Yun-seoung](https://github.com/Yun-seoung) · [@hoseongdev](https://github.com/hoseongdev) · [@Yooch2](https://github.com/Yooch2)

- 팀 노션: **[공개SW실습 3조 오픈런](https://ivory-metal-3c3.notion.site/SW-3-3f46ae8e6cbf814ab6bde4fccb70135f)** (로그인 없이 열람 가능)

실제 코드 기여는 모두 mermaid 공식 저장소에 PR로 올렸고, 이 저장소에는 진행 과정과 근거 자료를 모아 두었습니다.

## 팀 최종 제출 자료

- [전체 발표 PPTX](docs/presentations/openrun-team-final.pptx) · 최윤성 작성
- [전체 결과보고서 HWP](docs/presentations/openrun-team-report.hwp) · 김호성 작성

## 평가 항목별 바로가기

| 평가 항목 | 노션 | 이 저장소 |
|---|---|---|
| 로드맵과 마일스톤 (계획의 구체성) | [로드맵](https://ivory-metal-3c3.notion.site/3f46ae8e6cbf81d5bfcdd770dfceeff4) | [진행 현황](#진행-현황) |
| 개인별 역할 분담 (팀 역할 분담) | [팀 소개](https://ivory-metal-3c3.notion.site/3f46ae8e6cbf81558190c281ef3cf72b) | [팀원과 역할](#팀원과-역할) |
| 주 1회 이상 회의록 (팀워크, 블로깅) | [회의록](https://ivory-metal-3c3.notion.site/9c4e356496e5405d8c93c26add5f12a5) | — |
| 이슈·커밋·PR·코드리뷰·오너와 소통 기록 (기여 결과, 커뮤니티 참여) | [기여 기록](https://ivory-metal-3c3.notion.site/af4452a0b64e4aefb289138f0298c770) · [최종발표](https://ivory-metal-3c3.notion.site/4256ae8e6cbf80b499ccdf489b3cb2a0) | [`contributions/`](contributions/) |
| 멘토링 기록 (멘토링 보고서 근거) | [멘토링 기록](https://ivory-metal-3c3.notion.site/4276ae8e6cbf80a3aba0c32424d8640b) | — |
| 각자 배운 점 (성장) | [각자 배운 점](https://ivory-metal-3c3.notion.site/4276ae8e6cbf80579052e2e77ab6afae) | [진행하며 배운 점](#진행하며-배운-점) |

주제 선정 근거는 노션의 [주제 선정 자료](https://ivory-metal-3c3.notion.site/3f46ae8e6cbf817da27acac80441d553)와 [주제 발표 내용](https://ivory-metal-3c3.notion.site/3f46ae8e6cbf8127bc03ffba6c36d65e), 이 저장소의 [`docs/selection.md`](docs/selection.md)에 있습니다.

## 팀원과 역할

| 이름 | GitHub | 담당 이슈 | 역할 |
|---|---|---|---|
| 유창희 | [@Yooch2](https://github.com/Yooch2) | #7013, #5976 | 팀장: 신청서 제출, 일정·멘토 연락, 회의록, 팀 GitHub 기록 저장소, 외부 PR 분석 |
| 최윤성 | [@Yun-seoung](https://github.com/Yun-seoung) | #7032 | 노션 총책임, 후보 저장소 조사, 팀 첫 머지 |
| 김호성 | [@hoseongdev](https://github.com/hoseongdev) | #7041 | CI(e2e 라벨) 문제 원인 분석, 커뮤니티 소통 (Discussions, Discord) |
| 전아림 | [@llmdlng](https://github.com/llmdlng) | #7023 | 팀 첫 PR 제출(10/11), 회귀 테스트 54개 작성 |

## 진행 현황

| 이슈 | 내용 | 담당 | PR | 작업 브랜치 (포크) | 상태 |
|---|---|---|---|---|---|
| [#7032](https://github.com/mermaid-js/mermaid/issues/7032) | 연결선 ID 앞 공백 규칙이 문법마다 다름 | @Yun-seoung | [#8459](https://github.com/mermaid-js/mermaid/pull/8459) | [Yun-seoung/mermaid](https://github.com/Yun-seoung/mermaid/tree/bug/7032_flowchart-edge-id-whitespace) | ✅ **머지 완료** |
| [#7023](https://github.com/mermaid-js/mermaid/issues/7023) | `click`이라는 이름의 노드가 그려지지 않음 | @llmdlng | [#8421](https://github.com/mermaid-js/mermaid/pull/8421) | [llmdlng/mermaid](https://github.com/llmdlng/mermaid/tree/bug/7023_flowchart-click-node) | 리뷰 대기 |
| [#7041](https://github.com/mermaid-js/mermaid/issues/7041) | `style A,B`로 여러 노드에 스타일 지정이 안 됨 | @hoseongdev | [#8506](https://github.com/mermaid-js/mermaid/pull/8506) | [hoseongdev/mermaid](https://github.com/hoseongdev/mermaid/tree/feature/7041_flowchart-multiple-node-styles) | 리뷰 대기 |
| [#7013](https://github.com/mermaid-js/mermaid/issues/7013) | `htmlLabels: false`에서 백틱 안 글자가 사라짐 | @Yooch2 | [#8456](https://github.com/mermaid-js/mermaid/pull/8456) | [Yooch2/mermaid](https://github.com/Yooch2/mermaid/tree/bug/7013_keep-inline-code-in-labels) | PR Open · 이슈 닫힘 · 재오픈 및 PR 리뷰 요청 |
| [#5976](https://github.com/mermaid-js/mermaid/issues/5976) | flowchart 타원 문법 `A(-text-)`가 그려지지 않음 | @Yooch2 | [#8571](https://github.com/mermaid-js/mermaid/pull/8571) | [Yooch2/mermaid](https://github.com/Yooch2/mermaid/tree/bug/5976_flowchart-ellipse-shape) | Open · 리뷰어 승인 · Argos 화면 비교 확인 필요 |

- 5개 이슈 모두 메인테이너가 `Status: Approved`를 붙인 이슈입니다.
- 모든 PR에 단위 테스트와 changeset(변경 기록)을 포함했습니다.
- #5976은 @Yooch2가 메인 이슈(#7013)가 머지되지 않을 경우에 대비해 **추가로 진행한 기여**입니다. 팀 예비 이슈로 확보해 두었다가, #7013 PR을 마친 뒤 작업했습니다.
- 작업 브랜치는 각자의 포크에 있고, PR이 머지되면 브랜치가 정리될 수 있어 PR 링크를 기준으로 보는 것이 정확합니다.

이슈별 상세 기록: [`contributions/`](contributions/)

- [전아림 · #7023](contributions/7023/) — 수정 전후 화면, 회귀 테스트, e2e 라벨 요청
- [김호성 · #7041](contributions/7041/) — 자동 리뷰 반영, 파서 수정, CI와 Discussions 대응
- [최윤성 · #7032](contributions/7032/) — 재현 범위 정정, Argos 소통, 리뷰 대응과 머지

## 왜 Mermaid인가

Mermaid는 텍스트로 순서도, 마인드맵 같은 다이어그램을 그리는 도구입니다. GitHub과 Notion의 마크다운에 기본으로 들어가 있고, AI가 다이어그램을 만들 때도 대부분 Mermaid 코드로 출력합니다.

우리가 고른 버그들의 공통점은 **에러 없이 틀린 그림이 나오거나, 문서에 있는 문법이 그려지지 않는다**는 점입니다. 사용자가 틀린 줄 모르고 그대로 문서에 올리기 쉬운 문제라 고칠 가치가 크다고 판단했습니다.

저장소 선정 과정: [`docs/selection.md`](docs/selection.md)

## 이슈가 놓인 위치

각자 다른 버그를 고르는 대신, 텍스트가 그림이 되는 하나의 흐름을 단계별로 나눠 분석했습니다.

![렌더링 흐름에서 각 이슈의 위치](docs/pipeline.png)

## 기여 결과와 커뮤니티 소통

| 작업 | 구현과 검증 | 리뷰와 후속 소통 |
|---|---|---|
| [백틱 안 글자 누락](contributions/7013/) | mindmap·kanban·state의 공통 라벨 처리에서 백틱 안 글자가 빠지는 원인을 찾아 수정했습니다. 회귀 테스트를 추가하고 단위 테스트 6,747개를 통과했습니다. | CodeRabbit의 줄바꿈 지적을 실제 렌더링으로 확인해 반영했습니다. 원래 플로차트 예제만 자동 재검증돼 이슈가 닫힌 뒤, v12.3.0 mindmap의 최소 재현 예제와 결과를 공유하고 [재오픈](https://github.com/mermaid-js/mermaid/issues/7013#issuecomment-6971575498)과 [PR 리뷰](https://github.com/mermaid-js/mermaid/pull/8456#issuecomment-7126951046)를 요청했습니다. |
| [플로차트 타원 렌더링](contributions/5976/) | 기존 타원 렌더러를 재사용해 `A(-text-)`가 정상적으로 그려지게 했습니다. 회귀 테스트와 브라우저 렌더링 예제로 수정 전 실패와 수정 후 통과를 확인했습니다. | 저장소 협업자가 테마 스타일·손그림·ELK에서 확인한 뒤 [승인](https://github.com/mermaid-js/mermaid/pull/8571#pullrequestreview-5806609521)했습니다. 다른 기여자의 테스트 제안에는 기존 e2e의 검증 범위를 설명했습니다. [Argos 화면 확인과 머지 검토](https://github.com/mermaid-js/mermaid/pull/8571#issuecomment-7126948123)를 요청했습니다. |

팀은 이슈를 파서, 렌더러, 링크 처리 등 코드 흐름에 맞춰 나눠 맡고, 작업 과정과 검증 결과를 이 저장소의 이슈별 기록에 정리했습니다. 발표에서 결과를 확인할 수 있도록 수정 전후 이미지, 코드 리뷰 캡처, GitHub 원문 링크를 함께 모았습니다.

## 유창희(@Yooch2)의 기여

[최종발표 자료 다운로드 (PPTX, 5장)](docs/presentations/yooch2-mermaid-final.pptx) · [결과보고서 기여 요약](docs/presentations/yooch2-contribution-report.md)

- **라벨 버그 (#7013)** — 최초 플로차트 예제는 정상 동작하는 것을 확인하고 mindmap·kanban·state에서 재현되는 범위를 이슈 댓글로 정정했습니다. 공통 렌더링 코드를 수정하는 과정에서 HTML 라벨과 출력이 달라지는 경우를 발견해 백틱을 유지했고, 리뷰에서 나온 여러 줄 입력도 재현해 처리했습니다. 회귀 테스트 4개 케이스와 전체 단위 테스트 6,747개로 확인했습니다. [수정 전후 화면과 리뷰 해결 기록](contributions/7013/)
- **외부 재현** — OpenSysML은 PDF 출력용 Mermaid 상태 다이어그램에서 백틱 안 글자가 빠지는 현상을 재현했고, 이슈 #7013과 수정 PR #8456을 직접 인용했습니다. [OpenSysML PR #2591의 Known limitations](https://github.com/Open-MBEE/OpenSysML/pull/2591)
- **타원 버그 (#5976)** — 플로차트 파싱은 정상이고 렌더러의 모양 선택에서 실패한다는 점을 확인했습니다. 기존 테스트가 공개 모양 이름을 제한하는 이유를 살펴본 뒤, 등록된 타원 렌더러에 연결하는 방식으로 수정 범위를 줄였습니다. 전체 단위 테스트 6,879개와 로컬 플로차트 e2e 17개를 통과했고, 저장소 협업자도 직접 재현과 수정 결과를 확인해 승인했습니다. [실패·통과 화면과 승인 리뷰](contributions/5976/)
- **팀에 공유한 내용** — 외부 기여자 PR에서 `run pr tests` 라벨과 e2e 검사가 어떻게 연결되는지 분석해 팀 기여 기록에 공유했습니다. 본인 담당 PR 두 건의 수정 전후 이미지와 검증 과정도 발표 근거로 정리했습니다. [#7013 기록](contributions/7013/) · [#5976 기록](contributions/5976/)

## 진행하며 배운 점

- **이슈를 그대로 믿지 않고 최신 코드에서 먼저 재현했습니다.** 처음 고른 #7042는 이미 고쳐져 있어 #7041로 바꿨고, #7013은 이슈에 있던 flowchart 예시가 이미 다른 PR로 해결돼 있어서 범위를 다시 정리했습니다.
- **기존 코드와 테스트에서 설계 의도를 확인했습니다.** #5976에서는 처음 방식이 메인테이너가 일부러 넣은 테스트와 부딪히는 것을 발견하고, 그 결정을 지키는 방식으로 바꿨습니다.
- **자동 리뷰 지적도 직접 검증한 뒤 반영했습니다.** 지적 내용을 실제로 렌더링해서 확인하고, 맞는 경우에만 고쳤습니다.
- **외부 기여자 PR이 처리되는 흐름을 직접 겪었습니다.** 메인테이너가 리뷰를 몰아서 하고, 포크에서 올린 PR은 e2e 테스트용 라벨이 자동으로 붙지 않는 문제도 있었습니다(이후 메인테이너가 수정).

## 폴더 구성

```
contributions/
  7013/  백틱 안 글자 사라짐 (수정 과정 이미지 포함)
  5976/  타원 모양 (수정 전후, e2e, 설계 근거 포함)
  7023/  click 노드
  7032/  연결선 ID 공백 (머지까지의 리뷰 과정)
  7041/  style 여러 노드
docs/
  pipeline.png   이슈 위치 그림
  selection.md   저장소 선정 과정
  presentations/yooch2-mermaid-final.pptx   유창희 최종발표 자료
  presentations/yooch2-contribution-report.md   유창희 결과보고서 기여 요약
```

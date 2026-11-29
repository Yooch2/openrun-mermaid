# 유창희 · 최종발표 및 결과보고서 기여 요약

[개인 최종발표 PPTX](yooch2-mermaid-final.pptx)

| 기여 | 구현과 검증 | GitHub 상태 |
|---|---|---|
| [#7013 라벨 글자 누락](../../contributions/7013/) | HTML 라벨을 끈 mindmap·kanban·state에서 재현했습니다. 공통 라벨 처리에 `codespan` 처리를 추가하고 CodeRabbit의 줄바꿈 지적을 반영했습니다. 회귀 테스트 4개와 전체 단위 테스트로 검증했습니다. | 이슈 Closed, PR [#8456](https://github.com/mermaid-js/mermaid/pull/8456) Open |
| [#5976 타원 렌더링 오류](../../contributions/5976/) | 플로차트의 기존 타원 문법을 등록된 `usecaseEllipse`에 연결했습니다. 전체 단위 테스트 6,879개와 로컬 플로차트 e2e 17개를 통과했습니다. | 이슈 Open, PR [#8571](https://github.com/mermaid-js/mermaid/pull/8571) Open · 협업자 승인 |

## 외부 프로젝트와 커뮤니티 증빙

- **OpenSysML의 외부 재현** — PDF 출력용 상태 다이어그램에서 백틱 안 글자가 사라지는 현상을 재현하고 Mermaid 이슈 #7013과 유창희의 수정 PR #8456을 직접 인용했습니다. [OpenSysML PR #2591 · Known limitations](https://github.com/Open-MBEE/OpenSysML/pull/2591)
- **#7013 재오픈 요청** — 자동 재검증에서 원래 플로차트 예제가 정상이라 이슈가 닫혔습니다. v12.3.0 mindmap에서 남은 문제를 재현한 뒤 최소 예제를 올렸습니다. [재오픈 요청](https://github.com/mermaid-js/mermaid/issues/7013#issuecomment-6971575498) · [PR 리뷰 요청](https://github.com/mermaid-js/mermaid/pull/8456#issuecomment-7126951046)
- **#5976 재현과 검증** — 자동 재검증에서도 v12.3.0의 타원 오류가 확인됐습니다. 저장소 협업자가 기본 문법·스타일·손그림·ELK에서 수정 결과를 확인하고 승인했습니다. [재현 댓글](https://github.com/mermaid-js/mermaid/issues/5976#issuecomment-6963159449) · [승인 리뷰](https://github.com/mermaid-js/mermaid/pull/8571#pullrequestreview-5806609521) · [Argos·머지 검토 요청](https://github.com/mermaid-js/mermaid/pull/8571#issuecomment-7126948123)

## 결과보고서에 정리한 내용

- #8456을 작업하면서 동일한 라벨을 다이어그램 유형과 설정별로 확인하고, 최소 예제로 재현 범위를 전달하는 방법을 익혔습니다.
- #8571을 작업하면서 기존 테스트가 지키는 설계 의도를 확인한 뒤 이미 등록된 렌더러를 재사용했습니다.
- 팀 기록용 GitHub 저장소를 만들어 이슈별 검증 자료와 발표 자료를 공유했습니다.
- 두 수정이 반영되면 PDF·SVG 라벨에서 텍스트 누락이 줄고, 기존 타원 문법이 포함된 플로차트를 다시 작성할 필요도 줄어듭니다.

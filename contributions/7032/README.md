# #7032 연결선 ID 앞 공백 규칙이 문법마다 다른 버그

- 이슈: https://github.com/mermaid-js/mermaid/issues/7032
- PR: https://github.com/mermaid-js/mermaid/pull/8459
- 작업 브랜치: https://github.com/Yun-seoung/mermaid/tree/bug/7032_flowchart-edge-id-whitespace
- 담당: [@Yun-seoung](https://github.com/Yun-seoung)
- 상태: ✅ **머지 완료** (10/17 제출 → 10/20 머지)

## 문제

연결선에 ID를 붙이는 문법(`e1@-->`)이 노드와 ID 사이 공백 유무에 따라 파싱에 실패했습니다.

```
A[bla]e1@--> B                  %% 공백 없음: 실패
A@{shape: circle} e1@--> B      %% 새 모양 문법 뒤 공백: 실패
```

## 재현 범위 확인

작업 의사를 밝힌 뒤 develop에서 직접 실행해 확인한 실패 사례를 3개에서 4개로 정정하고, 렉서와 문법에서 각각 의심되는 원인을 공유했습니다.

![이슈에서 재현 범위를 정정한 댓글](github-reproduction-update.png)

## 원인

원인이 두 가지였습니다.

1. **Lexer**: 연결선 ID 규칙 `[^\s\"]+\@`가 공백이 없으면 노드까지 한꺼번에 먹어서, `A[bla]e1@`가 토큰 하나가 됐습니다.
2. **Parser**: 새 모양 문법(`@{...}`)과 연결선 ID 사이에 공백이 오는 경우의 문법 규칙이 없었습니다.

## 수정

1. 연결선 ID 규칙에서 노드 모양 문자 `[ ] ( ) { } |`를 제외했습니다.
2. 문법 규칙 2개(`node shapeData spaceList`, `vertexStatement link node shapeData spaceList`)를 추가해 `A@{...} e1@--> B@{...} e2@--> C` 같은 연결도 동작하게 했습니다. 새 문법 충돌은 없습니다.

이제 연결선 ID에는 괄호 문자를 쓸 수 없는데, 원래 의도된 사용법은 아니라고 판단해 PR에 함께 적었습니다.

## 수정 전후 렌더링

수정 전에는 `A[bla]e1@--> B` 입력이 `LINK_ID` 파싱 오류로 실패했습니다. 같은 입력을 #8459 머지 결과에서 렌더링했을 때 두 노드와 연결선이 정상적으로 표시됐습니다.

| 수정 전 | 수정 후 |
|---|---|
| ![파싱 오류](before.png) | ![정상 렌더링](after.png) |

## 검사와 리뷰 대응

Argos가 기존 스냅숏의 판단을 기다리면서 실패로 표시됐습니다. 협업자 설명과 [기준 이미지 업로드 수정 PR #8477](https://github.com/mermaid-js/mermaid/pull/8477)을 참고해 원인을 확인했습니다. 이후 리뷰에 맞춰 연결선 ID의 문자 제한과 노드 모양별 회귀 테스트를 보강하고, e2e 실패 상태도 답글에서 공유했습니다. [테스트 보강 커밋](https://github.com/mermaid-js/mermaid/pull/8459/commits/72f07324433c37624da5812f778aaa0fc884f3b5) · [승인 리뷰](https://github.com/mermaid-js/mermaid/pull/8459#pullrequestreview-5573590215)

![Argos 표시의 원인을 설명한 협업자 댓글](github-argos-context.png)

| 리뷰 요청 | 수정 후 답글 |
|---|---|
| ![추가 검증을 요청한 리뷰](github-review-requests.png) | ![리뷰 반영과 e2e 결과를 공유한 답글](github-review-response.png) |

## 리뷰와 머지

![PR](github-pr.png)

| 시간 (한국) | 내용 |
|---|---|
| 10/19 21:24 | 메인테이너 pbrolin47 리뷰: "Some things to address" |
| 10/19 21:37 | 테스트를 보강한 커밋으로 대응 |
| 10/19 21:52 | 메인테이너가 `run pr tests` 라벨 추가 (e2e 실행) |
| 10/20 00:05 | 승인: "Comments adressed" |
| 10/20 00:18 | **merge queue를 거쳐 develop에 머지** (체크 27개 통과) |

![승인과 머지](github-review-merged.png)

팀에서 처음으로 머지된 기여입니다. 리뷰를 받고 13분 만에 대응한 것이 빠른 머지로 이어졌습니다.

# #7023 `click`이라는 이름의 노드가 그려지지 않는 버그

- 이슈: https://github.com/mermaid-js/mermaid/issues/7023
- PR: https://github.com/mermaid-js/mermaid/pull/8421
- 작업 브랜치: https://github.com/llmdlng/mermaid/tree/bug/7023_flowchart-click-node
- 담당: [@llmdlng](https://github.com/llmdlng)
- 상태: PR Open · 메인테이너 리뷰 및 e2e 라벨 대기

## 문제

노드 이름을 `click`으로 짓고 뒤에 연결선을 쓰면, 에러 없이 빈 그림이 나옵니다.

```
flowchart LR
  click --- abc
```

| 수정 전 | 수정 후 |
|---|---|
| ![`click`이 포함된 입력에서 빈 다이어그램](before.png) | ![`click` 노드와 연결선이 정상 표시](after.png) |

## 원인

Lexer가 `click` 뒤에 공백만 오면 무조건 "클릭 명령(click 노드에 링크 걸기)"으로 해석했습니다. 그래서 뒤에 오는 연결선 `---`가 클릭 대상 이름으로 먹혀 버려 노드와 연결선이 모두 사라졌습니다. `click--- up`처럼 공백이 없으면 정상이었습니다.

## 수정

- click 명령으로 들어가는 lexer 규칙에, **뒤에 연결선 기호가 오면 클릭 명령으로 보지 않는** 조건(lookahead)을 추가했습니다. 문법 규칙은 바꾸지 않았습니다.
- 공백, 여러 칸 공백, 탭, 라벨 있는 연결선, 콜백, href 명령까지 확인하는 회귀 테스트를 추가했습니다(수정 전 36개 실패 → 수정 후 54개 통과).

## 설계 근거

이슈에서는 "에러를 낸다"와 "`click`을 노드 이름으로 허용한다" 두 의견이 있었습니다. PR은 허용하는 방향으로 고쳤고, 팀에서 기존 테스트(`flow-singlenode.spec.js`)를 확인해 보니 `click`이 노드 이름에 쓸 수 있는 키워드 목록(`workingKeywords`)에 들어 있어 이 방향이 원래 설계와 맞는 것을 확인했습니다.

## 검증

| 항목 | 결과 |
|---|---|
| 신규 회귀 테스트 | 수정 전 36개 실패·18개 통과, 수정 후 54개 통과 |
| 플로차트 단위 테스트 | 22개 파일에서 1,053개 통과·3개 건너뜀 |
| 기존 문법 | 콜백, URL 링크, `&`로 시작하는 대상이 포함된 `click` 명령 검증 |

![PR의 테스트 결과](github-validation.png)

## PR 이후

- 자동 리뷰 봇(CodeRabbit)이 `&a`처럼 `&`로 시작하는 노드에 click 명령을 걸 때의 예외 케이스를 지적했고, 수정 후 해결 처리됐습니다.
- `run pr tests` 라벨이 없어 e2e 실행은 건너뛰었고, 필수 게이트인 `e2e-required`는 실패로 표시됩니다. PR의 CI 메모에서 라벨 추가와 재실행을 요청했습니다. [PR 검증 메모](https://github.com/mermaid-js/mermaid/pull/8421) · [실패한 게이트 로그](https://github.com/mermaid-js/mermaid/actions/runs/38139885080/job/114471505586?pr=8421)

![e2e 요청과 CodeRabbit 리뷰](github-e2e-review.png)

![PR](github-pr.png)

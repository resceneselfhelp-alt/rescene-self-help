# AI 리뷰 기록

모든 PR은 실제 PR 템플릿의 AI 1차 리뷰 섹션을 작성한다. `light` 변경은 diff와 Issue
완료 조건만 검토할 수 있고, `standard`·`high-risk`는 spec과 테스트 공백까지 검토한다.

AI가 낸 내용은 후보 지적이다. 사람이 재현·검증한 뒤 최종 severity와 채택·기각·
후속 처리를 정한다. 이 파일은 PR 표를 복제하는 장부가 아니라 재사용 가치가 있는
판단과 반복 패턴의 인덱스다.

다음 경우에만 항목을 추가한다.

- 사람이 blocking으로 확정해 채택한 경우
- 기각했지만 다시 쓸 판단 기준이 생긴 경우
- 반복되는 오탐·누락이 발견된 경우
- 보안, 데이터, 공개 계약, AI 경계에 영향이 있는 경우

원문 프롬프트·대화 로그를 저장하거나 링크하지 않는다. 필요한 근거는 민감정보를
제거한 최소 요약과 재현 절차로 남긴다. 후속 조치는 Issue 또는 ADR에 연결한다.

## 기록 양식

```md
### YYYY-MM-DD — PR #<number>: <title>

- 영역: frontend / backend / shared / docs / infra
- 검토 commit SHA:
- AI 도구·모델:
- 입력 범위: diff / Issue / spec / tests
- 후보 지적 요약:
- 사람의 재현·검증:
- 사람의 최종 severity: blocking / suggestion / nit / invalid
- 판정: 채택 / 부분 채택 / 기각 / 후속
- 근거와 결정:
- 조치: 반영 commit / 후속 Issue / ADR / 없음
- 재발 방지: 테스트 / 체크리스트 / 규칙 변경
```

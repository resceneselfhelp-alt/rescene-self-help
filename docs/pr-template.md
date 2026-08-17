# PR 템플릿 운영

실제 GitHub PR 본문은
[`.github/pull_request_template.md`](../.github/pull_request_template.md)를 원본으로
사용한다. 이 문서에는 템플릿을 복제하지 않는다.

템플릿을 변경할 때는 다음 사항을 함께 확인한다.

- [워크플로우의 머지 게이트](./workflow.md)와 필드가 일치하는가?
- `light`, `standard`, `high-risk` 작업이 불필요한 체크를 거짓으로 완료하지 않고
  `N/A` 또는 미실행 근거를 기록할 수 있는가?
- AI 결과가 확정 finding이 아니라 후보 지적으로 기록되는가?
- 검토 대상 commit SHA와 입력 범위, 사람의 재현·판정 근거가 남는가?
- 원문 로그 링크를 요구해 민감정보나 접근권한·보존기간 문제를 만들지 않는가?

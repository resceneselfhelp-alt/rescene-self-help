# Feature Specs

`standard`와 `high-risk` 작업은 `specs/<feature>/requirements.md`, `design.md`,
`tasks.md`를 사용한다. `light` 작업은 Issue 완료 조건으로 충분하다. 위험도 기준은
[`AGENTS.md`](../AGENTS.md), 전체 흐름은
[`docs/workflow.md`](../docs/workflow.md)를 따른다.

## 시작 방법

1. `_template/`을 `specs/<feature>/`로 복사한다.
2. planning·Issue 링크와 owner를 채운다.
3. `requirements.md`의 관찰 가능한 요구사항을 먼저 합의한다.
4. `design.md`에서 요구사항을 계약·흐름·실패·검증에 매핑한다.
5. `tasks.md`를 의존 순서대로 나누고 각 task에 요구사항과 검증을 연결한다.
6. 구현 중 동작·설계·작업이 바뀌면 해당 문서를 함께 갱신한다.
7. 마지막 consistency review에서 실제 route, command, response shape, UI state와
   문서를 비교한다.

## 추적성

- 모든 in-scope `REQ-###`는 하나 이상의 `T###`와 검증 방법을 가진다.
- 모든 `T###`는 관련 요구사항과 완료 조건을 가진다.
- planning은 왜와 성공 지표, spec은 기능 실행 계약, ADR/BDR은 장기 결정을 소유한다.
- 회고는 지속적으로 재사용할 교훈만 기록하며 활성 spec을 대신하지 않는다.

## Lifecycle And Approval

spec 상태는 `draft → approved → implemented`를 기본으로 하며, 중단하면 `cancelled`,
새 spec으로 대체하면 `superseded`를 사용한다.

- `draft`: 작성 중이며 구현 계약이 아니다.
- `approved`: 작업 DRI와 다른 팀원 1명이 검토했고 구현을 시작할 수 있다.
- `implemented`: 구현 PR이 머지되고 최종 consistency review가 완료됐다.
- `cancelled`: 구현하지 않기로 결정했으며 근거 Issue/BDR을 연결한다.
- `superseded`: 대체 spec의 상대 링크를 남긴다.

spec을 승인한 PR merge 또는 Issue의 명시적 승인을 approval evidence로 사용한다.
`reviewers`에는 검토 예정자가 아니라 실제 승인자를 기록하고 `updated`를 갱신한다.

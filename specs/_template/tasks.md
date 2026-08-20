---
title: ""
status: draft
owner: ""
created: YYYY-MM-DD
updated: YYYY-MM-DD
related_issue: []
related_requirements:
  - ./requirements.md
related_design:
  - ./design.md
reviewers: []
---

# Tasks: 기능 이름

작업은 한 번의 집중된 변경과 검증으로 완료할 수 있는 크기로 나눈다. 구현과 검증을
마친 직후에만 체크한다. 부분 완료는 체크하지 않고 남은 내용을 적는다.

## Foundation

- [ ] `T001` 작업 설명 (`REQ-001`)
  - Completion:
  - Verification: `<command or manual procedure>`

## Backend Contract

- [ ] `T002` 작업 설명 (`REQ-001`)
  - Completion:
  - Verification:

## Frontend Workflow

- [ ] `T003` 작업 설명 (`REQ-001`)
  - Completion:
  - Verification:

## Integration And Hardening

- [ ] `T004` 작업 설명 (`REQ-001`)
  - Completion:
  - Verification:

## Final Consistency Review

- [ ] `T999` spec과 구현 일치 검토 (all requirements)
  - Completion: route, command, response shape, state transition, UI state,
    문서와 실제 구현의 차이가 없거나 승인된 변경으로 spec에 반영됐다.
  - Verification: diff 검토와 관련 자동·수동 검증 결과를 PR에 기록한다.

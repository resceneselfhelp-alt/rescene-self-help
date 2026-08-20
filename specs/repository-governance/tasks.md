---
title: "저장소 협업 운영 기준 초기 구성 작업 목록"
status: draft
owner: willofi
created: 2026-08-17
updated: 2026-08-17
related_issue:
  - https://github.com/willofi/rescene-self-help/issues/7
related_requirements:
  - ./requirements.md
related_design:
  - ./design.md
reviewers: []
---

# Tasks: 저장소 협업 운영 기준 초기 구성

작업은 한 번의 집중된 변경과 검증으로 완료할 수 있는 크기로 나눈다. 구현과 검증을
마친 직후에만 체크한다. 부분 완료는 체크하지 않고 남은 내용을 적는다.

## Foundation

- [x] `T001` 저장소 공통 작업 기준과 루트 문서 진입점을 추가한다 (`REQ-001`, `REQ-004`)
  - Completion: `AGENTS.md`와 `README.md`가 협업 규칙과 관련 문서를 안내한다.
  - Verification: Markdown 상대 링크와 내용 수동 검토

## Backend Contract

- [x] `T002` Issue와 PR 입력 양식을 추가한다 (`REQ-002`)
  - Completion: Change/Bug Issue form과 PR template이 완료 조건, 검증, 검토 근거를 수집한다.
  - Verification: YAML 파싱과 양식 필드 수동 검토

## Frontend Workflow

- [x] `T003` 문서 구조와 feature spec 템플릿을 추가한다 (`REQ-001`, `REQ-004`)
  - Completion: `docs/` 인덱스·템플릿과 `specs/_template/`이 역할별로 연결된다.
  - Verification: Markdown 상대 링크와 템플릿 수동 검토

## Integration And Hardening

- [x] `T004` PR 제목과 commit 제목 검증 workflow를 추가한다 (`REQ-003`)
  - Completion: `main` 대상 PR에서 저장소의 커밋 형식을 검사한다.
  - Verification: workflow YAML 파싱; PR 생성 후 GitHub Actions 실행 확인

## Final Consistency Review

- [x] `T999` spec과 구현 일치 검토 (all requirements)
  - Completion: 문서, GitHub 양식, workflow, README가 `REQ-001`부터 `REQ-004`와 일치한다.
  - Verification: 상대 링크·YAML·공백 오류 검사와 Issue #7 완료 조건 대조

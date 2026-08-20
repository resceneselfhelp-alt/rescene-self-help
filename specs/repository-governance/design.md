---
title: "저장소 협업 운영 기준 초기 구성 설계"
status: draft
owner: willofi
created: 2026-08-17
updated: 2026-08-17
related_issue:
  - https://github.com/willofi/rescene-self-help/issues/7
related_requirements:
  - ./requirements.md
related_decisions: []
reviewers: []
---

# Design: 저장소 협업 운영 기준 초기 구성

## Overview

저장소 내부 파일을 단일 협업 기준으로 사용한다. `AGENTS.md`는 작업 규칙,
`docs/`는 운영 문서와 템플릿, `specs/`는 기능별 실행 계약, `.github/`는
GitHub 입력 양식과 PR 형식 검사를 소유한다.

## Current Repository Context

초기 커밋에는 빈 `README.md`만 있다. 애플리케이션 스택과 프로젝트 검사 명령은 아직
선정되지 않았다.

## Requirements Mapping

| Requirement | Design element | Verification |
| --- | --- | --- |
| `REQ-001` | `AGENTS.md`, `docs/workflow.md`, `docs/commit-convention.md` | 규칙과 링크 수동 검토 |
| `REQ-002` | `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md` | YAML 파싱 및 양식 필드 검토 |
| `REQ-003` | `.github/workflows/commit-message.yml` | YAML 파싱, PR에서 workflow 실행 확인 |
| `REQ-004` | `README.md`, `docs/README.md`, `specs/README.md`, 템플릿 | Markdown 링크 수동 검토 |

## Architecture And Ownership

| 위치 | 소유하는 계약 |
| --- | --- |
| `AGENTS.md` | 저장소 작업, 위험도, 검증, PR 공통 기준 |
| `docs/` | 운영 절차, 리뷰 기준, 정책, 장기 기록 템플릿 |
| `specs/` | 기능별 requirements, design, tasks와 그 템플릿 |
| `.github/` | GitHub Issue/PR 입력 양식과 PR 형식 검증 |

## Components And Interfaces

- Change Issue form은 위험도, 배경, 목표, 완료 조건, 비범위, 영향, 검증 계획을 받는다.
- Bug Issue form은 실제·기대 동작, 재현, 영향, 복구, 회귀 검증을 받는다.
- PR template은 Issue 링크, 검증 증거, 문서 영향, AI 검토, high-risk 독립 검토를 기록한다.
- commit-message workflow는 PR 제목과 GitHub API가 제공하는 PR commit 제목을 정규식으로 검사한다.

## Data Models And State

작업 상태는 GitHub Projects의 `Backlog → Ready → In Progress → In Review → Done`을
기본으로 하며, 실제 Projects 구성은 `docs/repository-setup.md` 체크리스트에서
추적한다.

## API, Event, Command, Or Wire Contracts

커밋과 PR 제목은 다음 형식을 따른다.

```text
<type>(<scope>): <subject> (#<issue>)
```

`type`은 `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf` 중 하나이고,
`scope`는 선택 사항이다.

## Key Flows

1. 작업자는 Issue에서 위험도와 완료 조건을 합의한다.
2. `standard` 또는 `high-risk` 작업자는 feature spec을 작성한다.
3. 작업자는 Issue 번호가 포함된 브랜치와 커밋을 만든다.
4. PR은 템플릿에 검증과 검토 근거를 기록한다.
5. workflow와 다른 팀원의 검토·승인을 거쳐 merge한다.

## UI And Content States

문서와 GitHub 양식은 코드 UI를 제공하지 않는다. 필수 필드는 GitHub Issue form이
누락 입력을 안내하고, 제목 형식 오류는 PR workflow가 실패 상태로 표시한다.

## Error Handling And Recovery

- 링크 또는 템플릿 오류는 문서 수정 PR로 복구한다.
- commit/PR 제목 형식 오류는 제목 또는 commit 메시지를 수정한 뒤 workflow를 재실행한다.
- 관리자 설정 누락은 `docs/repository-setup.md`에 남기고 적용 근거 Issue/PR을 연결한다.

## Security And Privacy

공통 문서는 개인 경로, secret, credential, private prompt를 기록하지 않는다. AI 도구와
데이터 허용 범위는 `docs/ai-usage-policy.md`를 원본으로 사용한다.

## Correctness And Operational Properties

workflow는 `main` 대상 PR만 읽기 권한으로 검사한다. 설정 실패 또는 프로젝트 CI 부재를
이유로 존재하지 않는 검사 명령을 요구하지 않는다.

## Testing And Evaluation Strategy

- 모든 YAML 파일을 파싱한다.
- 모든 Markdown 상대 링크를 확인한다.
- 미추적 파일을 포함한 공백 오류를 확인하고, 스테이징 후 `git diff --cached --check`를 실행한다.
- PR 생성 후 `commit-message` workflow가 통과하는지 확인한다.

## Migration, Compatibility, Rollout, And Rollback

기존 애플리케이션 코드나 공개 계약은 없다. 문제가 있으면 해당 문서 또는 GitHub 설정 파일을
되돌리는 PR로 복구한다. 실제 GitHub 관리자 설정은 이 변경의 rollout 범위 밖이다.

## Alternatives Considered

- 개인 agent 설정 파일을 공유 규칙으로 참조하지 않는다. 협업자의 환경에 의존하고 재현성이 낮기 때문이다.
- 외부 wiki만 운영 기준으로 사용하지 않는다. 저장소와 변경 이력이 분리되기 때문이다.

## Assumptions And Open Questions

- GitHub Actions가 PR commit 목록을 읽을 수 있는 기본 토큰 권한을 제공한다.
- 실제 branch protection과 Projects 설정은 후속 Issue에서 확인한다.

---
title: "저장소 협업 운영 기준 초기 구성"
status: draft
owner: willofi
created: 2026-08-17
updated: 2026-08-17
related_issue:
  - https://github.com/willofi/rescene-self-help/issues/7
related_planning: []
reviewers: []
---

# Requirements: 저장소 협업 운영 기준 초기 구성

## Problem And Goal

초기 README 외에 협업자가 공통으로 참조할 변경 관리 규칙, GitHub 템플릿,
문서 구조, feature spec 구조가 없다. 저장소 안의 문서와 설정만으로 Issue부터
PR 검토까지의 최소 흐름을 이해하고 적용할 수 있게 한다.

## Current Behavior

저장소에는 빈 README만 있으며, Issue·브랜치·커밋·PR·리뷰 기준과 문서 템플릿이
정의되어 있지 않다.

## Target Behavior

협업자는 루트 README와 공통 문서를 통해 작업 흐름을 찾고, GitHub의 Issue/PR
양식과 workflow를 사용해 변경을 추적·검증할 수 있다.

## Non-goals

- 제품 기능, 패키지 매니저, 프레임워크를 도입하지 않는다.
- GitHub branch protection, Projects, required check를 실제 관리자 권한으로 설정하지 않는다.
- 프로젝트 코드용 lint, typecheck, test, build CI를 도입하지 않는다.

## Domain Terms And Lifecycle

| 용어·상태 | 정의 |
| --- | --- |
| Issue | 변경의 목적, 범위, 완료 조건, 위험도를 기록하는 작업 단위 |
| Spec | `standard` 또는 `high-risk` 변경의 실행 계약 |
| PR | 변경 검토와 검증 증거를 연결하는 merge 요청 |
| `light` / `standard` / `high-risk` | 산출물과 검토 깊이를 결정하는 변경 위험도 |

## Requirements

### Capability: 공통 작업 기준

- `REQ-001`
  - WHEN 협업자가 저장소에서 변경 작업을 시작할 때,
  - THE SYSTEM SHALL `AGENTS.md`와 연결 문서에서 위험도, spec, 검증, 브랜치, PR 기준을 제공한다.

### Capability: 변경 추적과 PR 검토

- `REQ-002`
  - WHEN GitHub 사용자가 Change 또는 Bug Issue와 PR을 만들 때,
  - THE SYSTEM SHALL 목적, 완료 조건, 영향, 검증, AI 검토 증거를 입력할 수 있는 양식을 제공한다.

- `REQ-003`
  - WHEN `main` 대상 PR이 열리거나 갱신될 때,
  - THE SYSTEM SHALL PR 제목과 PR의 모든 commit 제목이 저장소의 커밋 형식을 따르는지 검사한다.

### Capability: 문서와 spec 발견성

- `REQ-004`
  - WHEN 협업자가 저장소 첫 화면 또는 문서 인덱스를 열 때,
  - THE SYSTEM SHALL 작업 흐름, 문서 구조, feature spec 템플릿, 관리자 설정 체크리스트로 이동할 수 있는 링크를 제공한다.

## Acceptance Matrix

| Requirement | Success | Empty/loading | Invalid/error | Unauthorized | Recovery |
| --- | --- | --- | --- | --- | --- |
| `REQ-001` | 공통 규칙과 연결 문서를 읽을 수 있다 | N/A | 링크 오류가 없다 | N/A | 문서를 수정하는 PR로 보완한다 |
| `REQ-002` | Issue/PR 양식이 필요한 입력란을 제공한다 | N/A | 필수 항목 누락을 GitHub가 안내한다 | GitHub 권한 정책을 따른다 | 양식을 수정하는 PR로 보완한다 |
| `REQ-003` | 형식 준수 PR이 workflow를 통과한다 | N/A | 형식 위반 제목을 workflow가 실패로 표시한다 | GitHub Actions 권한 정책을 따른다 | 제목 또는 workflow를 수정하고 재실행한다 |
| `REQ-004` | README와 인덱스에서 관련 문서를 찾을 수 있다 | N/A | 링크 오류가 없다 | N/A | 링크를 수정하는 PR로 보완한다 |

## Constraints

- 공통 문서는 개인 홈 경로, credential, 로컬 도구 상태, private prompt를 포함하지 않는다.
- GitHub 관리자 권한이 필요한 설정은 문서화만 하며 실제 적용은 범위 밖이다.
- 프로젝트 검사 명령이 정해지기 전에는 존재하지 않는 lint, typecheck, test, build 명령을 요구하지 않는다.

## Assumptions And Open Questions

- GitHub repository owner가 PR workflow와 관리자 설정 체크리스트를 검토한다.
- branch protection과 Projects 구성은 후속 작업에서 실제 적용 여부를 결정한다.

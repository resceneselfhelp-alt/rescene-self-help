# 협업 워크플로우

Issue는 요청, spec은 실행 계약, PR은 검토와 검증 증거, ADR/BDR은 장기 결정의
원본이다. 같은 내용을 여러 위치에 복사하지 않고 서로 링크한다.

## 역할과 의사결정

- 작업 DRI: Issue 범위, 구현, 검증, 문서 동기화를 책임진다.
- 리뷰어: 작성자와 다른 팀원으로서 요구사항과 위험을 독립적으로 확인한다.
- product DRI: 대상, 우선순위, 정책, 성공 지표를 결정한다.
- tech DRI: 시스템 경계, 기술 선택, 보안·운영 기준을 결정한다.
- 두 영역에 걸친 되돌리기 어려운 결정은 두 사람이 합의하고 BDR과 ADR을 상호
  링크한다. 합의되지 않은 항목은 `proposed`로 두고 구현하지 않는다.

## GitHub Projects 상태

`Backlog → Ready → In Progress → In Review → Done`을 기본 흐름으로 사용한다.
외부 의존성 때문에 진행할 수 없으면 상태를 유지한 채 `Blocked` 필드와 해제 조건을
기록한다. 한 사람은 원칙적으로 `In Progress` 작업을 하나만 소유한다.

## 작업 위험도

Issue 생성 시 `light`, `standard`, `high-risk` 중 하나를 선택한다. 분류 기준과
필수 산출물은 [AGENTS.md](../AGENTS.md)를 따른다. 작업 중 범위나 위험이 커지면
등급과 산출물을 즉시 올린다.

## 작업 흐름

1. 작업에 맞는 [Change](../.github/ISSUE_TEMPLATE/change.yml) 또는
   [Bug](../.github/ISSUE_TEMPLATE/bug.yml) 양식에 문제, 기대 결과, 완료 조건,
   비범위, 위험도, 문서 영향과 검증 계획을 작성한다.
2. 담당자·우선순위·의존성을 확인해 `Ready`로 옮긴다.
3. `standard`와 `high-risk` 작업은 `specs/<feature>/`에서 요구사항, 설계, 작업
   목록을 작성하고 합의한다.
4. 최신 `main`에서 `<type>/#<issue>-<summary>` 브랜치를 만들고 `In Progress`로
   옮긴다.
5. 의도 단위로 구현·검증·커밋한다. Draft PR을 일찍 열어 범위와 위험을 공유한다.
6. 머지 요청 전 실제 PR 템플릿의 검증·문서 영향·AI 후보 지적 처리를 완료하고
   `In Review`로 옮긴다.
7. 상대 팀원이 Issue 완료 조건, spec, 구현, 검증, AI 처리 근거를 독립적으로
   리뷰한다.
8. 승인과 적용 가능한 merge gate를 모두 충족한 뒤 squash merge하고 `Done`으로
   옮긴다. 후속 Issue와 필요한 회고를 갱신한다.

## Branch Protection And CI

기술 DRI는 첫 기능 PR 전에 `main`에 다음 보호 규칙을 설정한다.

- pull request 필수, 작성자 외 승인 1개
- 새 커밋 후 오래된 승인 무효화
- 모든 review conversation 해결
- 관리자 우회 금지 또는 예외 사유 기록
- `commit-message` workflow의 `validate-conventions` job을 required check로 지정
- squash merge의 commit title을 PR title로 사용하도록 설정

두 단계의 gate를 구분한다.

- 프로젝트 CI 도입 전: `commit-message` 통과 + 변경에 맞는 수동 검증 기록 +
  다른 팀원 확인. CI 도입 Issue를 연결한다.
- 프로젝트 CI 도입 후: 위 조건 + 저장소가 지정한 lint/typecheck/test/build
  required checks 통과.

CI가 없다는 이유로 존재하지 않는 check를 요구하지 않는다. GitHub 장애 등으로
보호 규칙을 우회해야 한다면 두 사람이 사유, 영향, 사후 검토 Issue를 PR에 남긴다.

## PR 크기와 머지 게이트

- 하나의 PR은 하나의 사용자 또는 운영 목적만 가진다.
- 기능 변경과 리팩터링, 대량 포맷 변경은 분리한다.
- 선행 PR이 있으면 의존 관계와 머지 순서를 적는다.
- Issue 완료 조건과 현재 spec이 구현과 일치한다.
- 검증 표에 실행·실패·미실행·N/A가 정확히 기록돼 있다.
- UI 변경은 스크린샷·영상, 비UI 변경은 재현 가능한 결과를 제공한다.
- 문서·API·디자인 영향이 갱신됐거나 영향 없음의 근거가 있다.
- 사람의 blocking 의견은 제기한 리뷰어가 resolve 또는 withdraw한다. GitHub의
  conversation resolution과 stale approval dismissal을 실제 gate로 사용한다.
- AI 후보는 사람이 검증하고 최종 severity와 채택·기각·후속 처리를 기록한다.
- 작성자 외 1명이 승인한다.

## 긴급 변경

일반적인 긴급 변경도 Issue, 별도 `fix/` 브랜치, PR, 다른 팀원 승인을 생략하지
않는다. 시간 때문에 검증 일부를 미루면 영향, 복구 절차, 후속 Issue와 완료 기한을
PR에 남긴다.

production 운영 전에는 [초기 설정 체크리스트](./repository-setup.md)에서 제한된
break-glass 담당자와 연락 절차를 확정한다. break-glass는 진행 중인 보안 사고,
데이터 손실 또는 중대한 서비스 중단에서 다른 팀원이 응답하지 않고 즉시 조치하지
않으면 피해가 커질 때만 허용한다. 실행자는 다음을 지킨다.

- 일시 면제할 수 있는 항목은 사전 Issue/PR 생성, 사전 상대 승인, 복구를 막는
  required check뿐이다. GitHub와 check가 정상 동작하면 가능한 항목은 그대로 지킨다.
- secret 보호, 변경 전 backup·rollback 준비, 가능한 최소 검증, 조치 기록은 면제할
  수 없다.
- Issue와 PR을 조치 전에 만들지 못했으면 복구 직후 즉시 생성하고, 적용한 commit과
  정확한 운영 변경을 연결한다.
- 가장 작고 되돌릴 수 있는 변경만 적용하고 backup·rollback 위치를 기록한다.
- 가능한 최소 검증과 관측 결과를 남긴다.
- 상대 팀원이 복귀하면 다음 계획된 배포 또는 기능 merge 전에 사후 리뷰·승인하고,
  정확한 기한을 Incident Issue에 명시한다.
- 예외 사용과 재발 방지 조치는 회의록이 아니라 Incident Issue와 필요 시 ADR에 남긴다.

# 저장소 초기 설정 체크리스트

파일만 추가해도 GitHub repository 설정과 Projects board는 자동으로 활성화되지 않는다.
기술 DRI가 아래 항목을 확인하고, 적용 근거가 되는 설정 화면 또는 Issue 링크를
기록한다.

## GitHub Repository

- [ ] 기본 브랜치를 `main`으로 설정했다.
- [ ] pull request 없이 `main`을 변경할 수 없게 했다.
- [ ] 작성자 외 승인 1개와 conversation resolution을 요구한다.
- [ ] 새 commit push 시 오래된 승인을 무효화한다.
- [ ] `commit-message / validate-conventions`를 required check로 설정했다.
- [ ] squash merge를 기본으로 하고 squash commit title은 PR title을 사용한다.
- [ ] `bug` label을 만들고 Issue form이 이를 적용하는지 확인했다.
- [ ] 관리자 우회 정책과 접근 가능한 관리자를 기록했다.

## GitHub Projects

- [ ] `Backlog`, `Ready`, `In Progress`, `In Review`, `Done` 상태를 만들었다.
- [ ] `Risk`에 `light`, `standard`, `high-risk` 값을 만들었다.
- [ ] `Blocked`와 해제 조건을 기록할 필드를 만들었다.
- [ ] Issue 생성·PR 연결·merge 시 상태 자동화를 가능한 범위에서 설정했다.

## CI And Delivery

- [ ] 현재 사용 가능한 lint/typecheck/test/build 명령을 `AGENTS.md` 또는 개발
  문서에 기록했다.
- [ ] 실제 project CI를 도입한 뒤 해당 check를 required로 전환했다.
- [ ] production 배포 전 primary/secondary incident 담당자와 연락 수단을 정했다.
- [ ] break-glass 사용 권한, rollback 위치, 사후 리뷰 방법을 두 사람이 확인했다.

## AI And Data

- [ ] [AI 사용 및 데이터 정책](./ai-usage-policy.md)의 승인 표를 검토했다.
- [ ] provider의 데이터 보존·학습 사용·처리 지역·삭제 정책을 검토했다.
- [ ] secret scanning과 로그 redaction 기준을 정했다.

## 적용 기록

- owner:
- completed date:
- evidence Issue/PR:
- 미완료 항목과 기한:

# AI 사용 및 데이터 정책

AI 도구는 팀의 검토·작성 보조 수단이며 권한 또는 최종 판단자가 아니다. 이 정책은
코드 작업과 제품 기능에서 AI 서비스로 전송할 수 있는 데이터의 기본값을 정한다.

## 기본 원칙

- secret, credential, access token, 인증서, 운영 데이터베이스 원문은 어떤 AI
  서비스에도 보내지 않는다.
- 개인정보·고객 콘텐츠는 승인된 제품 요구사항과 provider 결정, 사용자 고지,
  최소화·보존·삭제 기준이 모두 있을 때만 전송한다.
- private source는 저장소 소유자가 해당 workspace에서 명시적으로 허용한 도구만
  접근할 수 있다. 새 도구·plugin·외부 웹 서비스로 복사하기 전 승인을 받는다.
- AI 출력과 도구 호출은 최소 권한, 사람 확인, 재현 가능한 검증을 거친다.

## 승인 기록

팀은 최초 사용 전 아래 표를 채우거나 별도 ADR/BDR로 연결한다. 표에 없는 서비스는
private source·개인정보 처리에 승인되지 않은 것으로 본다.

| 서비스·workspace | 허용 데이터 | 금지 데이터 | 승인자 | 근거·약관 검토 | review date |
| --- | --- | --- | --- | --- | --- |
| 이 저장소에 사용자가 명시적으로 연결한 AI coding workspace | 작업 범위의 source와 문서 | secret, credential, 운영 데이터, 불필요한 개인정보 | repository owner | 현재 작업 승인 | 첫 production 배포 전 |

provider, retention, 학습 사용 여부, 데이터 처리 지역 또는 허용 범위가 바뀌면 기존
승인을 재사용하지 않고 ADR/BDR과 표를 갱신한다.

## PR 증빙

PR에는 사용 도구, 검토 commit SHA, 입력 범위만 기록한다. 원문 prompt·대화 로그는
링크하거나 보관하지 않는다. 재사용 가치가 있는 판단만 민감정보를 제거해
[`ai-review-log.md`](./ai-review-log.md)에 남긴다.

# 문서 운영 안내

문서는 팀의 문제 정의, 실행 계약, 검증 증거, 장기 결정을 서로 다른 위치에 보관한다.
본문은 한국어로 쓰고 파일명과 안정적 식별자는 ASCII kebab-case를 사용한다.
공유 SDD 관례와 맞추기 위한 템플릿의 고정 섹션 제목, 코드 식별자, 업계 표준 약어는
영어를 사용할 수 있다.
내부 문서는 상대 링크, 외부 Issue·PR·Figma는 영구 URL로 연결한다.

## 문서의 역할

| 위치 | 원본으로 기록하는 것 | 기록하지 않는 것 |
| --- | --- | --- |
| `planning/` | 문제, 사용자, 범위, 목표, 성공 지표, 릴리스 가설 | 구현 상세의 복사본 |
| `design/` | 여러 기능에 적용되는 UX 원칙, 디자인 시스템, Figma handoff 기준 | 기능별 화면·구현 설계 |
| `decisions/` | 되돌리기 어려운 기술·구조·운영 결정(ADR) | 단순 구현 세부·회의 대화 전문 |
| `business/` | 대상, 정책, 우선순위, KPI의 비즈니스 결정(BDR) | 기술 선택의 근거 |
| `meetings/` | 합의와 액션 아이템 | 결정의 유일한 원문 |
| `../specs/<feature>/` | 기능별 요구사항, UX·기술 설계, 검증 작업 | 제품 전략 전체 또는 장기 결정 |

AI 도구와 데이터 허용 범위는 [AI 사용 및 데이터 정책](./ai-usage-policy.md)이
원본이다.

기능별 사용자 흐름과 화면 상태는 해당 feature spec의 `design.md`가 원본이다.
`docs/design`은 여러 기능이 공유하는 원칙과 Figma 전달 기준만 소유한다.

## 공통 Metadata

기록 문서는 해당 디렉터리의 `_template.md`에서 시작한다. 공통 필드는 다음과 같다.

| 필드 | 형식 | 의미 |
| --- | --- | --- |
| `title` | string | 사람이 읽는 제목 |
| `owner` | GitHub handle 또는 팀 역할 | 갱신 책임자(DRI) |
| `created`, `updated` | `YYYY-MM-DD` | 최초 작성일과 마지막 의미 변경일 |
| `related_issue`, `related_pr`, `related_specs` | URL/상대 경로 배열 | 추적 가능한 원본 연결 |
| `reviewers` | GitHub handle 배열 | 실제 검토자 |

`status`는 문서 유형별 lifecycle을 따른다.

- planning: `draft`, `proposed`, `accepted`, `cancelled`, `superseded`
- design: `draft`, `proposed`, `accepted`, `superseded`
- ADR/BDR: `proposed`, `accepted`, `rejected`, `deprecated`, `superseded`
- meeting: 상태 필드를 사용하지 않는다.

`accepted` ADR/BDR의 결정 본문과 근거는 동결한다. 오탈자, 링크, `status`,
`updated`, `superseded_by` 같은 lifecycle metadata만 갱신할 수 있으며 변경 이유를
커밋에 남긴다. 결정 자체를 바꾸려면 새 ADR/BDR을 만들고 상호 링크한다.

고정된 14일 SLA는 두지 않는다. `proposed` 문서는 팀의 정기 planning/review에서
확인하며, 기한이 중요한 결정은 문서에 `review_date`와 담당 Issue를 둔다.

## Ownership And Review

- planning/BDR: product DRI 작성, design·tech 영향 영역 검토
- design: design DRI 작성, frontend와 접근성 영향 영역 검토
- feature spec/ADR: tech DRI 작성, 관련 frontend/backend 담당 검토
- meeting: 진행자 작성, 액션 담당자가 내용 확인
- 모든 PR: 문서 영향이 `없음`인지, 갱신한 경로가 무엇인지 명시

작업 순서는 [워크플로우](./workflow.md), 리뷰 기준은
[코드리뷰 가이드](./review-guide.md)를 따른다. 저장소를 처음 활성화할 때는
[초기 설정 체크리스트](./repository-setup.md)를 완료한다.

# 커밋 컨벤션

## 형식

```text
<type>(<scope>): <subject> (#<issue>)
```

PR 제목도 같은 형식을 사용한다. squash merge 시 PR 제목이 `main`에 남는 commit
제목이 되므로 `.github/workflows/commit-message.yml`은 PR 제목과 개별 commit 제목을
모두 검사한다.

- `scope`는 선택이며 실제 경계를 표현한다: `frontend`, `backend`,
  `design-system`, `utils`, `ai-conventions`, `docs`, `ci`.
- Issue 번호는 원칙적으로 필수다. 번호가 아직 없으면 Issue를 먼저 만든다.
- 제목은 짧고 구체적으로, PR 안에서는 한국어 또는 영어 한 언어로 일관되게 쓴다.
- 마침표·이모지·모호한 표현(`update`, `fix stuff`)은 사용하지 않는다.
- `.github/workflows/commit-message.yml`이 PR 제목과 모든 commit 제목을 이 형식으로 검사한다.

## Type

| Type | 용도 |
| --- | --- |
| `feat` | 사용자 가치가 있는 기능 |
| `fix` | 결함 수정 |
| `docs` | 문서만 변경 |
| `refactor` | 관찰 가능한 동작 없는 구조 개선 |
| `test` | 테스트 변경 |
| `chore` | 설정·도구·의존성 유지보수 |
| `perf` | 성능 개선 |

예시:

```text
feat(frontend): add clip grid (#12)
fix(backend): reject malformed clip payload (#18)
docs(workflow): define AI review evidence (#8)
```

## 기준

- 한 커밋은 독립적으로 이해·되돌리기·검증 가능한 하나의 의도다.
- 커밋 전 diff와 민감정보 포함 여부를 확인한다.
- 생성물·포맷·리팩터링은 기능 변경과 섞지 않는다.
- 본문은 호환성, 마이그레이션, 검증 한계처럼 제목만으로 부족할 때만 쓴다.
- PR 전 WIP 커밋을 정리한다. squash merge가 기본이지만 리뷰에 의미 있는
  커밋 흐름은 유지할 수 있다.

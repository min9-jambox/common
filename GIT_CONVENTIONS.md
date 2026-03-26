# Git 컨벤션

## 브랜치 전략

```
feature/{module}/{description}    → 신규 기능
fix/{module}/{description}        → 버그 수정
refactor/{module}/{description}   → 리팩토링
hotfix/{module}/{description}     → 긴급 수정
```

예시: `feature/core/add-api-response`, `fix/data/n-plus-one-query`

## 커밋 메시지

```
type(scope): 설명

[선택] 본문 - 변경 이유, 상세 설명
[선택] BREAKING CHANGE: 하위 호환성이 깨지는 변경 설명
```

### type

- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `refactor`: 기능 변경 없는 코드 개선
- `test`: 테스트 추가/수정
- `docs`: 문서 변경
- `chore`: 빌드, 설정 등 기타 변경
- `perf`: 성능 개선

### scope

모듈명을 사용한다: `core`, `data`, `security`, `test`, `web`

### 예시

```
feat(core): Add sealed class Result wrapper for API responses
fix(data): Fix N+1 query in BaseEntity auditing
refactor(security): Replace deprecated WebSecurityConfigurerAdapter
test(test): Add IntegrationTestBase with TestContainers
docs(web): Update GlobalExceptionHandler KDoc
chore: Upgrade Spring Boot to 3.3.0
```

## PR 규칙

- PR은 모듈 단위로 분리하여 작성한다
- PR 제목은 커밋 메시지 형식을 따른다
- breaking change가 포함된 PR은 제목에 `!`를 붙인다 (예: `feat(core)!: ...`)
- 리뷰어 최소 1명 승인 후 머지한다

## 버전 관리

- Semantic Versioning (major.minor.patch) 을 따른다
- breaking change → major 버전 증가
- 신규 기능 → minor 버전 증가
- 버그 수정 → patch 버전 증가

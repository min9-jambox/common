# Jambox Common Library

## 프로젝트 개요

Jambox 플랫폼의 공통 라이브러리 멀티 모듈 프로젝트.
각 마이크로서비스(core-platform, senior-care-platform, infra-platform 등)에서 Maven 의존성으로 참조한다.

## 기술 스택

- **Language:** Kotlin
- **Framework:** Spring Boot, Spring Cloud
- **Build:** Gradle (Kotlin DSL)
- **Package Namespace:** `com.jambox.*`

## 모듈 구성

```
jambox-core/        → 순수 Kotlin 유틸리티 (프레임워크 비의존)
jambox-data/        → Spring Data JPA 공통 모듈
jambox-security/    → Spring Security 인증/인가 공통 모듈
jambox-test/        → 테스트 유틸리티
jambox-web/         → Spring Web 공통 모듈
```

## 의존성 규칙

```
jambox-core (의존성 없음 - 최하위 레이어)
    ↑
    ├── jambox-web       (+spring-web)
    ├── jambox-security  (+spring-security)
    └── jambox-data      (+spring-data-jpa)
            ↑
        jambox-test      (전체 모듈 통합)
```

- `jambox-core`는 어떠한 Spring 의존성도 가지지 않는다.
- 각 모듈은 자신보다 하위 레이어 모듈만 의존할 수 있다.
- 순환 의존성(Circular Dependency)을 절대 만들지 않는다.
- `jambox-test`만 전체 모듈을 의존할 수 있다.

## 코드 컨벤션

코드 작성 시 반드시 아래 컨벤션 문서를 참조한다.

- **공통 컨벤션:** `./CONVENTIONS.md` — 네이밍, Kotlin 스타일, Spring, 로깅
- **Git 컨벤션:** `./GIT_CONVENTIONS.md` — 브랜치, 커밋, PR, 버전 관리
- **모듈별 컨벤션:** 각 모듈의 `CONVENTIONS.md` — 모듈 특화 규칙

## 빌드 및 배포

```bash
# 전체 빌드
./gradlew build

# 로컬 Maven 배포
./gradlew publishToMavenLocal

# 특정 모듈 빌드
./gradlew :jambox-core:build
```

## 주의사항

- 공통 라이브러리이므로 breaking change 시 모든 소비 서비스에 영향이 간다.
- API 변경 시 하위 호환성을 유지하거나 major 버전을 올린다.
- 특정 도메인 로직은 이 라이브러리에 포함하지 않는다.

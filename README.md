# Jambox Common Library

Jambox 플랫폼 전반에서 공유되는 공통 라이브러리 모듈입니다.
각 서비스(core-platform, senior-care-platform, infra-platform 등)에서 Maven 의존성으로 참조하여 사용합니다.

## 모듈 구조

```
jambox/common/source/
├── jambox-core/        # 순수 Kotlin 유틸리티 (프레임워크 비의존)
├── jambox-data/        # 데이터 영속화 공통 모듈
├── jambox-security/    # 인증/인가 공통 모듈
├── jambox-test/        # 테스트 유틸리티
└── jambox-web/         # Web 계층 공통 모듈
```

## 모듈 상세

### jambox-core

프레임워크에 의존하지 않는 순수 Kotlin 유틸리티 모듈입니다.

- 공통 예외 클래스 (Exception hierarchy)
- 표준 응답 DTO (Response envelope)
- 유틸리티 함수 및 확장 함수
- 공통 상수 및 Enum 정의

> 다른 모든 jambox 모듈의 기반이 되므로 외부 프레임워크 의존성을 최소화합니다.

### jambox-data

Spring Data JPA 기반의 데이터 영속화 공통 모듈입니다.

- BaseEntity (생성일시, 수정일시, 생성자, 수정자 등 공통 필드)
- JPA Auditing 설정
- 공통 Repository 패턴 및 인터페이스
- QueryDSL 공통 지원 유틸리티

**의존성:** `jambox-core`, `spring-boot-starter-data-jpa`

### jambox-security

Spring Security 기반의 인증/인가 공통 모듈입니다.

- JWT 토큰 생성, 검증, 파싱
- Spring Security 공통 설정 (SecurityFilterChain)
- 인증 필터 및 인가 처리
- 사용자 컨텍스트 관리 (SecurityContext)

**의존성:** `jambox-core`, `spring-boot-starter-security`

### jambox-test

테스트 코드 작성을 위한 공통 유틸리티 모듈입니다.

- 테스트 픽스처 팩토리 (Test Fixture Factory)
- Mock 객체 생성 헬퍼
- 통합 테스트 기반 설정 (TestContainers 등)
- 커스텀 Assertion 유틸리티

**의존성:** `jambox-core`, `jambox-data`, `jambox-security`, `jambox-web`, 테스트 라이브러리

### jambox-web

Spring Web 기반의 웹 계층 공통 모듈입니다.

- 글로벌 예외 핸들러 (`@RestControllerAdvice`)
- HTTP 필터 및 인터셉터 (로깅, 요청 추적 등)
- 공통 Request/Response 래퍼
- API 버전 관리 지원

**의존성:** `jambox-core`, `spring-boot-starter-web`

## 모듈 의존성 관계

```
jambox-core  (의존성 없음)
    ↑
    ├── jambox-web       (+spring-web)
    ├── jambox-security  (+spring-security)
    └── jambox-data      (+spring-data-jpa)
            ↑
        jambox-test      (전체 모듈 + test libs)
```

## 사용 방법

### Gradle (Kotlin DSL)

```kotlin
dependencies {
    implementation("com.jambox:jambox-core:${jamboxVersion}")
    implementation("com.jambox:jambox-web:${jamboxVersion}")
    implementation("com.jambox:jambox-security:${jamboxVersion}")
    implementation("com.jambox:jambox-data:${jamboxVersion}")
    testImplementation("com.jambox:jambox-test:${jamboxVersion}")
}
```

### 필요한 모듈만 선택적으로 의존

```kotlin
// 예: Web API 서비스
dependencies {
    implementation("com.jambox:jambox-core:${jamboxVersion}")
    implementation("com.jambox:jambox-web:${jamboxVersion}")
    implementation("com.jambox:jambox-security:${jamboxVersion}")
}
```

## 패키지 구조

```
com.jambox.core/        # jambox-core
com.jambox.data/        # jambox-data
com.jambox.security/    # jambox-security
com.jambox.test/        # jambox-test
com.jambox.web/         # jambox-web
```

## 빌드 및 배포

```bash
# 전체 빌드
./gradlew build

# 로컬 Maven 저장소에 배포
./gradlew publishToMavenLocal

# 특정 모듈만 빌드
./gradlew :jambox-core:build
```

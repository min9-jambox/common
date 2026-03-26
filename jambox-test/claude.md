# jambox-test

## 모듈 개요

테스트 코드 작성을 위한 공통 유틸리티 모듈.
테스트 픽스처, Mock 팩토리, 통합 테스트 설정, 커스텀 Assertion을 제공한다.

## 패키지 구조

```
com.jambox.test/
├── fixture/        → 테스트 픽스처 팩토리
├── mock/           → Mock 객체 생성 헬퍼
├── config/         → 통합 테스트 기반 설정
├── container/      → TestContainers 설정
├── assertion/      → 커스텀 Assertion 유틸리티
└── annotation/     → 테스트용 커스텀 어노테이션
```

## 의존성

```kotlin
dependencies {
    api(project(":jambox-core"))
    api(project(":jambox-data"))
    api(project(":jambox-security"))
    api(project(":jambox-web"))
    api("org.springframework.boot:spring-boot-starter-test")
    api("io.mockk:mockk")
    api("org.testcontainers:testcontainers")
    api("org.testcontainers:junit-jupiter")
    api("org.testcontainers:mysql")  // 또는 postgresql
}
```

## 핵심 구현 가이드

### 테스트 픽스처 팩토리 (fixture/)

```kotlin
// Builder 패턴으로 테스트 데이터 생성
object UserFixture {
    fun create(
        id: Long = 1L,
        name: String = "테스트사용자",
        email: String = "test@jambox.com",
        role: Role = Role.USER
    ): User = User(id = id, name = name, email = email, role = role)
}
```

### 통합 테스트 베이스 (config/)

```kotlin
@SpringBootTest
@ActiveProfiles("test")
@Testcontainers
abstract class IntegrationTestBase {
    companion object {
        @Container
        val mysqlContainer = MySQLContainer("mysql:8.0")
            .withDatabaseName("test")

        @DynamicPropertySource
        @JvmStatic
        fun properties(registry: DynamicPropertyRegistry) {
            registry.add("spring.datasource.url", mysqlContainer::getJdbcUrl)
            registry.add("spring.datasource.username", mysqlContainer::getUsername)
            registry.add("spring.datasource.password", mysqlContainer::getPassword)
        }
    }
}
```

### 커스텀 어노테이션 (annotation/)

```kotlin
@Target(AnnotationTarget.CLASS)
@Retention(AnnotationRetention.RUNTIME)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
@Testcontainers
annotation class JamboxIntegrationTest

@Target(AnnotationTarget.CLASS)
@Retention(AnnotationRetention.RUNTIME)
@WebMvcTest
@ActiveProfiles("test")
annotation class JamboxWebTest
```

## 코딩 규칙

코드 작성 시 컨벤션 문서를 참조한다.

- **공통:** `../CONVENTIONS.md`
- **모듈 특화:** `./CONVENTIONS.md` — 테스트 네이밍, Given-When-Then, MockK, 픽스처 팩토리, 통합 테스트 컨벤션

## 주의사항

- 이 모듈은 `testImplementation`으로만 의존한다 (런타임에 포함 금지)
- 테스트 데이터는 fixture 팩토리를 통해서만 생성한다 (하드코딩 금지)
- 공통 테스트 유틸만 포함하고, 특정 도메인 테스트 코드는 각 서비스에 둔다
- 테스트 간 상태 공유를 피한다 (각 테스트는 독립적으로 실행 가능해야 함)

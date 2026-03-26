# Jambox 코드 컨벤션

> 참고 문서:
> - Kotlin 공식 코딩 컨벤션: https://kotlinlang.org/docs/coding-conventions.html
> - Kotlin 공식 스타일 가이드: https://developer.android.com/kotlin/style-guide
> - Spring Framework 코딩 컨벤션: https://github.com/spring-projects/spring-framework/wiki/Code-Style

## 네이밍 규칙

- 클래스/인터페이스: `PascalCase` (예: `JamboxException`, `ApiResponse`)
- 함수/변수: `camelCase` (예: `findById`, `userName`)
- 상수: `UPPER_SNAKE_CASE` (예: `MAX_RETRY_COUNT`, `DEFAULT_PAGE_SIZE`)
- 패키지: 소문자, 점 구분 (예: `com.jambox.core.exception`)
- 파일명: 클래스명과 동일 (예: `JamboxException.kt`)
- 확장 함수 파일: `{Target}Extensions.kt` (예: `StringExtensions.kt`)
- 테스트 클래스: `{ClassName}Test.kt` (예: `ApiResponseTest.kt`)

## Kotlin 스타일

```kotlin
// ✅ GOOD: 불변(val) 기본, data class 활용, named parameter
data class CreateUserRequest(
    val name: String,
    val email: String,
    val role: Role = Role.USER
)

// ❌ BAD: var 사용, 일반 class
class CreateUserRequest {
    var name: String = ""
    var email: String = ""
}

// ✅ GOOD: sealed class로 제한된 계층 표현
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: ErrorResponse) : Result<Nothing>()
}

// ✅ GOOD: 확장 함수를 통한 유틸리티
fun String.toSlug(): String =
    this.lowercase().replace(Regex("[^a-z0-9]"), "-")

// ✅ GOOD: scope function 적절히 활용
fun createUser(request: CreateUserRequest): User =
    User(name = request.name, email = request.email).also {
        log.info("User created: ${it.id}")
    }

// ❌ BAD: nullable 남용
fun findUser(id: Long): User?  // 없으면 예외를 던지는 게 나은 경우

// ✅ GOOD: 명시적 예외 처리
fun getUser(id: Long): User =
    userRepository.findByIdOrNull(id)
        ?: throw NotFoundException("User not found: $id")
```

## 함수 작성 규칙

- 함수 길이는 30줄 이내를 권장한다.
- 파라미터가 3개 이상이면 줄바꿈하여 정렬한다.
- 단일 표현식 함수는 `=` 형태를 사용한다.
- Boolean 반환 함수는 `is`, `has`, `can` 접두사를 사용한다.

```kotlin
// ✅ 단일 표현식
fun isValid(): Boolean = name.isNotBlank() && email.contains("@")

// ✅ 파라미터 줄바꿈
fun createOrder(
    userId: Long,
    items: List<OrderItem>,
    couponCode: String? = null,
    deliveryAddress: Address
): Order {
    // ...
}
```

## 주석 및 문서화

- 모든 public API에 KDoc 주석을 작성한다.
- 내부 구현에는 `//` 주석으로 의도(why)를 설명한다.
- TODO는 `// TODO(작성자): 내용` 형식을 따른다.

```kotlin
/**
 * 사용자를 조회한다.
 *
 * @param id 사용자 ID
 * @return 사용자 정보
 * @throws NotFoundException 사용자가 존재하지 않는 경우
 */
fun getUser(id: Long): User

// TODO(mingu): 캐시 적용 필요 - 2026 Q2
```

## Spring 컨벤션

- 생성자 주입을 기본으로 사용한다 (`@Autowired` 생략).
- `@Component`, `@Service`, `@Repository` 역할에 맞게 사용한다.
- 설정 값은 `@ConfigurationProperties`로 타입 세이프하게 바인딩한다.
- Bean 등록 시 `@Configuration` + `@Bean`을 우선 사용한다.

```kotlin
// ✅ GOOD: 생성자 주입 (Kotlin은 @Autowired 불필요)
@Service
class UserService(
    private val userRepository: UserRepository,
    private val eventPublisher: ApplicationEventPublisher
) {
    // ...
}

// ✅ GOOD: ConfigurationProperties
@ConfigurationProperties(prefix = "jambox.jwt")
data class JwtProperties(
    val secretKey: String,
    val accessTokenExpiration: Long = 3600,
    val refreshTokenExpiration: Long = 604800
)
```

## 로깅 컨벤션

- SLF4J + Logback 사용, `companion object`에 logger 선언한다.
- 로그 레벨: ERROR(장애), WARN(주의), INFO(비즈니스 흐름), DEBUG(개발용)
- 민감 정보(비밀번호, 토큰 등)를 로그에 포함하지 않는다.

```kotlin
@Service
class UserService(...) {
    companion object {
        private val log = LoggerFactory.getLogger(UserService::class.java)
    }

    fun getUser(id: Long): User {
        log.debug("Finding user: id={}", id)
        // ...
    }
}
```


# jambox-web 코딩 규칙

> 공통 컨벤션: `../CONVENTIONS.md`
> 참고: https://docs.spring.io/spring-framework/reference/web/webmvc.html

## Controller 컨벤션 (서비스 모듈에서 작성 시 참고)

```kotlin
// ✅ GOOD: REST API 컨트롤러 구조
@RestController
@RequestMapping("/api/v1/users")
class UserController(
    private val userService: UserService
) {
    @GetMapping("/{id}")
    fun getUser(@PathVariable id: Long): ApiResponse<UserResponse> =
        ApiResponse.ok(userService.getUser(id))

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    fun createUser(
        @Valid @RequestBody request: CreateUserRequest,
        @CurrentUser userId: Long
    ): ApiResponse<UserResponse> =
        ApiResponse.ok(userService.createUser(request, userId))
}
```

- URL은 kebab-case, 복수형 명사 사용 (예: `/api/v1/order-items`)
- API 버전은 URL 경로에 포함 (`/api/v1/`, `/api/v2/`)
- 응답은 반드시 `ApiResponse<T>`로 래핑
- 요청 DTO에 `@Valid` 적용, Validation 어노테이션은 DTO에 선언

## 요청/응답 DTO 컨벤션

```kotlin
// ✅ Request DTO: ~Request 접미사
data class CreateUserRequest(
    @field:NotBlank(message = "이름은 필수입니다")
    @field:Size(max = 50)
    val name: String,

    @field:Email(message = "유효한 이메일 형식이 아닙니다")
    val email: String
)

// ✅ Response DTO: ~Response 접미사, from() 팩토리 메서드
data class UserResponse(
    val id: Long,
    val name: String,
    val email: String,
    val role: String
) {
    companion object {
        fun from(user: User) = UserResponse(
            id = user.id,
            name = user.name,
            email = user.email,
            role = user.role.name
        )
    }
}
```

## Filter/Interceptor 컨벤션

- 필터 순서는 `@Order` 어노테이션으로 명시적 지정
- 요청 추적을 위해 MDC(Mapped Diagnostic Context)를 활용
- 로깅은 구조화된 로그(Structured Logging) 형식 사용
- 필터 체인: `RequestTraceFilter → LoggingFilter → Security Filters → ...`

## 예외 처리 컨벤션

```kotlin
// ✅ 에러 응답 형식 통일
{
    "success": false,
    "data": null,
    "error": {
        "code": "NOT_FOUND",
        "message": "User not found: 123",
        "timestamp": "2026-03-26T10:30:00"
    }
}
```

- 예외 핸들러는 jambox-core의 `JamboxException` 계층 기반
- 클라이언트에 스택 트레이스를 절대 노출하지 않는다
- 5xx 에러는 로그에 상세 정보를 남기고, 클라이언트에는 일반 메시지 반환

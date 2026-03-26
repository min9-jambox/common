# jambox-security 코딩 규칙

> 공통 컨벤션: `../CONVENTIONS.md`
> 참고: https://docs.spring.io/spring-security/reference/

## 설정 클래스 컨벤션

```kotlin
// ✅ GOOD: DSL 스타일 SecurityFilterChain 구성
@Configuration
@EnableWebSecurity
class SecurityConfig(
    private val jwtAuthenticationFilter: JwtAuthenticationFilter,
    private val jwtAuthenticationEntryPoint: JwtAuthenticationEntryPoint
) {
    @Bean
    fun securityFilterChain(http: HttpSecurity): SecurityFilterChain =
        http
            .csrf { it.disable() }
            .sessionManagement { it.sessionCreationPolicy(SessionCreationPolicy.STATELESS) }
            .authorizeHttpRequests {
                it.requestMatchers("/api/v1/auth/**").permitAll()
                  .anyRequest().authenticated()
            }
            .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter::class.java)
            .exceptionHandling { it.authenticationEntryPoint(jwtAuthenticationEntryPoint) }
            .build()
}
```

- `WebSecurityConfigurerAdapter`(deprecated) 대신 `SecurityFilterChain` Bean 방식 사용
- Lambda DSL 스타일로 구성한다
- 설정 클래스는 `@Configuration` + `@EnableWebSecurity`를 함께 선언

## 보안 관련 값 관리

```kotlin
// ✅ GOOD: @ConfigurationProperties로 외부화
@ConfigurationProperties(prefix = "jambox.jwt")
data class JwtProperties(
    val secretKey: String,           // 환경변수 또는 Vault에서 주입
    val accessTokenExpiration: Long = 3600,
    val refreshTokenExpiration: Long = 604800,
    val issuer: String = "jambox"
)

// ❌ BAD: 하드코딩 절대 금지
const val SECRET_KEY = "my-secret-key"
```

- Secret key, 토큰 만료 시간 등은 반드시 외부 설정에서 주입
- 프로덕션에서는 환경변수 또는 Secret Manager(Vault 등) 사용

## Filter 컨벤션

- Filter 순서는 `@Order` 어노테이션으로 명시적 지정
- 인증 실패 시 jambox-core의 공통 예외(`UnauthorizedException`)를 활용
- Filter 내에서 응답을 직접 쓸 때는 `ObjectMapper`를 주입받아 JSON 직렬화

## 인가 컨벤션

- 메서드 수준 보안은 `@PreAuthorize` 사용 (`@Secured` 대신)
- 역할 기반: `@PreAuthorize("hasRole('ADMIN')")`
- 커스텀 권한: `@PreAuthorize("@authChecker.canAccess(#id)")`

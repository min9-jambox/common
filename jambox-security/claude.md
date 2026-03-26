# jambox-security

## 모듈 개요

Spring Security 기반의 인증/인가 공통 모듈.
JWT 토큰 처리, SecurityFilterChain 설정, 사용자 컨텍스트 관리를 제공한다.

## 패키지 구조

```
com.jambox.security/
├── jwt/            → JWT 토큰 생성, 검증, 파싱
├── config/         → Spring Security 공통 설정
├── filter/         → 인증 필터 (JwtAuthenticationFilter 등)
├── handler/        → 인증/인가 실패 핸들러
├── context/        → 사용자 컨텍스트 (SecurityContext 기반)
└── annotation/     → 커스텀 보안 어노테이션
```

## 의존성

```kotlin
dependencies {
    api(project(":jambox-core"))
    api("org.springframework.boot:spring-boot-starter-security")
    implementation("io.jsonwebtoken:jjwt-api")
    runtimeOnly("io.jsonwebtoken:jjwt-impl")
    runtimeOnly("io.jsonwebtoken:jjwt-jackson")
}
```

## 핵심 구현 가이드

### JWT 토큰 처리 (jwt/)

```kotlin
class JwtTokenProvider(
    private val secretKey: String,
    private val accessTokenExpiration: Long,
    private val refreshTokenExpiration: Long
) {
    fun generateAccessToken(userId: Long, roles: List<String>): String
    fun generateRefreshToken(userId: Long): String
    fun validateToken(token: String): Boolean
    fun extractUserId(token: String): Long
    fun extractRoles(token: String): List<String>
}
```

### 인증 필터 (filter/)

```kotlin
class JwtAuthenticationFilter(
    private val jwtTokenProvider: JwtTokenProvider
) : OncePerRequestFilter() {
    // Authorization 헤더에서 Bearer 토큰 추출
    // 토큰 검증 후 SecurityContext에 인증 정보 설정
}
```

### 사용자 컨텍스트 (context/)

```kotlin
object SecurityContextHolder {
    fun getCurrentUserId(): Long
    fun getCurrentRoles(): List<String>
    fun isAuthenticated(): Boolean
}
```

### 커스텀 어노테이션 (annotation/)

```kotlin
@Target(AnnotationTarget.FUNCTION)
@Retention(AnnotationRetention.RUNTIME)
annotation class RequireRole(vararg val roles: String)

@Target(AnnotationTarget.VALUE_PARAMETER)
@Retention(AnnotationRetention.RUNTIME)
annotation class CurrentUser
```

## 코딩 규칙

코드 작성 시 컨벤션 문서를 참조한다.

- **공통:** `../CONVENTIONS.md`
- **모듈 특화:** `./CONVENTIONS.md` — SecurityFilterChain, 보안 값 관리, Filter, 인가 컨벤션

## 주의사항

- 비밀키를 소스코드에 절대 하드코딩하지 않는다
- Refresh token rotation 전략을 구현한다
- CORS 설정은 이 모듈에서 기본값을 제공하되, 각 서비스에서 오버라이드 가능하게 한다
- 비밀번호 인코딩은 `BCryptPasswordEncoder`를 기본으로 사용한다
- 보안 관련 로그에 토큰 값이나 비밀번호를 절대 포함하지 않는다

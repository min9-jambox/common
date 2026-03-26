# jambox-web

## 모듈 개요

Spring Web 기반의 웹 계층 공통 모듈.
글로벌 예외 핸들러, HTTP 필터/인터셉터, 공통 Request/Response 처리를 제공한다.

## 패키지 구조

```
com.jambox.web/
├── exception/      → 글로벌 예외 핸들러 (@RestControllerAdvice)
├── filter/         → HTTP 필터 (로깅, 요청 추적 등)
├── interceptor/    → HandlerInterceptor 구현
├── resolver/       → HandlerMethodArgumentResolver
├── config/         → WebMvc 공통 설정
└── support/        → 요청/응답 래퍼, 유틸리티
```

## 의존성

```kotlin
dependencies {
    api(project(":jambox-core"))
    api("org.springframework.boot:spring-boot-starter-web")
}
```

## 핵심 구현 가이드

### 글로벌 예외 핸들러 (exception/)

```kotlin
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(JamboxException::class)
    fun handleJamboxException(e: JamboxException): ResponseEntity<ApiResponse<Nothing>> {
        return ResponseEntity
            .status(e.httpStatus)
            .body(ApiResponse.error(e.errorCode, e.message))
    }

    @ExceptionHandler(MethodArgumentNotValidException::class)
    fun handleValidation(e: MethodArgumentNotValidException): ResponseEntity<ApiResponse<Nothing>> {
        val message = e.bindingResult.fieldErrors
            .joinToString(", ") { "${it.field}: ${it.defaultMessage}" }
        return ResponseEntity
            .badRequest()
            .body(ApiResponse.error("VALIDATION_ERROR", message))
    }

    @ExceptionHandler(Exception::class)
    fun handleUnexpected(e: Exception): ResponseEntity<ApiResponse<Nothing>> {
        // 로깅 후 500 응답
        return ResponseEntity
            .internalServerError()
            .body(ApiResponse.error("INTERNAL_ERROR", "서버 내부 오류가 발생했습니다."))
    }
}
```

### 요청 추적 필터 (filter/)

```kotlin
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
class RequestTraceFilter : OncePerRequestFilter() {
    // X-Request-Id 헤더 확인 또는 UUID 생성
    // MDC에 traceId 설정 → 로그 추적에 활용
    // 요청/응답 로깅
}
```

### 커스텀 ArgumentResolver (resolver/)

```kotlin
// @CurrentUser 어노테이션과 함께 사용
class CurrentUserArgumentResolver : HandlerMethodArgumentResolver {
    // SecurityContext에서 인증된 사용자 정보를 Controller 파라미터로 주입
}
```

## 코딩 규칙

코드 작성 시 컨벤션 문서를 참조한다.

- **공통:** `../CONVENTIONS.md`
- **모듈 특화:** `./CONVENTIONS.md` — Controller, DTO, Filter/Interceptor, 예외 처리 컨벤션

## 주의사항

- 도메인 특화 Controller는 이 모듈에 포함하지 않는다
- 필터에서 요청 본문을 소비할 경우 `ContentCachingRequestWrapper`를 사용한다
- CORS 설정은 jambox-security 모듈과 협력하여 처리한다
- API 문서화는 SpringDoc(OpenAPI 3)을 사용한다 (참고: https://springdoc.org/)

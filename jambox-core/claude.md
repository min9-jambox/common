# jambox-core

## 모듈 개요

프레임워크에 의존하지 않는 순수 Kotlin 공통 유틸리티 모듈.
모든 jambox 모듈의 기반(foundation)이 되므로 외부 프레임워크 의존성을 절대 추가하지 않는다.

## 패키지 구조

```
com.jambox.core/
├── exception/      → 공통 예외 클래스 계층
├── response/       → 표준 API 응답 DTO
├── extension/      → Kotlin 확장 함수
├── constant/       → 공통 상수
├── enum/           → 공통 Enum 정의
└── util/           → 유틸리티 클래스
```

## 핵심 구현 가이드

### 예외 계층 (exception/)

```kotlin
// 최상위 비즈니스 예외
abstract class JamboxException(
    val errorCode: String,
    val httpStatus: Int,
    override val message: String
) : RuntimeException(message)

// 구체 예외 클래스 예시
class NotFoundException(message: String) : JamboxException("NOT_FOUND", 404, message)
class BadRequestException(message: String) : JamboxException("BAD_REQUEST", 400, message)
class UnauthorizedException(message: String) : JamboxException("UNAUTHORIZED", 401, message)
class ForbiddenException(message: String) : JamboxException("FORBIDDEN", 403, message)
```

### 표준 응답 DTO (response/)

```kotlin
data class ApiResponse<T>(
    val success: Boolean,
    val data: T? = null,
    val error: ErrorResponse? = null
)

data class ErrorResponse(
    val code: String,
    val message: String,
    val timestamp: LocalDateTime = LocalDateTime.now()
)

data class PageResponse<T>(
    val content: List<T>,
    val page: Int,
    val size: Int,
    val totalElements: Long,
    val totalPages: Int
)
```

## 의존성 규칙

- Spring Framework 의존성 **금지**
- 외부 라이브러리 최소화 (Kotlin stdlib만 사용 권장)
- 이 모듈에 도메인 로직을 포함하지 않는다

## 코딩 규칙

코드 작성 시 컨벤션 문서를 참조한다.

- **공통:** `../CONVENTIONS.md`
- **모듈 특화:** `./CONVENTIONS.md` — 예외 클래스, 응답 DTO, 확장 함수, Enum 컨벤션

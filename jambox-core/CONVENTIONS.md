# jambox-core 코딩 규칙

> 공통 컨벤션: `../CONVENTIONS.md`
> 여기서는 jambox-core 모듈에 특화된 규칙만 기술한다.

## 기본 원칙

- 모든 클래스는 `com.jambox.core` 하위 패키지에 위치
- data class와 sealed class를 적극 활용
- 모든 프로퍼티는 기본적으로 `val` (불변)
- null safety를 엄격히 적용 (nullable 최소화)

## 예외 클래스 컨벤션

```kotlin
// ✅ 예외 이름은 ~Exception으로 끝남
// ✅ errorCode는 UPPER_SNAKE_CASE
// ✅ companion object에 팩토리 메서드 제공 가능
class NotFoundException(message: String) : JamboxException("NOT_FOUND", 404, message) {
    companion object {
        fun user(id: Long) = NotFoundException("User not found: $id")
        fun resource(type: String, id: Long) = NotFoundException("$type not found: $id")
    }
}
```

## 응답 DTO 컨벤션

```kotlin
// ✅ 정적 팩토리 메서드 패턴
data class ApiResponse<T>(val success: Boolean, val data: T?, val error: ErrorResponse?) {
    companion object {
        fun <T> ok(data: T): ApiResponse<T> = ApiResponse(true, data, null)
        fun error(code: String, message: String): ApiResponse<Nothing> =
            ApiResponse(false, null, ErrorResponse(code, message))
    }
}
```

## 확장 함수 컨벤션

- 파일명: `{Target}Extensions.kt` (예: `StringExtensions.kt`, `CollectionExtensions.kt`)
- 한 파일에 하나의 타겟에 대한 확장 함수만 모은다
- 범용 확장 함수만 포함, 도메인 특화 확장 함수는 해당 서비스 모듈에 둔다

## Enum 컨벤션

```kotlin
// ✅ 값을 가진 Enum은 프로퍼티를 명시
enum class Role(val displayName: String) {
    ADMIN("관리자"),
    USER("일반 사용자"),
    GUEST("게스트");

    companion object {
        fun fromDisplayName(name: String): Role =
            entries.find { it.displayName == name }
                ?: throw BadRequestException("Unknown role: $name")
    }
}
```

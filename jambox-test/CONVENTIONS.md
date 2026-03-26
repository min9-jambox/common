# jambox-test 코딩 규칙

> 공통 컨벤션: `../CONVENTIONS.md`
> 참고:
> - MockK: https://mockk.io/
> - Kotest: https://kotest.io/
> - TestContainers: https://testcontainers.com/

## 테스트 메서드 네이밍

```kotlin
// ✅ GOOD: backtick으로 한글 메서드명 (BDD 스타일)
@Test
fun `사용자가 존재하지 않으면 NotFoundException을 던진다`() {
    // ...
}

// ✅ GOOD: 영문인 경우 should 패턴
@Test
fun `getUser should throw NotFoundException when user does not exist`() {
    // ...
}

// ❌ BAD: 의미를 알 수 없는 이름
@Test
fun test1() { }
```

## 테스트 구조 (Given-When-Then)

```kotlin
@Test
fun `유효한 토큰으로 사용자를 조회하면 성공한다`() {
    // given
    val userId = 1L
    val expectedUser = UserFixture.create(id = userId)
    every { userRepository.findByIdOrNull(userId) } returns expectedUser

    // when
    val result = userService.getUser(userId)

    // then
    result.id shouldBe userId
    result.name shouldBe expectedUser.name
    verify(exactly = 1) { userRepository.findByIdOrNull(userId) }
}
```

## MockK 사용 컨벤션

```kotlin
// ✅ GOOD: MockK 어노테이션 활용
@ExtendWith(MockKExtension::class)
class UserServiceTest {

    @MockK
    private lateinit var userRepository: UserRepository

    @InjectMockKs
    private lateinit var userService: UserService

    @BeforeEach
    fun setUp() = MockKAnnotations.init(this)
}

// ✅ GOOD: relaxed mock (불필요한 stub 줄이기)
val mockService = mockk<UserService>(relaxed = true)

// ✅ GOOD: verify 순서가 중요한 경우
verifyOrder {
    userRepository.save(any())
    eventPublisher.publishEvent(any())
}
```

## 픽스처 팩토리 컨벤션

```kotlin
// ✅ GOOD: object로 팩토리 정의, 기본값 제공
object OrderFixture {
    fun create(
        id: Long = 1L,
        userId: Long = 1L,
        status: OrderStatus = OrderStatus.CREATED,
        items: List<OrderItem> = listOf(OrderItemFixture.create()),
        totalAmount: BigDecimal = BigDecimal("10000")
    ): Order = Order(
        id = id, userId = userId, status = status,
        items = items, totalAmount = totalAmount
    )

    // 특정 시나리오용 팩토리
    fun cancelled(id: Long = 1L) = create(id = id, status = OrderStatus.CANCELLED)
}
```

- 기본값을 항상 제공하여 테스트에서 필요한 값만 오버라이드
- 시나리오별 편의 메서드를 추가 (예: `cancelled()`, `expired()`)

## 통합 테스트 컨벤션

- `@JamboxIntegrationTest` 커스텀 어노테이션 사용
- TestContainers 이미지 버전을 명시적으로 고정
- 테스트 격리를 위해 `@Transactional` 또는 `@Sql`로 DB 초기화

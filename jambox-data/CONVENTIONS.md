# jambox-data 코딩 규칙

> 공통 컨벤션: `../CONVENTIONS.md`
> 참고: https://docs.spring.io/spring-data/jpa/reference/

## Entity 컨벤션

```kotlin
// ✅ GOOD: protected set으로 캡슐화, 변경은 도메인 메서드를 통해서만
@Entity
@Table(name = "users")
class User(
    @Column(nullable = false, length = 50)
    var name: String,

    @Column(nullable = false, unique = true)
    val email: String,

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    var role: Role = Role.USER
) : BaseEntity() {

    fun changeRole(newRole: Role) {
        this.role = newRole
    }

    // ❌ BAD: setter를 외부에 노출하지 않는다
}
```

- setter는 `protected set`으로 캡슐화, 상태 변경은 도메인 메서드로
- ID 생성 전략은 `GenerationType.IDENTITY` 기본
- 테이블명, 컬럼명은 `snake_case`로 명시 (`@Table`, `@Column`)
- `@Enumerated(EnumType.STRING)` 사용 (ORDINAL 금지)

## Repository 컨벤션

```kotlin
// ✅ 기본 Repository
interface UserRepository : JpaRepository<User, Long> {
    fun findByEmail(email: String): User?
    fun existsByEmail(email: String): Boolean
}

// ✅ 복잡한 쿼리는 Custom Repository로 분리
interface UserRepositoryCustom {
    fun searchByCondition(condition: UserSearchCondition): Page<User>
}

class UserRepositoryCustomImpl(
    private val queryFactory: JPAQueryFactory
) : UserRepositoryCustom {
    override fun searchByCondition(condition: UserSearchCondition): Page<User> {
        // QueryDSL 기반 동적 쿼리
    }
}
```

- 메서드명은 Spring Data JPA 쿼리 메서드 네이밍을 따른다
- 복잡한 쿼리는 QueryDSL 기반 custom repository로 분리
- `@Query` 사용 시 JPQL 우선, native query는 최후의 수단

## 트랜잭션 컨벤션

- `@Transactional`은 Service 레이어에서 선언한다 (Repository 아님)
- 읽기 전용은 `@Transactional(readOnly = true)` 명시
- 트랜잭션 전파(propagation)는 기본값 `REQUIRED` 사용

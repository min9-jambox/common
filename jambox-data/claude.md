# jambox-data

## 모듈 개요

Spring Data JPA 기반의 데이터 영속화 공통 모듈.
모든 서비스에서 공유하는 BaseEntity, JPA Auditing, 공통 Repository 패턴을 제공한다.

## 패키지 구조

```
com.jambox.data/
├── entity/         → BaseEntity, Auditing 관련 클래스
├── repository/     → 공통 Repository 인터페이스 및 구현
├── config/         → JPA, QueryDSL 설정
├── converter/      → JPA AttributeConverter
└── support/        → QueryDSL 지원 유틸리티
```

## 의존성

```kotlin
dependencies {
    api(project(":jambox-core"))
    api("org.springframework.boot:spring-boot-starter-data-jpa")
    // QueryDSL (선택)
}
```

## 핵심 구현 가이드

### BaseEntity

```kotlin
@MappedSuperclass
@EntityListeners(AuditingEntityListener::class)
abstract class BaseEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0

    @CreatedDate
    @Column(updatable = false)
    var createdAt: LocalDateTime = LocalDateTime.now()
        protected set

    @LastModifiedDate
    var updatedAt: LocalDateTime = LocalDateTime.now()
        protected set

    @CreatedBy
    @Column(updatable = false)
    var createdBy: String? = null
        protected set

    @LastModifiedBy
    var updatedBy: String? = null
        protected set
}
```

### Soft Delete 지원

```kotlin
@MappedSuperclass
abstract class SoftDeletableEntity : BaseEntity() {
    var deletedAt: LocalDateTime? = null
        protected set

    val isDeleted: Boolean get() = deletedAt != null

    fun softDelete() {
        deletedAt = LocalDateTime.now()
    }
}
```

## 코딩 규칙

코드 작성 시 컨벤션 문서를 참조한다.

- **공통:** `../CONVENTIONS.md`
- **모듈 특화:** `./CONVENTIONS.md` — Entity, Repository, 트랜잭션 컨벤션

## 주의사항

- 특정 도메인 Entity를 이 모듈에 포함하지 않는다
- DB 벤더 종속적인 코드를 피한다 (JPQL/QueryDSL 사용)
- N+1 문제를 방지하기 위해 fetch join을 적절히 활용한다
- `@Where(clause = "deleted_at IS NULL")` 등 글로벌 필터 활용
- Lazy loading 컨텍스트 밖에서의 프록시 접근에 주의한다

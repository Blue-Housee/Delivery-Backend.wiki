# 관심 사항
1) 공통 필드 분리하기 (BaseEntity)
2) 생성자 선언 방식의 Best Practice는?

# 1) 공통 필드 분리 (BaseEntity)

## 문제점
프로젝트의 모든 테이블에 생성일, 생성 아이디, 수정일, 수정 아이디, 삭제일, 삭제 아이디가 포함됨.

이러한 공통 필드를 각 Entity에 중복해서 작성하면 유지보수성이 떨어지고, 코드가 장황해지는 문제가 발생함.

## 해결 방법
공통 필드를 별도의 BaseEntity 클래스로 분리하여 모든 엔티티에서 상속받아 사용할 수 있도록 개선.

## BaseEntity 코드

```
@Getter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {
    // 생성, 수정 관련 필드는 JPA Auditing으로 자동 주입
    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedDate
    private LocalDateTime updatedAt;

    @LastModifiedBy
    @Column
    private String updatedBy;

    // 삭제 관련 필드는 각 엔티티 삭제시 직접 주입 해야함!
    @Column
    private LocalDateTime deletedAt;

    @Column
    private String deletedBy;

    public void delete(String deletedBy) {
        this.deletedAt = LocalDateTime.now();
        this.deletedBy = deletedBy;
    }
}
```

- @CreatedDate, @LastModifiedDate 등을 활용하여 생성/수정 관련 정보는 JPA Auditing을 통해 자동으로 주입되도록 설정.

- 하지만, 삭제 정보(deletedAt, deletedBy)는 JPA Auditing에서 지원되지 않음 → delete() 메서드를 호출하여 직접 값 주입하도록 구현.

- 이를 통해 모든 엔티티에서 공통 필드를 일관되게 관리할 수 있도록 개선.

## 적용 예시
```
@Entity
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Table(name = "p_delivery_address")
public class DeliveryAddress extends BaseEntity {
    @Id
    @UuidGenerator
    private UUID id;

    private String address;
    private String request;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;
}
```
## 정리

✅ 공통 필드를 BaseEntity로 분리하여 중복 코드 없이 활용 가능하도록 개선.

✅ 삭제 정보는 직접 delete() 메서드를 호출하여 관리하도록 설계.

✅ BaseEntity를 extends하여 각 엔티티에서 재사용 가능하도록 구현.


# 2) 생성자 선언 방식 통일

## 문제점

JPA 엔티티의 생성자는 다음과 같은 방식으로 선언 가능:

1. @AllArgsConstructor

2. @Builder

3. 정적 팩토리 메서드 활용 (Best Practice)

각 방식마다 장단점이 있으며, 무분별하게 사용하면 유지보수성이 저하될 가능성이 있음.

## 장/단점 비교
### 1. 쓰지 말아야 하는 방식
> @AllArgsConstructor

❌ 쓰지 말아야 하는 이유

- @AllArgsConstructor은 모든 필드를 포함한 생성자를 자동으로 만들어줌
- 이 방식은 JPA의 프록시 매커니즘과 충돌할 가능성이 있음
- 예를 들어, @GeneratedValue로 자동 생성되는 id를 강제로 넣어야 하는 문제 발생.

✅ 언제 사용해도 괜찮나?

- JPA와 관계없는 클래스라면 사용할 수 있음

### 2. 가장 좋은 방식
> private 생성자 메소드 선언 & 정적 팩토리 메소드 활용 

```
@Entity
@NoArgsConstructor(access = AccessLevel.PROTECTED) #JPA를 위한 기본 생성자
public class User {
    @Id @GeneratedValue
    private Long id;
    
    private String name;
    private int age;

    private User(String name, int age) { // private 생성자
        this.name = name;
        this.age = age;
    }

    public static User create(String name, int age) { //정적 팩토리 메소드
        return new User(name, age);
    }
}
```

✅가장 좋은 방식인 이유

- 정적 팩토리 메소드를 통해 생성하면, 객체를 만들 때의 의도를 명확히 표현할 수 있음.
- @AllArgsConstructor과 달리 필요한 필드만 설정할 수 있음.
- 도메인 로직을 엔티티 내부에서 캡슐화할 수 있어서, 무분별한 객체 생성을 방지하고 일관성을 유지할 수 있음.


### 3. 상황에 따라 다른 경우
> @Builder

```
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class User {
    @Id @GeneratedValue
    private Long id;
    
    private String name;
    private int age;
}
```

✅사용할 수 있는 경우

- DTO에서 사용하면 편리함
- 테스트 코드에서 객체를 만들 때 가독성이 좋음.
- 필드가 많거나, 선택적 필드를 가질 때 유용 (생성자는 인자 순서가 헷갈릴 수 있음)

사용 방법은 다음과 같다.
```
User user = User.builder()
    .name("Alice")
    .age(25)
    .build();
```

❌ 엔티티에서 사용하기 조심해야 하는 이유

- @Builder는 모든 필드에 대한 setter와 유사한 효과를 가지므로 불변성이 깨질 위험이 있음.
- 엔티티 필드를 임의로 변경할 가능성이 생겨, 예기치 않은 동작을 유발할 수 있음.
➡ Entity 보다는 DTO나 서비스 계층에서 사용하는 것이 더 적절함.

## 최종 정리

📌 공통 필드를 BaseEntity로 분리하여 엔티티에서 중복 코드 없이 관리.

📌 엔티티 생성 방식은 정적 팩토리 메서드를 기본 원칙으로 하되, 필요에 따라 @Builder를 활용.

📌 JPA 엔티티에서 @AllArgsConstructor 사용을 지양하고, @Builder도 신중하게 사용할 것.

# 강의를 수강하며 배운 모든 내용을 정리합니다 😎

***

# JPA 시작하기
## SQL 중심 개발의 문제
## JPA란?


***

# 영속성(Persistence)
* ## 영속성 컨텍스트(Persistence context)
아래는 `영속성 컨텍스트2` 의 강의 내용 중 일부 코드이다.


        //비영속(new/transient)
        Member member = new Member();
        member.setId(101L);
        member.setName("HelloJPA!!!");

        //영속(managed)
        System.out.println("=== BEFORE ===");
        em.persist(member);
        System.out.println("=== AFTER ===");

        Member findMember = em.find(Member.class, 101L);

        System.out.println("findMember = " + findMember.getId());
        System.out.println("findMember = " + findMember.getName());

<br>

아래 코드의 결과는 다음과 같다.

        === BEFORE ===
        === AFTER ===
        findMember = 101
        findMember = HelloJPA!!!
        Hibernate: 
            /* insert hellojpa.Member
                */ insert 
                into
                    Member
                    (name, id) 
                values
                    (?, ?)

<br>

**😎 정리**
* `em.persist(member)`는 1차 캐시에 값을 저장할 뿐, db에 저장하지 않기 때문에 insert 쿼리문을 발생시키지 않는다.
* `em.find(Member.class, 101L)`는 1차 캐시를 조회하며, select 쿼리문을 발생시킨다.

<br>

**🤔 의문점: 그렇다면 insert쿼리는 언제 어떤 코드에 의해 발생하는가?**
* 코드 상단 `EntityTransaction`를 통해 트랜잭션을 시작했고, 코드 하단에 `tx.commit()`을 통해 1차 캐시에 있던 내용을 DB에 집어넣었기 때문이다.

***

* ## 플러시(flush)

**🙄플러시란?**

* 영속성 컨텍스트의 변경내용을 데이터베이스에 반영해준다. <br>

**🙄플러시 과정**

* 변경을 감지하면 수정된 엔티티를 쓰기 지연 SQL 저장소에 등록한다.
* 쓰기 지연 SQL 저장소의 쿼리를 데이터베이스에 전송한다.
<br>


**😶영속성 컨텍스트 플러시하는 방법**

1. `em.flush();` : 직접 호출
2. `tx.commit();` : 트랜잭션 커밋(자동 호출)
3. `em.createQuery();` : JPQL쿼리 실행(자동 호출)

물론, `플러시 모드 옵션`을 선택해 자동호출을 하지 않을 수도 있다.<br>
`em.setFlushMode(FlushModeType.COMMIT)` 을 사용하면, 커밋할 때만 플러시할 수도 있다. 하지만 가급적 기본값을 사용할 것을 권장한다.

<br>

    //(...중략)
    Member member = em.find(Member.class, 101L);
    member.setName("member101");

    System.out.println("====== BEFORE FLUSH =======");
    em.flush();
    System.out.println("====== AFTER FLUSH =======");

    System.out.println("====== BEFORE COMMIT =======");
    tx.commit();
    System.out.println("====== AFTER COMMIT =======");
    //(중략...)
<br>

    // 코드 결과
    Hibernate: 
        select
            member0_.id as id1_0_0_,
            member0_.name as name2_0_0_ 
        from
            Member member0_ 
        where
            member0_.id=?
    ====== BEFORE FLUSH =======
    Hibernate: 
        /* update
            hellojpa.Member */ update
                Member 
            set
                name=? 
            where
                id=?
    ====== AFTER FLUSH =======
    ====== BEFORE COMMIT =======
    ====== AFTER COMMIT =======

**😎 정리**

* 플러시는 영속성 컨텍스트를 비우지 않는다.
* 플러시는 영속성 컨텍스트의 변경내용을 데이터베이스에 동기화해준다.
* 트랜잭션 작업 단위가 중요하므로, 커밋 직전에만 동기화하면 된다.
<br>

***

* ## 엔티티 매핑(1): 객체와 테이블 매핑

### `@Entity`
* JPA를 사용해서 테이블과 매핑할 클래스는 `@Entity` 어노테이션이 필수이다.
* 기본 생성자는 필수이다.
* `final`, `enum`, `interface`, `inner`클래스를 사용할 수 없다.
* 저장할 필드에 `final`을 사용하지 않는다.

**`@Entity`의 속성**
* `name` : JPA에서 사용할 엔티티 이름을 지정하며, 클래스 이름을 그대로 사용하는 것이 default이다.

### `@Table`
* 엔티티와 매핑할 테이블을 지정하는 어노테이션이다.

**`@Table`의 속성**
* `name` : 매핑할 테이블 이름 지정
* `catalog` : 데이터베이스 카탈로그 매핑
* `schema` : 데이터베이스 schema 매핑
* `uniqueConstraints` : DDL 생성 시 유니크 제약 조건 생성


* ### DB 스키마 자동 생성
**`hibernate.hbm2ddl.auto` 의 속성 종류**
* `create` : 기존테이블 삭제 후 다시 생성한다(DROP + CREATE)
* `create-drop` : create와 같지만 종료시점에 테이블 DROP한다.
* `update` : 변경분만 반영한다(운영DB에 사용하지 말자!)
* `validate` : 엔티티와 테이블이 정상 매핑되었는지만 확인한다.
* `none` : 자동 생성을 사용하지 않는다.

개발 초기에는 `create`/`update`옵션,<br>
테스트 서버는 `update`/ `validate`옵션,<br>
스테이징과 운영서버는 `validate `/ `none` 옵션을 사용하는 것이 권장된다!<br><br>


😥 ddl-auto: update를 진행중인 <튜터링크> 프로젝트에서 좋아하며 썼는데, 개발 환경에서만 써야한다는 걸 배웠다! 운영단계까지 가져갔으면 큰일날 뻔 했다.<br>
대략적인 이유를 적자면, 테이블이 의도와 다르게 수정되어 lock이 걸려 서비스가 중단되거나 최악의 경우 테이블이 삭제되어 날아갈 수 있기 때문이다.<br>

***

* ## 엔티티 매핑(2): 필드와 컬럼 매핑

### `@Column`
* 컬럼 매핑
* DDL 생성 기능으로, 제약조건을 추가하거나 매핑할 수 있다.
* DDL 자동 생성할 때만 사용되고, JPA 실행 로직에는 영향을 주지 않는다.
* EX) `@Column(name="column_name", nullable=false, length=10)`

**`@Column`의 속성**
* `name`: 필드와 매핑할 테이블의 컬럼 이름
* `insertable`, `updatable`: 등록, 변경 가능 여부
* `nullable`(DDL) : not null 제약 조건 처리
* `unique`(DDL) : unique 제약조건(@Table(uniqueConstraints())를 더 권장한다.)
* `length`(DDL) : 문자 길이 제약조건, String에만 사용된다.
* `precision`, `scale`(DDL) :아주 큰 숫자나 정밀한 소수를 다루어야 할 때 사용된다.

### `@Temporal`
* 날짜 타입 매핑
* `java.util.Date`, `java.util.Calendar`를 매핑할 때 사용한다.
* `LocalDate`, `LocalDateTime`을 사용할 때는 생략 가능하다.

**`@Temporal`의 속성**
* `TemporalType.DATE`: 날짜 정보, 데이터베이스 date 타입과 매핑(ex. 2023-11-23)
* `TemporalType.Time`: 시간 정보, 데이터베이스 time 타입과 매핑(ex. 16:11:04)
* `TemporalType.TimeStamp`: 날짜와 시간 정보, 데이터베이스 timestamp타입과 매핑(ex. 2023-11-23 16:14:01)


### `@Enumerated`
* enum 타입 매핑

**`@Enumerated`의 속성**
* `value`: `EnumType.ORDINAL`(enum 순서 저장)과 `EnumType.STRING`(enum 이름 저장)이 있다.
* 반드시 **`EnumType.STRING`**을 사용해야 유지보수성을 증가시킬 수 있다.

### `@Lob`
* `BLOB`, `CLOB `매핑
* 주로 긴 내용을 담아야 할 때 사용한다.
* 매핑하는 필드 타입이 문자면 `CLOB `매핑, 나머지는 `BLOB `매핑한다.
* CLOB: String, char[], java.sql.CLOB 
* BLOB: byte[], java.sql. BLOB
* LOB에는 지정할 수 있는 속성이 없다.

### `@Transient`
* 특정 필드를 컬럼에 매핑하지 않는다.(매핑 무시)
***

* ## 엔티티 매핑(3): 기본키 매핑

### @SequenceGenerator 
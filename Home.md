# 강의를 수강하며 배운 모든 내용을 정리합니다 😎

***

## JPA 시작하기
### SQL 중심 개발의 문제
### JPA란?


***

## 영속성(Persistence)
* ### 영속성 컨텍스트(Persistence context)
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
* `em.find(Member.class, 101L)`는 1차 캐시를 조회할 뿐, db를 조회하지 않기 때문에 select 쿼리문을 발생시키지 않는다.

<br>

**🤔 의문점: 그렇다면 insert쿼리는 언제 어떤 코드에 의해 발생하는가?**
* 코드 상단 `EntityTransaction`를 통해 트랜잭션을 시작했고, 코드 하단에 `tx.commit()`을 통해 1차 캐시에 있던 내용을 DB에 집어넣었기 때문이다.

***

* ### 플러시(flush)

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

물론, 플러시 모드 옵션을 선택해 자동호출을 하지 않을 수도 있다.<br>
`em.setFlushMode(FlushModeType.COMMIT)` 을 사용하면, 커밋할 때만 플러시할 수도 있다. 하지만 가급적 기본값을 사용할 것을 권장한다.

<br>


**😎 정리**

* 플러시는 영속성 컨텍스트를 비우지 않는다.
* 플러시는 영속성 컨텍스트의 변경내용을 데이터베이스에 동기화해준다.
* 트랜잭션 작업 단위가 중요하므로, 커밋 직전에만 동기화하면 된다.
<br>

***


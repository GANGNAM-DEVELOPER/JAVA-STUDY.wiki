# week 2

## JAVA

### 자바에서 쓰레드를 구현하는 방법과 동기화되는 과정을 설명하시오.

1. Thread 클래스를 상속받는다
대신 다른 클래스를 상속받을 수 없다.
2. Runnable 인터페이스를 구현한다
대신 Thread 클래스의 메서드를 사용할 수 없어 Thread의 static 메서드인 currentThread()를 통해 참조한다.

&nbsp;
### hashCode() 값이 모두 같다면 어떤 일이 벌어지나요?   
hashcode()와 equls()는 언제 사용하고 왜 사용하는지?

- 

&nbsp;
### 패러럴GC, G1GC의 차이점 설명해주세요

- 
- 
- 

## SPRING

### Spring의 AOP의 특징과 어드바이스 종류와 사용된 proxy 패턴에 대해 설명해보세요.

- 

&nbsp;
### 스프링에서 @Transactional은 어떻게 동작하며 어떤 옵션이 있는가?

&nbsp;
### 스프링에서 인증과 인가를 처리하는 방식에 대해 설명해보세요.

- 

## DATABASE/SQL

### **SQL의 HINT를 설명해주세요.**

- SQL HINT : SQL 실행계획을 사용자가 원하는 쪽으로 유도하는 도구
- OPTIMAZER에게 SQL문 실행을 위한 데이터 스캐닝 경로, 조인 방법 등을 SQL문으로 알려주는 것.
- 특징
    - 실행계획을 제어한다 : 원하는 방법으로 실행계획이 생성되지 않은 경우, 새로운 인덱스를 생성하는 방법도 있지만 hint로 옵티마이저에게 원하는 실행계획을 생성하도록 유도할 수 있다.
    - 에러가 발생하지 않는다 : 잘못 입력해도 에러가 발생하지 않으며 다만 힌트가 적용되지 않을 뿐이다.
    - 선택 또는 취사될 수 있다 : 옳은 문법으로 작성해도 옵티마이저에 의해 버려질 수도, 선택될 수도 있다.
    - 다양한 종류가 존재한다 : 다양한 종류의 힌트가 있으며, 버전업 될때마다 추가된다.
- 종류(sql)
    - 조인순서 : STRAIGHT_JOIN (from절에 나타난 순서대로 조인, mysql)
    - 조인형식 : {LOOP | MERGE | HASH } JOIN
    - 집계형식 : {HASH | ORDER } GROUP
    - UNION : {CONACT | HASH | MERGE } UNION
    - 조인순서유지 : FORCE ORDER
    - 지정한 처음 행들을 빨리 검색 : FAST number_rows
    - 병렬 처리 제한 : MAXDOP number
- 쿼리 최적화 프로그램은 일반적으로 쿼리에 대해 최상의 실행 계획을 선택하므로 <query_hint>를 비롯한 힌트는 숙련된 개발자나 데이터베이스 관리자가 최후의 수단으로만 사용하자.
- 적어도 SQL SERVER 에서는 힌트가 표준 쿼리 기법이 아니다.

&nbsp;
### **memcached와 redis의 공통점과 차이점은?**

|             | **Redis**                           | **Memcached**                           |
| ----------- | ----------------------------------- | --------------------------------------- |
| **저장소**     | In Memory Storage                   |                                         |
| **저장 방식**   | Key-Value                           |                                         |
| **데이터 타입**  | String, Set, Sorted Set, Hash, List | String                                  |
| **데이터 저장**  | Memory, Disk                        | Only Memory                             |
| **메모리 재사용** | 메모리 재사용 하지 않음(명시적으로만 데이터 삭제 가능)     | 메모리 부족시 LRU 알고리즘을 이용하여 데이터 삭제 후 메모리 재사용 |
| **스레드**     | Single Thread                       | Multi Thread                            |
| **캐싱 용량**   | Key, Value 모두 512MB                 | Key name 250 byte, Value 1MB            |


- Redis의 장점
    - 다양한 자료구조를 지원
    - 데이터 복구가 가능
        - 데이터를 Disk에도 저장하기 때문에 서버나 프로세스가 돌발 종료되는 상황에서 유실된 데이터를 복구할 수 있음
    - 다양한 Data Eviction 정책을 지원
        - LRU알고리즘을 통한 Eviction()을 지원하는 Memcached와는 달리,  
          Redis는 6가지 Ecivtion 정책을 통해 더욱 세밀한 Eviction 제어가 가능
    - Memcached에 비해 관련 문서가 더 많다.
- Memcached의 장점
    - 멀티스레드 아키텍처를 지원
    - Redis에 비해 적은 메모리를 요구
        - html과 같은 정적 데이터 캐싱에 유리.  
        Redis는 Copy&Write 방식을 사용하기 때문에 실제 사용하는 메모리보다 더 많은 메모리를 요구

&nbsp;
### 트랜잭션 격리 수준 (Isolation Level) 에 대해서 설명하세요.

- 트랜잭션 격리 수준이란 하나의 트랜잭션의 isolated가 성공하는 범위를 측정할 때 쓰이는 방법
- READ UNCOMMITTED
    - 트랜잭션이 격리되어있지 않음
    - Dirty-Reads가 발생함  
    (Dirty-reads : 아직 커밋되지 않은 데이터를 Read)
- READ COMMITTED
    - 다른 트랜잭션이 write-locked된 것이 풀릴 때까지 기다림.
    - Nonrepeatable Reads가 발생  
    (Nonrepeatable Reads : 한 트랜잭션이 같은 내용으로 두 번 select했을 때 다른 값이 나오는 문제)
- REPEATABLE READ
    - 다른 트랜잭션이 write-locked된 것이 풀릴 때까지 기다림. 트랜잭션이 시작되기 전에 커밋된 내용만 조회 가능
    - Phantoms 가 발생  
    (Phantoms : 원래는 select시 나오지 않았으나 다시 select시 나오는 row)
- SERIALIZABLE
    - 읽기 작업에도 잠금을 검.
    - 한 트랜잭션이 DB를 사용하는 것과 같은 효과.  
    &nbsp;  

	| Transaction isolation level | Dirty reads | Nonrepeatable reads | Phantoms |
	| --------------------------- | ----------- | ------------------- | -------- |
	| Read uncommitted            | X           | X                   | X        |
	| Read committed              | --          | X                   | X        |
	| Repeatable read             | --          | --                  | X        |
	| Serializable                | --          | --                  | --       |


### 참고
redis vs memcached :  (https://deveric.tistory.com/65)  
Isolation Level : (https://docs.microsoft.com/ko-kr/sql/odbc/reference/develop-app/transaction-isolation-levels?view=sql-server-ver15)
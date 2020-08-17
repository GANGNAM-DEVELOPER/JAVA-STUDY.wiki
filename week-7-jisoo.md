# java의 non-static 멤버와 static 멤버의 차이

## Static Keyword, Method Area

- `static`은 사전적으로 '정적인, 고정된, 움직이지 않는'의 의미를 갖는다. `jvm 메모리에 고정됨`을 뜻함과 동시에 static을 사용한다는 의미는 `모든 객체가 '공유'`한다는 의미를 뜻한다.

- 인스턴스 변수의 값이 인스턴스 마다 다른 값을 가질 수 있다는 점은 하나의 클래스를 여러개의 인스턴스로 만들어서 사용할 수 있다는 점에서 좋은 기능이라고 할 수 있다.

- 그러나, 때에 따라서 **모든 인스턴스가 같은 값을 공유하게 하고 싶을 때**가 있다. 이런 경우 해당 변수를 클래스의 멤버로 만들면 된다. 인스턴스 변수와 마찬가지로 class 내부에 위치 하지만, `static` 키워드를 멤버 앞에 붙이면 **클래스의 멤버**가 된다. 즉, 해당 클래스 소속의 변수가 된다. 물론, 메소드도 마찬가지이다.

- static이 실행되는 시점은 클래스가 메모리 상에 올라갈 때이다. 즉, 우리가 프로그램을 실행하면 **필요한 클래스가 jvm 메모리상에 로딩되는 과정**을 거친다. (JVM class-loader의 역할) 그리고 한번 로딩된 클래스는 특별한 일이 발생하지 않는 이상 메모리 상에서 객체를 생성할 수 있도록 메모리에 상주한다. `static`은 **이 시점에 메모리에 올라가면서 필요한 동작을 처리**한다.
- 결론적으로 static은 객체의 생성과는 관계없이 **클래스가 로딩되는 시점에 단 한번만 필요한 동작을 처리하기 위해 사용**한다. 이 때, `jvm의 Method 영역(클래스 영역)`에 클래스의 정보들이 올라가게 된다.

- 이해를 돕기위한 JVM의 메모리 구조의 메소드 영역(클래스 영역)에 대한 간략한 설명이다.
![](https://t1.daumcdn.net/cfile/tistory/0217134851A4559210)

## non-static 멤버 VS static 멤버 비교

### non-static 멤버

- **공간적 특성**: 멤버는 객체마다 별도로 존재한다.
    - `인스턴스 멤버` 라고 부른다.
- **시간적 특성**: 객체 생성 시에 멤버가 생성된다.
    - 객체가 생길 때 멤버도 생성된다.
    - 객체 생성 후 멤버 사용이 가능하다.
    - 객체가 사라지면 멤버도 사라진다.
- **공유의 특성**: 공유되지 않는다.
    - 멤버는 객체 내에 각각의 공간을 유지한다.

### static 멤버

- **공간적 특성**: 멤버는 `클래스당 하나`가 생성된다.
    - 멤버는 객체 내부가 아닌 `별도의 공간`에 생성된다.
    - `클래스 멤버` 라고 부른다.
- **시간적 특성**: 클래스 로딩 시에 멤버가 생성된다.
    - 객체가 생기기 전에 이미 생성된다.
    - 객체가 생기기 전에도 사용이 가능하다. (즉, 객체를 생성하지 않고도 사용할 수 있다.)
    - 객체가 사라져도 멤버는 사라지지 않는다.
    - 멤버는 프로그램이 종료될 때 사라진다.

<br>출처 : [https://gmlwjd9405.github.io/2018/08/04/java-static.html](https://gmlwjd9405.github.io/2018/08/04/java-static.html)


# 박싱과 언박싱에 대해 설명

## 박싱과 언박싱의 개념

자바에는 `int, double, float`와 같은 **기본형(primitive type)**의 자료형과 **포장 클래스(wrapper)**가 있다.

박싱과 언박싱에 대해서 아려면 일단 **Wrapper**에 대해서 알아야 한다.

기본형 객체를 Wrapper 로 바꿔주는 것을 `박싱`이라고 하고 반대로 Wrapper 클래스 타입의 값을 Primitive로 바꾸는 것을 `언박싱`이라고 한다.

## **사용 이유**

기본 자료형의 값을 굳이 래퍼(wrapper) 클래스로 포장하는 이유는 **제네릭, 자료구조, 매개변수 등 기본 자료형이 아닌 레퍼런스 타입을 필요로 하는 경우**가 많고 **메서드를 갖고 있어 다양하게 활용이 가능**하기 때문이다. 그리고 **인스턴스를 생성(heap 메모리에 저장) 하여 상속 및 재사용이 가능**하다. 또한 **문자열(String)과 기본 자료형 간 형 변환하여 사용이 가능**하다.

![](http://postfiles12.naver.net/MjAxNzA0MDRfMTIy/MDAxNDkxMzA1MzQ1NTQ3.pKAL0ecx5r8d7IVXTU0l1HipVWazjjPUqPS8ZtAP9l4g.suNp1PNSNt_HXz-6gHMeqmJY_ajV7pNm7xP-hZbkXCgg.PNG.heartflow89/image.png?type=w773)
## 박싱과 언박싱의 값 비교

래퍼(wrapper) 클래스에 대입된 값은 **==, != 과 같은 연산자를 이용하여 값의 비교가 불가능**하다. 그 이유는 **인스턴스를 생성하면서 heap 메모리에 값이 저장되고 객체 변수는 참조 값을 갖기 때문**이다.따라서 **equals() 메소드를 이용하거나 데이터를 언박싱하여 값을 비교**해야 한다.

# JPA vs Mybatis

## JDBC, JPA/Hibernate, Mybatis의 차이를 이해하다.

### Goal

- 영속성(Persistence)의 개념을 이해한다.
- SQL Mapper와 ORM의 차이에 대해 이해한다.
- JDBC(Data Transfer Object)란 무엇인지 이해한다.
- JPA/Hibernate란 무엇인지 이해한다.
- Mybatis란 무엇인지 이해한다.

## 영속성(Persistence)

- 데이터를 생성한 프로그램이 종료되더라도 사라지지 않는 데이터의 특성을 말한다.
- 영속성을 갖지 않는 데이터는 단지 메모리에서만 존재하기 때문에 프로그램을 종료하면 모두 잃어버리게 된다. 때문에 파일 시스템, 관계형 테이터베이스 혹은 객체 데이터베이스 등을 활용하여 데이터를 영구하게 저장하여 영속성 부여한다.
- **Persistence Layer**
    - 프로그램의 아키텍처에서, 데이터에 영속성을 부여해주는 계층을 말한다.
    - JDBC를 이용하여 직접 구현할 수 있지만 Persistence framework를 이용한 개발이 많이 이루어진다.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2dc8ee68-d246-43a5-ba99-6643ba8c71c0/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2dc8ee68-d246-43a5-ba99-6643ba8c71c0/Untitled.png)

- **계층 참고**
    - 프레젠테이션 계층 (Presentation layer) - UI 계층 (UI layer) 이라고도 함
    - 애플리케이션 계층 (Application layer) - 서비스 계층 (Service layer) 이라고도 함
    - 비즈니스 논리 계층 (Business logic layer) - 도메인 계층 (Domain layer) 이라고도 함
    - 데이터 접근 계층 (Data access layer) - 영속 계층 (Persistence layer) 이라고도 함
- **Persistence Framework**
    - JDBC 프로그래밍의 복잡함이나 번거로움 없이 간단한 작업만으로 데이터베이스와 연동되는 시스템을 빠르게 개발할 수 있으며 안정적인 구동을 보장한다.
    - Persistence Framework는 SQL Mapper와 ORM으로 나눌 수 있다.
    - Ex) JPA, Hibernate, Mybatis 등

## SQL Mapper와 ORM

### Persistence Framework는 SQL Mapper와 ORM으로 나눌 수 있다.

- ORM은 데이터베이스 객체를 자바 객체로 매핑함으로써 객체 간의 관계를 바탕으로 SQL을 자동으로 생성해주지만 SQL Mapper는 `SQL을 명시`해줘야 한다.
- ORM은 관계형 데이터베이스의 ‘관계’를 `Object에 반영`하자는 것이 목적이라면, SQL Mapper는 
단순히 **필드를 매핑**시키는 것이 목적이라는 점에서 지향점의 차이가 있다.

### SQL Mapper

- SQL <—매핑—> Object 필드
- SQL Mapper는 SQL 문장으로 직접 데이터베이스 데이터를 다룬다.
    - 즉, SQL Mapper는 SQL을 명시해줘야 한다.
    - Ex) Mybatis, JdbcTempletes 등

### ORM(Object-Relational Mapping), 객체-관계 매핑

- 데이터베이스 데이터 <—매핑—> Object 필드
- 객체를 통해 간접적으로 데이터베이스 데이터를 다룬다.
- 객체와 관계형 데이터베이스의 데이터를 자동으로 매핑(연결)해주는 것을 말한다.
- ORM을 이용하면 SQL Query가 아닌 직관적인 코드(메서드)로 데이터를 조작할 수 있다.
- 객체 간의 관계를 바탕으로 SQL을 자동으로 생성한다.
- `Persistant API`라고도 할 수 있다.
Ex) JPA, Hibernate 등

## 1. JDBC(Java Database Connectivity)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/94682d12-195a-45e7-9b2d-4b9099303958/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/94682d12-195a-45e7-9b2d-4b9099303958/Untitled.png)

- JDBC는 DB에 접근할 수 있도록 Java에서 제공하는 API이다.
- 모든 Java의 Data Access 기술의 근간
- 즉, 모든 Persistence Framework는 내부적으로 `JDBC API`를 이용한다.
- JDBC는 데이터베이스에서 자료를 쿼리하거나 업데이트하는 방법을 제공한다.

## 2. JPA(Java Persistent API)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/de718c62-7142-4993-8f3b-08e0138a99bb/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/de718c62-7142-4993-8f3b-08e0138a99bb/Untitled.png)

- 자바 ORM 기술에 대한 API 표준 명세로, Java에서 제공하는 API이다.
- 자바 플랫폼 SE와 자바 플랫폼 EE를 사용하는 응용프로그램에서 관계형 데이터베이스의 관리를 표현하는 자바 API이다.
- 즉, JPA는 ORM을 사용하기 위한 표준 인터페이스를 모아둔 것이다.
- 기존에 EJB에서 제공되던 엔터티 빈(Entity Bean)을 대체하는 기술이다.
- JPA 구성 요소 (세 가지)
    1. `javax.persistance` 패키지로 정의된 API 그 자체
    2. JPQL(Java Persistence Query Language)
    3. 객체/관계 메타데이터
    사용자가 원하는 JPA 구현체를 선택해서 사용할 수 있다.
    JPA의 대표적인 구현체로는 Hibernate, EclipseLink, DataNucleus, OpenJPA, TopLink Essentials 등이 있다.
    이 구현체들을 `ORM Framework`라고 부른다.

## 3. Hibernate

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f32bccde-9b38-435a-8d12-5c8243bff67d/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f32bccde-9b38-435a-8d12-5c8243bff67d/Untitled.png)

- Hibernate는 `JPA의 구현체` 중 하나이다.
- Hibernate가 SQL을 직접 사용하지 않는다고 해서 JDBC API를 사용하지 않는다는 것은 아니다.
Hibernate가 지원하는 메서드 내부에서는 `JDBC API`가 동작하고 있으며, 단지 개발자가 직접 SQL을 직접 작성하지 않을 뿐이다.
- HQL(Hibernate Query Language)이라 불리는 매우 강력한 쿼리 언어를 포함하고 있다.
    - HQL은 SQL과 매우 비슷하며 추가적인 컨벤션을 정의할 수도 있다.
    - HQL은 완전히 객체 지향적이며 이로써 상속, 다형성, 관계등의 객체지향의 강점을 누릴 수 있다.
    - HQL쿼리는 자바 클래스와 프로퍼티의 이름을 제외하고는 대소문자를 구분한다.
    - HQL은 쿼리 결과로 객체를 반환하며 프로그래머에 의해 생성되고 직접적으로 접근할 수 있다.
    - HQL은 SQL에서는 지원하지 않는 페이지네이션이나 동적 프로파일링과 같은 향상된 기능을 제공한다.
    - HQL은 여러 테이블을 작업할 때 명시적인 join을 요구하지 않는다.
- **장점**
    - 객체지향적으로 데이터를 관리할 수 있기 때문에 비즈니스 로직에 집중 할 수 있으며, 객체지향 개발이 가능하다.
    - 테이블 생성, 변경, 관리가 쉽다. (JPA를 잘 이해하고 있는 경우)
    - 로직을 쿼리에 집중하기 보다는 **객체 자체에 집중** 할 수 있다.
    - 빠른 개발이 가능하다.
- **단점**
    - 어렵다. (많은 내용이 감싸져 있기 때문에 알아야 할 것이 많다.)
    - 잘 이해하고 사용하지 않으면 데이터 손실이 있을 수 있다. (persistence context)
    - 성능상 문제가 있을 수 있다. (이 문제 또한 잘 이해해야 해결이 가능하다.)

## 4. MyBatis

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/061f57b1-0f27-47ef-8278-a739cc8469c6/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/061f57b1-0f27-47ef-8278-a739cc8469c6/Untitled.png)

- 개발자가 지정한 SQL, 저장 프로시저 그리고 몇 가지 고급 매핑을 지원하는 `SQL Mapper`이다.
JDBC로 처리하는 상당 부분의 코드와 파라미터 설정 및 결과 매핑을 대신해준다.
- 기존에 JDBC를 사용할 때는 DB와 관련된 여러 복잡한 설정(Connection)들을 다루어야 했지만 SQL Mapper는 자바 객체를 실제 SQL문에 연결함으로써, 빠른 개발과 편리한 테스트 환경을 제공한다.
- 데이터베이스 record에 원시 타입과 Map 인터페이스 그리고 자바 POJO를 설정해서 매핑하기 위해 xml과 Annotation을 사용할 수 있다.
- MyBatis는 원래 Apache Foundation의 iBatis였으나, 생산성, 개발 프로세스, 커뮤니티 등의 이유로 Google Code로 이전되면서 이름이 바뀌었다.
    - iBatis와 바뀐 차이점은 아래와 같다.
    JDK 1.5, Annotation
    Dynatic SQL, XML Element
- **장점
SQL에 대한 모든 컨트롤**을 하고자 할때 매우 적합하다.
**SQL 쿼리들이 매우 잘 최적화되어 있을 때**에 유용하다.
- **단점**
- 애플리케이션과 데이터베이스 간의 설계에 대한 모든 조작을 하고자 할 때는 적합하지 않다.
- 애플리케이션과 데이터베이스 간에 서로 잘 구조화되도록 많은 설정이 바뀌어야 하기 때문이다.
- 출처 : https://gmlwjd9405.github.io/2018/12/25/difference-jdbc-jpa-mybatis.html

# SPRING MVC vs Webflux 비교

# Join의 종류에 대해 아는대로 다 설명
# 정규화, 역정규화는 무엇인지?
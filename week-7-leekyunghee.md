## JAVA

### java의 non-static 멤버와 static 멤버의 차이
* 우선 혼동을 피하기 위해 "스태틱 멤버"보다는 "스태틱"으로 부르는 것이 낫다.
* 일반적으로 스태틱 변수와 대비되는 의미로 클래스의 비스태틱 변수를 "멤버 변수"라고도 부르기 때문임.  

* 동일한 클래스의 모든 객체들에 의해 공유된다는 건 다소 부정확한 내용임. 
* 자바에서 정적인 변수나 메서드는 접근 제어자가 허용하는 한 같은 클래스 뿐 아니라 다른 클래스에서도 접근할 수 있음.

> 반복되는 질문 중 하나지만 이는 스태틱 자체에 대한 이해보다는 인스턴스와 클래스에 대한 개념이 아직 명확하게 잡혀있지 않은 경우 어렵게 느껴지는 내용임.

> 인스턴스와 클래스의 개념을 명확하게 알고 있다면, 멤버는 인스턴스(객체)에 속하는 것이고, 스태틱은 클래스 자체에 속하는 것으로 정의하면 그 것으로 끝임.

* 객체를 만들어야 호출이 가능하다는 제약은 굳이 법칙처럼 외울 필요가 없고 예컨대 특정한 사람(인스턴스/객체)을 한정하지 않고 그냥 "인간(클래스)의 나이(인스턴스 변수)는 얼마인가" 같은 질문을 하는 게 말이 안된다는 것을 이해하는데는 암기가 필요 없기 때문입니다.


출처: https://okky.kr/article/730788?note=2007538

1) 객체명.static_멤버명

2) 클래스명.static_멤버명

출처: https://neos518.tistory.com/52 [As I've always been]

### 박싱과 언박싱에 대해 설명

* Primitive Type의 값을 Wrapper class로 바꾸는 것을 말한다. 
* 기본 타입 - 인스턴스를 생성하지 않아도 됨
> 스레드 별로 접근 가능하다. 
* 참조 타입 - String, List
> 인스턴스를 생성해야 함.

* 인스턴스 이므로 힙에 저장되므로 스레드를 동시에 접근이 가능하므로 동기화 이슈가 많은 참조 타입. 

```java
int data = 512;
Integer value = new Integer(data);    // @deprecated(since="9")
```
* 오토 박싱과 오토 언박싱 덕분에 기본 타입과 박싱된 기본 타입을 편하게 구분없이 사용할 수 있다.

* 박싱 타입 보다는 기본 타입을 사용하라 

> 3가지 차이점이 있음 
***


## SPRING

### JPA vs Mybatis
* SQL Mapper와 ORM에 대해 먼저 알아두면 좋다.
#### SQL Mapper
SQL Mapper는 직접 SQL문을 작성해 DB를 접근하는 것이다.
Mybatis가 SQL Mapper에 해당한다.

#### ORM (Object Relational Mapping)
DB의 데이터를 객체로 매핑시켜 데이터를 접근할 수 있는 것이다.
ORM을 사용하면 SQL을 작성하지 않고도 메소드를 사용해 데이터를 조작할 수 있다.
JPA, Hibernate 등이 해당한다.

#### Mybatis
* Java에서는 DB에 접근할 수 있도록 JDBC라는 라이브러리를 제공한다.
* JDBC는 학습이 쉬워서 처음 DB 접근을 배울 때 자주 사용된다.
* 그렇지만 사용할 때마다 Connection을 생성해줘야 하고, 중복되는 코드가 많아 실제 개발에는 잘 안쓰이는 느낌이다.

* 이 JDBC를 사용하기 쉽게 만들어주는 것이 Mybatis이다.
* SQL Mapper에 해당한다. JDBC로 처리하는 부분의 일부를 코드와 파라미터 설정으로 매핑을 대신 해준다.

> 장점
* 학습이 쉽다.
* 소스코드와 sql을 분리할 수 있다.

> 단점
* 반복적인 작업이 반복된다.

### JPA (Java Persistent API)
* Java ORM 기술에 대한 API 표준 명세로, 이것 또한 Java에서 제공하는 API이다.
* 사용할 때 JPA, Spring Data JPA, Hibernate를 혼동하기 쉽다.

* JPA는 자바 어플리케이션에서 RDBMS를 사용하는 방식을 정의한 인터페이스이다.
* 라이브러리가 아님! -> 구현이 없다.
* Spring Data JPA는 JPA를 쓰기 좋게 만들어놓은 모듈이다.
* JPA interface를 구현해 Repository라는 인터페이스를 제공한다.
* Hibernate는 JPA의 구현체이다.

> 장점
* CRUD 쿼리를 자동으로 생성해준다.
* Entity에 속성만 추가해준다면 쿼리를 건들 필요가 없다.

> 단점
* 상대적으로 학습이 어렵다.
* 복잡한 쿼리 작성이 어렵다고 한다.


### Spring MVC vs WebFlux 비교

* MVC는 서블릿 컨테이너와 서블릿을 기반으로 웹 추상화 계층을 제공 
* Webflux는 서블릿 컨테이너 뿐만 아니라, Netty, Undertow와 같은 네트워크 어플리케이션 프레임워크도 지원하므로,  HTTP와 Reactive Stream 기반으로 웹 추상화 계층을 제공합니다. 

### WebFlux
> WebFlux 모듈에는 HTTP abstractions, Reactive Stream apdater, Reactive codes 그리고 non-blocking servlet api를 지원하는 core web api가 포함되어 있음

> server-side WebFlux 상에서 아래와 같이 두 가지 프로그램 모델로 구성이 가능합니다. 

* Annotated Controller : Spring MVC 모델 기반의 기존 spring-web 모듈과 같은 방식으로 구성하는 방법으로, Spring MVC에서 제공하는 어노테이션들을 그대로 사용가능합니다. 
* Functional Endpoints : Java 8 lambda style routing과 handling 방식입니다. 가벼운 routing기능과 request 처리 라이브러리라고 생각하면 쉽고, callback형태로써 요청이 있을 때만 호출된다는 점이 annotated controller방식과의 차이점입니다. 


***


## Infra/운영

### Join의 종류에 대해 아는대로 다 설명


### 정규화, 역정규화는 무엇인지?

[알아야 할 개념]
* 삽입이상 (Insertion Anomaly), 갱신이상 (Update Anomaly), 삭제이상 (Deletion Anomaly) 설명
* 함수적 종속성 (Functional Dependency) 

### 데이터베이스 정규화가 필요한 이유
* 데이터베이스를 잘못 설계하면 불필요한 데이터 중복으로 인한 공간낭비를 넘어 부작용을 초래할 수 있다. 
* 이러한 부작용을 이상(Anomaly) 이라고 하는데 이상 현상의 종류로 삽입이상, 갱신이상, 삭제이상이 있다.

#### 정규화 
* 정규화는 데이터를 중복되게 관리하지 않기 위한 방법이다. 그렇게 함으로써 데이터의 일관성(Consistency)을 높일 수 있다.

* 모델의 응집도(Cohesion)을 높여 객체지향 설계에 더 가까워진다.

#### 역정규화
* 역정규화는 성능향상을 위해 일부로 데이터를 중복된 상태로 만드는 방법이다.


#### JOIN 이란?

* 2개 이상의 테이블을 연결하여 데이터를 검색하는 방법이다.

* 보통 공통된 값인 PK 및 FK 값을 사용하여 조인한다.

* 조인은 조인 연산자에 따라, From 절의 조인 형태에 따라서 구별한다.


* JOIN의 구별


■ 연산자에 따른 분류

* EQUI JOIN : 두 테이블 간의 칼럼 값들이 서로 일치하는 경우 ( '=' 연산자 사용)

* NON EQUI JOIN : 두 테이블 간의 칼럼 값들이 서로 일치하는 경우 (비교 연산자 사용)



■ FROM 절의 JOIN 형태에 따른 분류 

* INNER JOIN : JOIN 조건에서 값이 일치하는 행만 반환

* OUTER JOIN : JOIN 조건에서 한쪽 값이 없더라도 행을 반환


***

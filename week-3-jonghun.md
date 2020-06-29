# JAVA

## Java8의 heap 메모리 구조를 설명해주세요 그리고 힙영역과 스택영역에 대해서 설명하시오
## 자바8에서 소개된 람다식과 메소드 레퍼런스를 설명하라.
## checked-exception VS unchecked-exception 차이점을 설명해보세요.

***

# SPRING

## @Service, @Component의 차이는 무엇인가?
@Component는 어떤 스프링이 관리하는 컴포넌트를 나타내는 일반적인 스테레오 타입이다. <br>
좀더 세부적인 유스 케이들을 위하여 @Component의 구체화된 형태로 @Repository, @Service,  @Controller들이 있다.

 @Repository

 퍼시스턴스(persistence) 레이어, 영속성을 가지는 속성(파일, 데이터베이스 등)

 @Service

 서비스 레이어

 @Controller

 프레젠테이션 레이어

따라서 당신의 컴포넌트 클래스들에 @Component를 붙일 수 있지만,   
@Repository, @Service, @Controller를 붙인다면  도구들이 클래스들을 처리하는데 더 적합하도록 할 수 있고 관점(aspects)에 더 연관성을 부여할 수 있다.

## 스프링 MVC 웹 요청 처리과정을 설명하시오
![mvcFlow](https://media.vlpt.us/images/lacomaco/post/c256efaa-1e94-400b-a2b2-ff249da6136e/SpringMvcFlow.png)


## @EnableWebMvc 는 어디에 필요한지 설명하시오

***

# Infra/운영

## heap dump를 튜닝하는 방법에 대해 설명해보세요.
## 레디스 캐시를 어떻게 사용해야하나?
## SSL 핸드쉐이킹 과정은?
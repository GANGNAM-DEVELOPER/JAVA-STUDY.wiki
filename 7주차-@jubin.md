- JAVA
    - JVM runtime data area
        - 메서드 영역 ( 메서드 주소, 전역변수)
        - 스택  영역  (메서드 내 지역 변수, callee 함수 주소 )
    - java의 non-static 멤버와 static 멤버의 차이
        - 참고 : [https://gmlwjd9405.github.io/2018/08/04/java-static.html](https://gmlwjd9405.github.io/2018/08/04/java-static.html)
        - static 멤버
            - 인스턴스가 생성되지 않아도 존재
            - 인스턴스 별 공유
            - 클래스이름.static멤버 접근 가능
            - 활용 : 전역변수, 전역함수, 공유멤버
            - 조건: static멤버만 접근, 사용 할 수 있다./ this 키워드를 사용할 수 없다.
        - non-static 멤버 (=인스턴스 멤버)
            - 인스턴스가 생성될 때 생성됨
            - 인스턴스멤버, static멤버 모두 사용할 수 있다.
    - 박싱과 언박싱에 대해 설명
        - 참고 : [http://blog.naver.com/PostView.nhn?blogId=heartflow89&logNo=220975218499&redirect=Dlog&widgetTypeCall=true](http://blog.naver.com/PostView.nhn?blogId=heartflow89&logNo=220975218499&redirect=Dlog&widgetTypeCall=true)
        - 기본 자료형 :byte, char, int, float, double, boolean
        - 참조 타입: 클래스, 인터페이스
        - wrapper class : 기본 자료형의 데이터를 인스턴스로 만들기 위해 사용,포장 하는 클래스 ( java.lang 패키지에 소속 )
            - 이유:
                - 레퍼런스 타입을 필요로 하는 경우가 많고 메서드가 많이 활용이 가능
                - 인스턴스 생성(힙 메모리에 저장)해 상속 및 재사용 가능
                - 문자열 등 자료간 형 변환 가능
            - 종류

            ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/54da3f6f-4c04-4932-8d9b-ee0817ed4e39/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/54da3f6f-4c04-4932-8d9b-ee0817ed4e39/Untitled.png)

        !! ?? char test = 'a' ; 이렇게 하면서 List<Character>로 해야되는지??

        - 박싱 : 기본 자료형 → 래퍼클래스의 객체로 만드는 과정
            - 방법 : valueOf 메서드
        - 언박싱: 래퍼클래스의 데이터 → 기본 자료형
            - 방법 : *[byte, int, ...기본자료형] Value()
        - 오토 박싱/ 오토 언박싱
        - 참고: 래퍼클래스 값은 기본연산자로 비교 불가능( 인스턴스 주소를 갖고 있기 때문 ) 그래서 eqauls()메소드를 사용하거나 언박싱을 해 값을 비교해야 된다.
- SPRING
    - JPA vs Mybatis
        - 참고 : [https://boss109.tistory.com/48](https://boss109.tistory.com/48)
        - 공통점 : Persistance API
        - Mybatis
            - sql mapper(sql <-> Object field) 를 이용해 자바 객체를 sql 문과 연결
        - JPA
            - POJO기반 ORM
            - Hibernate 프레임워크 구현체
            - 성능/세밀함(복잡한 쿼리)
        - 함께 사용할 수 있는가 ?
            - 참고 : [https://blog.jiniworld.me/55](https://blog.jiniworld.me/55)
    - SPRING MVC vs Webflux 비교
        - 참고 [http://wiki.sys4u.co.kr/pages/viewpage.action?pageId=8552586](http://wiki.sys4u.co.kr/pages/viewpage.action?pageId=8552586)
        - 블러킹(동기)/ 비동기
        - 서블릿 기반 웹 추상화 계층 /  서블릿 + Netty , Undertow (네트워크 프레임워크) 지원
        - Webflux:

            HTTP abstractions, Reactive Stream apdater, Reactive codes 그리고 non-blocking servlet api를 지원하는 core web api가 포함, 다음 두가지 모델로 구성 가능

            - Annotated Controller : Spring MVC 모델 기반의 기존 spring-web 모듈과 같은 방식으로 구성하는 방법으로, Spring MVC에서 제공하는 어노테이션들을 그대로 사용가능합니다.
            - Functional Endpoints : Java 8 lambda style routing과 handling 방식입니다. 가벼운 routing기능과 request 처리 라이브러리라고 생각하면 쉽고, callback형태로써 요청이 있을 때만 호출된다는 점이 annotated controller방식과의 차이점입니다.

        ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/be88a1ef-9e34-4683-adac-55bcd8e64b6a/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/be88a1ef-9e34-4683-adac-55bcd8e64b6a/Untitled.png)

        ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5e28e221-1213-4168-b7d6-b589b59e457f/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5e28e221-1213-4168-b7d6-b589b59e457f/Untitled.png)

- Infra/운영
    - Join의 종류에 대해 아는대로 다 설명
        - Inner join : join 조건에만 맞는 행 검색
        - outer join
        - cross join
        - full outer join
        - self join
    - 정규화, 역정규화는 무엇인지?
        
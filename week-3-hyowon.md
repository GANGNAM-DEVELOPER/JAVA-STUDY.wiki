# 목차
- JAVA (두용선)
    - 1. Java8의 heap 메모리 구조를 설명해주세요 그리고 힙영역과 스택영역에 대해서 설명하시오
    - 2. 자바8에서 소개된 람다식과 메소드 레퍼런스를 설명하라.
    - 3. checked-exception VS unchecked-exception 차이점을 설명해보세요.
- SPRING (주종훈)
    - 4. @Service, @Component의 차이는 무엇인가?
    - 5. 스프링 MVC 웹 요청 처리과정을 설명하시오
    - 6. @EnableWebMvc 는 어디에 필요한지 설명하시오
- Infra/운영 (유정현)
    - 7. heap dump를 튜닝하는 방법에 대해 설명해보세요.
    - 8. 레디스 캐시를 어떻게 사용해야하나?
    - 9. SSL 핸드쉐이킹 과정은?

&nbsp;

# 1. Java8의 heap 메모리 구조 설명. 힙영역과 스택영역 설명

## Heap

> 객체 인스턴스와 Array가 저장되고 모든 Thread들에 의해 공유되는 영역. 그렇기 때문에 Thread 사이에서 동일한 Instance를 공유하거나 Class Variable을 사용하는 경우, 모든 Thread들이 접근할 수 있기 때문에 동기화 문제가 수반됩니다.

모든 `**클래스 인스턴스**` 및 `**배열**`에 대한 메모리가 할당되는 런타임 데이터 영역입니다. 힙은 모든 Thread들에 의에 공유되는 영역이기 때문에 **동기화 문제**가 발생할 수 있습니다.

Heap은 JVM 시작시 생성되는데, Heap은 단순히 배열과 객체 인스턴스를 저장하는 공간일 뿐이며 이 공간의 넓이나 그 안의 객체를 할당 해제하는 작업은 가비지 콜렉터라 불리는 자동 스토리지 관리 시스템에 의해 수행됩니다.

힙의 크기는 고정적으로 정해두거나, 필요에 의해 유동적으로 변경되도록 정해놓을 수도 있으며 힙의 메모리는 연속적일 필요는 없습니다.

개발자 또는 사용자가 Heap 공간을 제어할 수도 있습니다. 이런 작업을 JVM 튜닝이라고 하는데, 힙의 초기 크기를 설정하거나, 힙 공간이 동적으로 변경되는 경우엔 최대, 최소 힙 크기도 설정 가능합니다. 힙 공간이 클수록 가비지 수집 빈도는 줄지만 수행시간이 늘어납니다.

다만, 가비지 컬렉터가 만들수있는 최대 공간을 넘는 heap 공간이 필요하게 되면 JVM은 **`OutOfMemoryError`** 를 던집니다.

```
// Oracle 사의 atomic JVM Heap 튜닝 옵션
Setting the New generation heap size
-XX:NewSize

Setting the maximum New generation heap size
-XX:MaxNewSize

Setting New heap size ratios
-XX:SurvivorRatio

Setting initial heap size
-Xms

Setting maximum heap size
-Xmx

Setting Big Heaps and Intimate Shared Memory
-XX:+UseISM -XX:+AggressiveHeap
```

사용예시

```
$ java -XX:NewSize=128m -XX:MaxNewSize=128m -XX:SurvivorRatio=8 -Xms512m -Xmx512m
```

메모리 표기는 기본적으로 바이트 단위로 작성됩니다. 더 큰 단위를 작성하려면

K : 킬로바이트

M : 메가바이트

G : 기가바이트

를 사용하며, 대소문자 구분 없이 사용 가능합니다.

&nbsp;
## Stack

JVM 내에는 스택이 두 종류(JVM stack, native method stack)이 존재하는데, 우리가 익히 아는 JVM 스택에 대해 얘기해보겠습니다.

![helloworld-1230-4.png](https://d2.naver.com/content/images/2015/06/helloworld-1230-4.png)

> 메서드와 로컬 변수들이 저장되는 공간.   
각 스레드마다 하나씩 존재하며 스레드가 시작될 때 생성됩니다.

스택은 스택 프레임이라는 구조체를 저장합니다. JVM은 스택 프레임을 추가하고(push) 제거하는(pop) 동작만 수행합니다. 예외가 발생하면 printStackTrace()가 돌면서 찍는 로그 한 줄이 하나의 스택 프레임을 나타냅니다.

### 스택 프레임

JVM 내에서 `**메서드**`가 수행될 때마다 스택 프레임이 생성되어 JVM 스택에 추가되고, 메서드가 종료되면 스택 프레임이 제거됩니다. 스택 프레임의 크기는 내부의 세 공간의 합으로 결정됩니다.

1. 지역 변수 배열 
2. 피연산자 스택(operand stack)
3. 현재 실행중인 메서드가 속한 클래스의 런타임 상수 풀의 레퍼런스

각각의 크기는 컴파일 시에 결정되기 때문에 스택 프레임의 크기도 메서드에 따라 크기가 고정됩니다.

### 기타
**Java 8에서 PermGen이 삭제된 이유**
- JDK 8부터 Permanent Heap 영역이 제거되었다.
    - 대신 Metaspace 영역이 추가되었다.
    - Perm은 JVM에 의해 크기가 강제되던 영역이다.
- Metaspace는 Native memory 영역으로, OS가 자동으로 크기를 조절한다.
    - 옵션으로 Metaspace의 크기를 줄일 수도 있다.
- 그 결과 기존과 비교해 큰 메모리 영역을 사용할 수 있게 되었다.
    - Perm 영역 크기로 인한 `java.lang.OutOfMemoryError`를 더 보기 힘들어진다.

## 참고
JVM specification 7, 8  
[Chapter 2. The Structure of the Java Virtual Machine](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-2.html#jvms-2.5.3)  
[The Java® Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se8/html/)

JVM 튜닝  
[Tuning Java Virtual Machines (JVMs)](https://docs.oracle.com/cd/E15523_01/web.1111/e13814/jvm_tuning.htm#PERFM159)

oracle JVM heap 공식문서  
[https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-2.html#jvms-2.5.3](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-2.html#jvms-2.5.3)

JVM Heap 관련 포스팅  
[https://12bme.tistory.com/382](https://12bme.tistory.com/382)

JVM stack Naver D2  
[https://d2.naver.com/helloworld/1230](https://d2.naver.com/helloworld/1230)

java PermGen이 삭제된 이유  
[https://johngrib.github.io/wiki/java8-why-permgen-removed/](https://johngrib.github.io/wiki/java8-why-permgen-removed/)  
[https://openjdk.java.net/jeps/122](https://openjdk.java.net/jeps/122)

&nbsp;
# 2. Java 8의 람다식과 메서드 레퍼런스 설명
## 람다식

함수를 변수처럼 사용할 수 있는 개념.

java 8 이전에는 메서드를 실행하려면 클래스를 통해 해당 메서드에 접근해야 하며 메서드를 변수에 넣을 수 없었다.

이제는 메서드를 변수처럼 사용할 수 있기 때문에 메서드를 다른 메서드의 파라미터로 전달하거나, 메서드의 리턴값으로 함수를 받을 수 있다.

이제 Java의 메서드도 제한적으로 일급 객체라고 볼 수 있다.

일급 객체의 조건

- 변수(variable)에 담을 수 있다
- 인자(parameter)로 전달할 수 있다
- 반환값(return value)으로 전달할 수 있다

다만, 모든 메서드가 일급 객체가 될 수 없다. 람다식의 조건인 `@FunctionalInterface 를 붙인 인터페이스` 내의 메서드가 아니라면 람다 표현식을 사용할 수 없기 때문이다.

또한 한계로서 함수형을 새로 정의한 것이 아닌, 기존에 존재하는 interface의 형태를 빌어 람다식을 표현했을 뿐이라는 점도 있다.

### 장점

1. 코드의 라인수가 줄어든다
2. 병렬 프로그래밍이 가능하다.
3. 메소드로 행동방식을 전달할수 있다.
4. 의도의 명확성

### 단점

1. 람다식의 호출을 위해 직접 메소드를 불러야 한다.
2. 재귀 람다식의 호출이 까다롭다.
3. 클로저가 지원되지 않는다.
4. 함수 외부의 값을 변경한다.

### 람다식이 적용된 인터페이스

- java.util.Predicate
- java.util.Function
- java.util.Consumer
- java.util.Supplier


&nbsp;
## 메서드 레퍼런스

메서드명으로 메서드를 가리키는데 도움을 준다. 

`::` 심볼로 표현되며, 아래와 같은 타입의 메서드를 가리킬 수 있다.

1. static 메서드
2. instance 메서드(public)
3. new 연산자를 사용한 생성자 (TreeSet::new)

```java
public class Java8Tester {

    public static void main(String args[]) {
        List names = new ArrayList();

        names.add("Mahesh");
        names.add("Suresh");
        names.add("Ramesh");
        names.add("Naresh");
        names.add("Kalpesh");

        names.forEach(System.out::println);
        // 기존 방식
//        for(String s : names)
//            System.out.println(s);
    }
}
```

| 함수형 인터페이스              | 파라미터타입 | 반환 타입   | 추상 메서드 이름 | 설명                               | 다른 메소드                       |
| ---------------------- | ------ | ------- | --------- | -------------------------------- | ---------------------------- |
| Runnable               | 없음     | void    | run       | 인자나 반환 값 없이 액션을 수행한다.            | 없음                           |
| Supplier               | 없음     | T       | get       | T 타입 값을 공급한다.                    | 없음                           |
| Consumer               | T      | void    | accept    | T 타입 값을 소비한다.                    | andThen                      |
| BiConsumer&lt;T, U>    | T, U   | void    | accept    | T와 U타입 값을 소비한다.                  | andThen                      |
| Function&lt;T, R>      | T      | R       | apply     | T 타입 인자를 받는 함수다.                 | compose, andThen, identity |
| BiFunction&lt;T, U, R> | T, U   | R       | apply     | T와 U타입 인자를 받는 함수다.               | andThen                      |
| UnaryOperator          | T      | T       | apply     | T 타입에 적용하는 단항 연산자다.              | compose, andThen, identity |
| BinaryOperator         | T, T   | T       | apply     | T 타입에 적용하는 이항 연산자다.              | andThen, maxBy, minBy      |
| Predicate              | T      | boolean | test      | Boolean 값을 반환하는 함수다.             | and, or, negate, isEqual  |
| BiPredicate&lt;T, U>   | T, U   | boolean | test      | 두 가지 인자를 받고 boolean 값을 반환하는 함수다. | and, or, negate            |

## 참고
람다 표현식
[https://m.blog.naver.com/2feelus/220695347170](https://m.blog.naver.com/2feelus/220695347170)  
[https://imcts.github.io/java-lambda/](https://imcts.github.io/java-lambda/)  
[https://www.tutorialspoint.com/java8/java8_lambda_expressions.htm](https://www.tutorialspoint.com/java8/java8_lambda_expressions.htm)  
메서드 레퍼런스
[https://imcts.github.io/java-method-reference/](https://imcts.github.io/java-method-reference/)  
[https://www.tutorialspoint.com/java8/java8_method_references.htm](https://www.tutorialspoint.com/java8/java8_method_references.htm)

&nbsp;
# 3. checked exception VS unchecked exception

자바에는 RuntimeException을 상속하지 않고 꼭 처리해야 하는 `Checked Exception` 과, 명시적으로 처리하지 않아도 되는 `Unchecked Exception` 이 있다.

&nbsp;  

![](https://madplay.github.io/img/post/2019-03-02-java-checked-unchecked-exceptions-2.png)


&nbsp;
# 4. @Service와 @Component의 차이

스프링 프레임워크에서 사용되는 어노테이션들로, @Component를 상속받아 만든 것이 @Service 이다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FHNF47%2FbtqBZqJKhYN%2FQRfIkLBIkA85hKvZFr83v1%2Fimg.jpg)

## @Component

Spring에서 관리되는 객체임을 표시해주는 어노테이션

scan-auto-detection과 dependency injection을 사용하기 위해서 사용되는 가장 기본 어노테이션

이 어노테이션이 없으면 DI 컨테이너는 객체를 찾지 못한다.

## **@Controller**

Web MVC 코드에 사용되는 어노테이션이다. @RequestMapping 어노테이션을 해당 어노테이션 밑에서만 사용할 수 있다.

## @Repository

데이터 저장소를 정의함

퍼시스턴스(persistence) 레이어, 영속성을 가지는 속성(파일, 데이터베이스 등)

## **@Service**

비즈니스 로직이나 respository layer를 호출하는 함수에 사용된다.

다른 어노테이션과 다르게 @Component에 추가된 기능은 없다. 

그러나 필요할 때 특정 예외, 예외처리 로직을 추가할 수 있다.

## @Service VS @Component

> Therefore, you can annotate your component classes with @Component, but by annotating them with @Repository, @Service, or@Controller instead, your classes are more properly suited for processing by tools or associating with aspects.
 [spring reference](https://docs.spring.io/spring/docs/current/spring-framework-reference/core.html#beans)

일반적으로 컴포넌트 클래스에 단순히 @Component를 붙일 수도 있지만,  
@Repository, @Service, @Controller를 붙인다면 그 클래스가 가진 관점(aspect)에 맞게 더 잘 처리될 것이다.

## 참고
[https://madplay.github.io/post/java-checked-unchecked-exceptions](https://madplay.github.io/post/java-checked-unchecked-exceptions)  
[https://boss109.tistory.com/64](https://boss109.tistory.com/64)



&nbsp;
# 5. 스프링 MVC의 웹 요청 처리과정 설명

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fda666c3-e177-4a35-81f4-f0029647a692/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fda666c3-e177-4a35-81f4-f0029647a692/Untitled.png)

1. HTTP요청

(브라우저,웹컨테이너의 도움을 받아) 화면의 HTTP요청을 `DispatcherServlet`의 `RequestMappingHandlerMapping`/`RequestMappingHandlerAdaptor` 가 받습니다.

`DispatcherServlet`은 일종의 프론트 컨트롤러 역할을 합니다.

2. 요청

받아서 컨트롤러로 갔습니다.

3. 생성

MVC. 서비스, 서비스dao, 매퍼 열심히 해서 결과물을 모델에 넣어줍니다.

4. 모델/뷰 반환

model과 뷰(return 옆의 문자열)를 디스패처 서블릿으로 반환합니다.

5. 모델

그걸 JstlView가 받아가지고 그리다가 JSTL을 만나면 모델을 참고하여 HTML을 생성합니다.

6. 생성

생성한 HTML을 (HTTP통신을 관장하는) 서블릿컨테이너한테 넘겨줍니다.

7. HTTP응답

걔가 HTTP통신을 통해서 파싱해서 화면에 떨궈줍니다.

## 출처
[week 9(MVC,spring,배열)](https://blog.naver.com/willow_weed/221557376088)|**작성자** [hwp](https://blog.naver.com/willow_weed)


&nbsp;
# 6. @EnableWebMvc의 사용처

@Enable 어노테이션은 개발자를 대신해 많은 설정을 대신해주는 어노테이션입니다.

즉, @EnableWebMvc은 Spring MVC에서 필요한 bean 설정을 자동으로 해주는 어노테이션이며,

@Configuration 설정을 임포트하는 방식으로 구현되어있습니다.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@Documented
@Import(DelegatingWebMvcConfiguration.class) // == @Configuration 설정
public @interface EnableWebMvc {
}
```
또한, 기본적으로 등록되는 Bean 이외에 추가적으로 개발자가 Bean 등록을 손쉽게 할 수 있도록 지원합니다.
# java optional에 대한 기능 설명과 예시를 설명해보시오
## Optional 클래스
## java.util.Optional<T> 클래스
Optional<T> 클래스는 Integer나 Double 클래스처럼 'T'타입의 객체를 포장해 주는 래퍼 클래스(Wrapper class)입니다.

따라서 Optional 인스턴스는 모든 타입의 참조 변수를 저장할 수 있습니다.

 

이러한 Optional 객체를 사용하면 예상치 못한 NullPointerException 예외를 제공되는 메소드로 간단히 회피할 수 있습니다.

즉, 복잡한 조건문 없이도 널(null) 값으로 인해 발생하는 예외를 처리할 수 있게 됩니다.

Optional 객체의 생성
of() 메소드나 ofNullable() 메소드를 사용하여 Optional 객체를 생성할 수 있습니다.

 

of() 메소드는 null이 아닌 명시된 값을 가지는 Optional 객체를 반환합니다.

만약 of() 메소드를 통해 생성된 Optional 객체에 null이 저장되면 NullPointerException 예외가 발생합니다.

 

따라서 만약 참조 변수의 값이 만에 하나 null이 될 가능성이 있다면, ofNullable() 메소드를 사용하여 Optional 객체를 생성하는 것이 좋습니다.

ofNullable() 메소드는 명시된 값이 null이 아니면 명시된 값을 가지는 Optional 객체를 반환하며, 명시된 값이 null이면 비어있는 Optional 객체를 반환합니다.

### 예제
 

Optional<String> opt = Optional.ofNullable("자바 Optional 객체");

System.out.println(opt.get());

 

### 코딩연습 ▶

실행 결과
자바 Optional 객체

Optional 객체에 접근
get() 메소드를 사용하면 Optional 객체에 저장된 값에 접근할 수 있습니다.

만약 Optional 객체에 저장된 값이 null이면, NoSuchElementException 예외가 발생합니다.

따라서 get() 메소드를 호출하기 전에 isPresent() 메소드를 사용하여 Optional 객체에 저장된 값이 null인지 아닌지를 먼저 확인한 후 호출하는 것이 좋습니다.

 

다음 예제는 isPresent() 메소드를 이용하여 좀 더 안전하게 Optional 객체에 저장된 값에 접근하는 예제입니다.

### 예제
```
Optional<String> opt = Optional.ofNullable("자바 Optional 객체");

 

if(opt.isPresent()) {

    System.out.println(opt.get());

}
```
### 코딩연습 ▶

실행 결과
자바 Optional 객체

 

또한, 다음과 같은 메소드를 사용하여 null 대신에 대체할 값을 지정할 수도 있습니다.

 

1. orElse() 메소드 : 저장된 값이 존재하면 그 값을 반환하고, 값이 존재하지 않으면 인수로 전달된 값을 반환함.

2. orElseGet() 메소드 : 저장된 값이 존재하면 그 값을 반환하고, 값이 존재하지 않으면 인수로 전달된 람다 표현식의 결괏값을 반환함.

3. orElseThrow() 메소드 : 저장된 값이 존재하면 그 값을 반환하고, 값이 존재하지 않으면 인수로 전달된 예외를 발생시킴.

 

### 예제
```
Optional<String> opt = Optional.empty(); // Optional를 null로 초기화함.

System.out.println(opt.orElse("빈 Optional 객체"));
System.out.println(opt.orElseGet(String::new));
```
### 코딩연습 ▶

실행 결과
빈 Optional 객체

 

위의 예제에서 사용된 empty() 메소드는 Optional 객체를 null로 초기화해줍니다.

기본 타입의 Optional 클래스
자바에서는 IntStream 클래스와 같이 기본 타입 스트림을 위한 별도의 Optional 클래스를 제공하고 있습니다.

 

1. OptionalInt 클래스

2. OptionalLong 클래스

3. OptionalDouble 클래스

 

이러한 클래스는 반환 타입이 Optional<T> 타입이 아니라 해당 기본 타입이라는 사실만 제외하면 거의 모든 면에서 비슷합니다.

 

또한, Optional 객체에서 get() 메소드를 사용하여 저장된 값에 접근할 수 있는 것처럼 클래스별로 저장된 값에 접근할 수 있는 다음과 같은 메소드를 제공하고 있습니다.

클래스	저장된 값에 접근하는 메소드
Optional<T>	T get()
OptionalInt	int getAsInt()
OptionalLong	long getAsLong()
OptionalDouble	double getAsDouble()
 

예제
IntStream stream = IntStream.of(4, 2, 1, 3);

OptionalInt result = stream.findFirst();

 

System.out.println(result.getAsInt());

### 코딩연습 ▶

### 실행 결과
4

### Optional 메소드
Optional 클래스의 메소드는 다음과 같습니다.

메소드 설명
`static <T> Optional<T> empty()`	
아무런 값도 가지지 않는 비어있는 Optional 객체를 반환함.
`T get()`	
Optional 객체에 저장된 값을 반환함.

`boolean isPresent()`	
저장된 값이 존재하면 true를 반환하고, 값이 존재하지 않으면 false를 반환함.

`static <T> Optional<T> of(T value)`	
null이 아닌 명시된 값을 가지는 Optional 객체를 반환함.

`static <T> Optional<T> ofNullable(T value)`	
명시된 값이 null이 아니면 명시된 값을 가지는 Optional 객체를 반환하며, 명시된 값이 null이면 비어있는 Optional 객체를 반환함.

`T orElse(T other)`
저장된 값이 존재하면 그 값을 반환하고, 값이 존재하지 않으면 인수로 전달된 값을 반환함.

`T orElseGet(Supplier<? extends T> other)`	
저장된 값이 존재하면 그 값을 반환하고, 값이 존재하지 않으면 인수로 전달된 람다 표현식의 결괏값을 반환함.

`<X extends Throwable> T
orElseThrow(Supplier<? extends X>  exceptionSupplier)`	
저장된 값이 존재하면 그 값을 반환하고, 값이 존재하지 않으면 인수로 전달된 예외를 발생시킴.


# 자바 람다 & 클로저란 무엇인가?

## 람다와 클로저
- 자바 커뮤니티에서는 클로저와 람다를 혼용하면서 개념 상 혼란이 있었습니다. 그래서 자바 8부터 클로저를 지원한다는 글을 보기도 합니다. 
- 자바에서의 람다와 클로저를 명확히 구분해보고자 합니다.

## 클로저 Closure
- 보통의 함수는 외부에서 인자를 받아서 로직을 처리합니다. 
- 그런데 클로저는 자신을 둘러싼 context 내의 변수에 접근할 수 있습니다.
- 즉, 외부 범위의 변수를 함수 내부로 바인딩하는 기술입니다.

- 특이한 점은 자신을 둘러싼 외부 함수가 종료되더라도 이 값이 유지가 됩니다. 
- 함수에서 사용하는 값들은 클로저가 생성되는 시점에서 정의되고 함수 자체가 복사되어 따로 존재하기 때문입니다.

```
function add(x)
  function addX(y)
    return y + x
  return addX
```
- 함수 addX 내부에서 x 는 현재 함수를 둘러싸고 있는 외부 컨텍스트에 존재합니다. 
- add 에서 이 함수가 리턴되는데 x 의 값(value)이나 참조(reference)를 복사한 클로저가 리턴됩니다. 
- 함수를 일급 객체 (first-class citizens) 로 취급하는 언어에서는 이를 변수로 받아서 사용이 가능합니다. 
- 넣어주는 x 값에 따라 함수가 생성되는 것을 볼 수 있습니다.

```
variable add1 = add(1) // return y + 1
variable add5 = add(5) // return y + 5

assert add1(3) = 4
assert add5(3) = 8
```

## 자바 속 클로저
- 그렇다면 자바에서의 클로저는 어떨까요? 클래스 내부의 필드에 접근하는 메소드를 생각해봅시다. 
- 이미 자바에서는 클로저가 있습니다. 메소드 내에서 외부 컨텍스트의 변수를 참조하기 때문이죠. 하지만 메소드는 함수가 아니고, 일급 객체도 아닙니다.

자바에서의 클로저 예제를 살펴보겠습니다.

```
public class ClosureTest {
  private Integer b = 2;
  
  private Stream<Integer> calculate(Stream<Integer> stream, Integer a) {
    return stream.map(t -> t * a + b);
  }

  public static void main(String... args) {
    
    List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
    List<Integer> result = new ClosureTest()
      .calculate(list.stream(), 3)
      .collect(Collectors.toList());
    System.out.println(result); // [5, 8, 11, 14, 17]
  }
}
```
- calculate 메소드에서 map 메소드를 호출하고 있습니다. 여기서 인자로 넘어가는 람다가 있는데 내부에서 외부 변수인 a와 b를 참조하고 있습니다. 이 때 a 와 b 는 컴파일러가 `final` 로 간주합니다. 내부에서 필요로 하는 정보를 넘길 때 값이 변경되면 의도하지 않은 결과가 나올 수 있기 때문에, 해당 값은 변하지 않아야 합니다. 따라서 컴파일러는 해당 값을 상수로 취급하는 거죠. 이전 포스트에서 유사 파이널(effectively final)을 살펴봤었죠. 따라서 값을 변경하려고 하면 다음과 같은 컴파일 에러를 볼 수 있습니다.

```
private Stream<Integer> calculate(Stream<Integer> stream, Integer a) {
  a = 10; // 값 변경 불가
  // Variable used in lambda expression should be final or effectively final
  return stream.map(t -> t * a + b);
}
```
이를 우회하는 방법은 이전 포스트에서 살펴본 것처럼 **객체를 이용**하면 됩니다. 객체를 사용하기 위해서 다음과 같이 예제를 변경해보겠습니다.

```
public class ClosureTest {
  private Integer b = 2;

  private Integer getB() {
    return b;
  }

  private Stream<Integer> calculate(Stream<Integer> stream, Int a) {
    a.setValue(10); // 값 변경 가능
    return stream.map(t -> t * a.value + getB());
  }
}

class Int {
  public int value;
  public Int(int value) {
    this.value = value;
  }
  public void setValue(int value) {
    this.value = value;
  }
}
```
- 그렇게 되면 참조값이 final 이기 때문에 객체 안의 값은 변경할 수 있게 됩니다.

```
public static void main(String... args) {

  List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
  List<Integer> result = new ClosureTest()
    .calculate(list.stream(), new Int(3))
    .collect(Collectors.toList());
  System.out.println(result); // [12, 22, 32, 42, 52]
}
```
- 하지만 이는 side effect 를 발생시킬 수 있어 위험한 방법입니다.

## 차이점
- 람다와 클로저는 모두 익명의 특정 기능 블록입니다. 차이점은 **클로저는 외부 변수를 참조하고, 람다는 매개변수만 참조**한다는 겁니다.

```
// Lambda.
(server) -> server.isRunning();

// Closure. 외부의 server 라는 변수를 참조
() -> server.isRunning();
```
- 클로저는 외부에 의존성이 있고, 람다는 외부에 의존성이 없는 스태틱 메소드와 비슷합니다.

다음 예제는 폴링 후 조건에 따라 대기하는 메소드입니다. Predicate 를 이용해 검증하고 결과에 따라 짧은 시간 동안 멈춥니다.

```
static <T> void waitFor(T input, Predicate<T> predicate) throws InterruptedException {
  while (!predicate.test(input)) {
    Thread.sleep(250);
  }
}
```
어떤 HTTP 서버가 구동 중인지 확인하는 간단한 람다를 넘겨보겠습니다. 이때 매개변수를 참조하고 있기 때문에 그 외의 외부 변수에 대한 참조가 없죠. 런타임에 제공하는 서버 변수를 컴파일러가 참고할 필요가 없는 람다입니다. 외부 변수에 영향이 없기 때문에 더 효율적으로 동작합니다.

```
waitFor(new HttpServer(), (server) -> !server.isRunning());
waitFor(new HttpServer(), HttpServer::isRunning); // 메소드 참조
```
이번엔 동일한 로직을 클로저를 이용해 구현해보겠습니다. 인자 없이 boolean 값을 리턴하는 함수형 인터페이스를 하나 만듭니다.

```
static <T> void waitFor(Condition condition) throws InterruptedException {
  while (!condition.isSatisfied()) {
    Thread.sleep(250);
  }
}

@FunctionalInterface
interface Condition {
  boolean isSatisfied();
}
```
받아오는 정보가 없기 때문에 여기서는 판단에 필요한 정보를 외부에서 참조해야한다는 것을 알 수 있습니다. 이 변수는 컴파일러에 의해 복사됩니다. 이것은 클로저입니다.

```
void closure() throws InterruptedException {
  HttpServer server = new HttpServer();
  waitFor(() -> !server.isRunning());
}
```
자바에서 클로저는 **함수의 인스턴스**입니다. 람다가 스태틱 메소드와 비슷하다면 외부 변수를 참조하는 익명 클래스가 클로저와 비슷하다고 볼 수 있습니다.

```
void anonymousClassClosure() throws InterruptedException {
  HttpServer server = new HttpServer();
  waitFor(new Condition() {
    @Override
    public boolean isSatisfied() {
      return !server.isRunning();
    }
  });
}
```
### 결론
설명이 길었는데, 결론은 람다는 클로저를 포함하는 더 큰 개념이라고 볼 수 있습니다. 람다가 자신의 범위 밖에 있는 변수를 사용하면 그것은 람다인 동시에 클로저입니다.






# 스프링5의 특징에 대해 설명해보시오

- Spring Framework 5.0은 2013 년 12 월 버전 4가 출시 된 이후 Spring Framework의 첫 번째 주요 릴리스입니다. Spring Framework 프로젝트 책임자 인  Juergen Hoeller 는 2016 년 7 월 28 일에 첫 번째 Spring Framework 5.0 마일스톤 (5.0 M1)을 발표했습니다 .

- 이제 거의 1 년 후, 릴리스 후보 3 (RC3)이 2017 년 7 월 18 일에 릴리스 될 예정입니다. 이것은 Spring Framework의 첫 번째 GA (일반 가용성) 릴리스 에 대한 로드맵 의 최종 릴리스가 될 것으로 예상됩니다. 

- 높은 수준에서 Spring Framework 5.0의 기능은 다음과 같이 분류 할 수 있습니다.


***

- JDK 기준 업데이트.
- 핵심 프레임 워크 개정.
- 핵심 컨테이너 업데이트.
- Kotlin을 사용한 함수형 프로그래밍.
- 반응형 프로그래밍 모델.
- 테스트 개선.
- 라이브러리 지원.
- 지원 중단.


### Spring Framework 5.0 용 JDK 기준 업데이트
- 전체 Spring Framework 5.0 코드베이스는 Java 8에서 실행됩니다. 따라서 Java 8은 Spring Framework 5.0에서 작동하기위한 최소 요구 사항입니다.
- 이것은 실제로 프레임 워크에서 매우 중요합니다. 개발자로서 우리는 최신 Java 릴리스에있는 모든 새로운 기능을 즐길 수 있었습니다. 프레임 워크 자체는 더 이상 사용되지 않는 Java 릴리스를 지원하는 데 많은 짐을 싣고있었습니다.

- 원래 Spring Framework 5.0은 Java 9에서 릴리스 될 예정이었습니다. 그러나 Java 9 릴리스가 18 개월 늦게 실행되면서 Spring 팀 은 Spring Framework 5.0 릴리스를 Java 9에서 분리하기로 결정했습니다. 그러나 Java 9가 출시되면 ( 2017 년 9 월 예정 ) Spring Framework 5.0이 준비됩니다.

### 핵심 프레임 워크 개정
- 핵심 Spring Framework 5.0은 Java 8에 도입 된 새로운 기능을 활용하도록 수정되었습니다. 핵심 기능은 다음과 같습니다.

- Java 8 리플렉션 향상을 기반으로 Spring Framework 5.0의 메서드 매개 변수에 효율적으로 액세스 할 수 있습니다.
- Core Spring 인터페이스는 이제 Java 8 기본 메소드에 빌드 된 선택적 선언을 제공합니다.
- @Nullable 및 @NotNull 주석 명시 적으로 널 (NULL) 인수와 반환 값을 표시합니다. 이렇게하면 런타임에 NullPointerException을 발생시키는 대신 컴파일 타임에 null 값을 처리 할 수 ​​있습니다.
- 로깅 측면에서 Spring Framework 5.0은 표준 Commons Logging 대신 spring-jcl이라는 Commons Logging 브리지 모듈과 함께 기본 제공됩니다. 또한이 새 버전은 추- 가 브리지없이 Log4j 2.x, SLF4J, JUL (java.util.logging)을 자동으로 감지합니다.

- 방어 프로그래밍은 또한 getFile 메소드에 대한 isFile 표시기를 제공하는 Resource 추상화로 추진력을 얻습니다.

### 핵심 컨테이너 업데이트
- Spring Framework 5.0은 이제 클래스 경로 스캔의 대안으로 **후보 컴포넌트 인덱스**를 지원합니다. 
이 지원은 클래스 경로 스캐너에서 `후보 구성 요소 식별 단계`를 바로 가기 위해 추가되었습니다.
- 애플리케이션 빌드 태스크는 현재 프로젝트에 대한 자체 `META-INF / spring.components` 파일을 정의 할 수 있습니다. 컴파일 시간에 소스 모델이 검사되고 JPA 엔티티와 Spring 컴포넌트가 플래그됩니다.

- 클래스 경로를 스캔하지 않고 **색인에서 항목을 읽는 것**은 클래스가 200 개 미만인 소규모 프로젝트의 경우 큰 차이가 없습니다. 그러나 대규모 프로젝트에는 상당한 영향을 미칩니다. 구성 요소 인덱스를로드하는 것은 저렴합니다. 따라서 인덱스를 사용한 시작 시간은 클래스 수가 증가함에 따라 일정하게 유지됩니다. 

- 이것이 우리 개발자에게 의미하는 바는 **대규모 Spring 프로젝트에서 애플리케이션의 시작 시간이 크게 단축**된다는 것입니다. 20 초 또는 30 초는 그리 많지 않은 것 같지만 하루에 수십 또는 수백 번 그 시간을 기다리면 더해집니다. **구성 요소 인덱스**를 사용하면 일일 생산성에 도움이됩니다.

- Spring의 Jira 에서 컴포넌트 인덱스 기능에 대한 자세한 정보를 찾을 수 있습니다  .

- 이제 `@Nullable` 주석을 선택적 주입 지점에 대한 표시기로 사용할 수도 있습니다. `@Nullable`을 사용하면 소비자에게 값이 null이되도록 준비해야하는 의무가 부과됩니다. 이렇게하면 런타임에 `NullPointerException`을 발생시키는 대신 **컴파일 타임**에 null 값을 처리 할 수 ​​있습니다.


### 릴리스 노트의 다른 새롭고 향상된 기능은 다음과 같습니다.

- 기능적인 프로그래밍 스타일의 구현 GenericApplicationContext 및  AnnotationConfigApplicationContext.
- 인터페이스 메서드에서 트랜잭션, 캐싱 및 비동기 주석을 일관되게 감지합니다.
- XML 구성 네임 스페이스는 버전없는 스키마로 간소화되었습니다.


### Kotlin을 사용한 함수형 프로그래밍
- Spring Framework 5.0은 JetBrains Kotlin 언어를 지원 합니다. Kotlin은 함수형 프로그래밍 스타일을 지원하는 객체 지향 언어입니다. Kotlin은 JVM 위에서 실행되지만 이에 국한되지는 않습니다.

- Kotlin 지원을 통해 개발자는 기능적인 Spring 프로그래밍, 특히 기능적인 웹 엔드 포인트 및 빈 등록에 뛰어들 수 있습니다.

- Spring Framework 5.0에서는 다음과 같이 웹 기능 API를위한 깔끔하고 관용적 인 Kotlin 코드를 작성할 수 있습니다.

```
{
( "/ movie"  및  수락 ( TEXT_HTML )). nest {
GET ( "/" , movieHandler :: findAllView )
GET ( "/ {card}" , movieHandler :: findOneView )
}
( "/ api / movie"  및  수락 ( APPLICATION_JSON )). nest {
GET ( "/" , movieApiHandler :: findAll )
GET ( "/ {id}" , movieApiHandler :: findOne )
}
}
```
빈 등록의 경우 XML 또는 `@Configuration` 및 대신 `@BeanKotlin`을 사용하여 다음과 같이 Spring Bean을 등록 할 수 있습니다.

```
val  context  =  GenericApplicationContext {
registerBean ()
registerBean { Cinema ( it . getBean ())}
}
```

## 반응 형 프로그래밍 모델

![](https://blog.kakaocdn.net/dn/bizkcj/btqwFAP9IfT/PrvFnmR7XJf2oKKkc56mlK/img.png)
![](https://dpzbhybb2pdcj.cloudfront.net/walls7/Figures/11fig01_alt.jpg)
- 이번 Spring 릴리스의 흥미로운 기능은 새로운 반응 스택 웹 프레임 워크입니다. 완전 반응적이고 비 차단적인이 스택은 적은 수의 스레드로 확장 할 수있는 이벤트 루프 스타일 처리에 적합합니다.

- Reactive Streams 는 Netflix, Pivotal, Typesafe, Red Hat, Oracle, Twitter 및 Spray.io의 엔지니어가 개발 한 API 사양입니다. 이것은 JPA가 API이고 Hibernate가 구현 인 Hibernate 용 JPA처럼 구현할 반응 형 프로그래밍 구현을위한 공통 API를 제공합니다.

- Reactive Streams API는 공식적으로 Java 9의 일부입니다. Java 8에서는 Reactive Streams API 사양에 대한 종속성을 포함해야합니다.

- Spring Framework 5.0의 스트리밍 지원 은 Reactive Streams API 사양을 구현하는 Project Reactor를 기반으로 합니다.

- Spring Framework 5.0에는 반응 형 HTTP 및 WebSocket 클라이언트를 지원하는 새로운 spring-webflux 모듈이 있습니다. Spring Framework 5.0은 REST, HTML 및 WebSocket 스타일 상호 작용을 포함하는 서버에서 실행되는 반응 형 웹 애플리케이션에 대한 지원도 제공합니다.

- spring-webflux의 서버 측에는 두 가지 프로그래밍 모델이 있습니다.
  - @Controller Spring MVC의 주석 기반 및 기타 주석.
  - Java 8 람다를 사용한 기능적 스타일 라우팅 및 처리.

Spring 5.0에서 REST 엔드 포인트의 WebClient 구현은 다음과 같습니다.

```
WebClient  webClient  =  WebClient . 생성 ();
모노  사람  =  webClient . get ()
. uri ( "http : // localhost : 8080 / movie / 42" )
. 수락 ( MediaType . APPLICATION_JSON )
. 교환 ()
. 그런 다음 ( 응답  ->  응답 . bodyToMono ( Movie . class ));
```
새로운 WebFlux 모듈은 우리에게 몇 가지 흥미로운 새로운 기능을 제공하지만, 전통적인 Spring MVC는 여전히 Spring Framework 5.0에서 완벽하게 지원됩니다.

### 테스트 개선
- Spring Framework 5.0은 JUnit 5 에서 테스트 및 확장을 작성하기 위해 JUnit 5 Jupiter 를 완벽하게 지원합니다 . 프로그래밍 및 확장 모델을 제공하는 것 외에도 Jupiter 하위 프로젝트는 Spring에서 Jupiter 기반 테스트를 실행하기위한 테스트 엔진을 제공합니다.

JUnit 5 개선사항 참고 : https://javacan.tistory.com/entry/JUnit-5-Intro

- 또한 Spring Framework 5는 Spring TestContext Framework에서 병렬 테스트 실행을 지원합니다.

- 반응 형 프로그래밍 모델의 경우 spring-test는 이제 Spring WebFlux에 대한 테스트 지원을 통합하기위한 WebTestClient를 포함합니다. MockMvc와 유사한 새로운 WebTestClient에는 실행중인 서버가 필요하지 않습니다. 모의 요청 및 응답을 사용하여 WebTestClient는 WebFlux 서버 인프라에 직접 바인딩 할 수 있습니다.

- 물론 Spring Framework 5.0은 여전히 ​​우리의 오랜 친구 인 JUnit 4도 지원합니다! 글을 쓰는 시점에서 JUnit 5는 곧 출시 될 예정입니다. JUnit 4에 대한 지원은 향후 한동안 Spring Framework에서 지원 될 것입니다.

### 라이브러리 지원
Spring Framework 5.0은 이제 다음과 같은 업그레이드 된 라이브러리 버전을 지원합니다.

- Jackson 2.6 이상
- EhCache 2.10+ / 3.0 GA
- 최대 절전 모드 5.0 이상
- JDBC 4.0 이상
- XmlUnit 2.x 이상
- OkHttp 3.x 이상
- Netty 4.1 이상


### 중단 된 지원
API 수준에서 Spring Framework 5.0은 다음 패키지에 대한 지원을 중단했습니다.

- beans.factory.access 
- jdbc.support.nativejdbc 
- mock.staticmock spring-aspects 모듈의.
- web.view.tiles2M. 이제 Tiles 3이 최소 요구 사항입니다.
- orm.hibernate3 및   orm.hibernate4. 이제 Hibernate 5가 지원되는 프레임 워크입니다.
- Spring Framework 5.0은 다음 라이브러리에 대한 지원도 중단했습니다.

- 포틀릿.
- 속도.
- JasperReports.
- XMLBeans.
- JDO.
- 구아바.
이전 패키지를 사용하는 경우 Spring Framework 4.3.x를 유지하는 것이 좋습니다.

### 요약
Spring Framework 5.0의 하이라이트는 분명 리 액티브 프로그래밍이며 이는 중요한 패러다임 전환입니다. Spring Framework 5.0을 리 액티브 프로그램의 초석 릴리스로 볼 수 있습니다. 나머지 2017 년과 그 이후에는 하위 프로젝트가 반응 기능을 구현하는 것을 볼 수 있습니다. SpringData, Spring Security, Spring Integration 등의 향후 릴리스에 추가 된 반응 형 프로그래밍 기능을 볼 수 있습니다.


# db lock 종류에 대해 설명하시오

## Lock이란?
- 데이터의 일관성을 보장하기 위한 방법입니다. 오라클과 같이 고가의 DBMS를 사용하는 이유가 데이터의 무결성과 일관성을 유지하는 능력이 뛰어나기 때문입니다.

## Lock의 종류는?
Lock은 상황에 따라서 크게 두가지로 나누어 집니다.
### Shared Lock(공유 Lock 또는 Read Lock)
- 보통 데이터를 읽을 때 사용합니다. 원하는 데이터에 lock을 걸었지만 다른 세션에서 읽을 수 있습니다. 
- 공유Lock을 설정한 경우 추가로 공유Lock을 설정할 수 있지만, 배타적 Lock은 설정할 수 없습니다. 즉, 내가 보고 있는 데이터는 다른 사용자가 볼 수 있지만, 변경할 수는 없습니다.

### Exclusive Lock(배타적 Lock 또는 Write lock)
- 보통 데이터를 변경할 때 사용합니다. 이름에서 느껴지는 것 처럼 해당 Lock이 해제되기 전까지는, 다른 공유Lock, 배타적Lock을 설정할 수 없습니다. 즉, 읽기 기와 쓰기가 불가능하다는 의미입니다.

## Blocking ?
경합으로 인한 상태인 블로킹에 대하여 알아봅니다.

### Blocking
블로킹은 Lock들의 경합(Race condition이라고도 합니다)이 발생하여 특정 세션이 작업을 진행하지 못하고 멈춰 선 상태를 의미합니다. 공유Lock과 배타적Lock 또는 배타적Lock과 배타적Lock끼리 블로킹이 발생할 수 있습니다. 이를 해결하는 방법은 Transaction commit 또는 rollback 뿐입니다.
경합이 발생할 때, 먼저 Lock을 설정한 트랜젝션을 기다려야하기 때문에, 이런 현상이 반복되면 빠른 서비스를 제공할 수 없습니다.

### 해결방안
SQL 문장에 가장 빠르게 실행되도록 리펙토링하는 것이 가장 기본이며 효과적인 방법입니다.
트랜젝션을 가능한 짧게 정의하면 경합을 줄일 수 있습니다.
동일한 데이터를 동시에 변경하는 작업을 하지 않도록 설계하는 것이 좋습니다. 또한 트랜젝션이 활발한 주간에는 대용량 갱신 작업을 수행하면 안됩니다.
대용량작업이 불가피할 경우, 작업단위를 쪼개거나 lock_timeout을 설정하여 해당 Lock의 최대시간을 설정할 수 있습니다.
```
set lock_timeout 3000
```

## Dead Lock이란?
- deadlock은 트랜젝션간의 교착상태를 의미합니다. 두개의 트랜젝션간에 각각의 트랜젝션이 가지고 있는 리소스의 Lock을 획득하려고 할 때 발생합니다.
![](https://miro.medium.com/max/864/1*RBAssm3L_5uDG2S-4nTWKg.png)
- 가장 흔히 떠올릴 수 있는 deadlock 상황입니다. 1번 트랜젝션에서 2번 리소스의 잠금을 획득, 2번 트랜젝션에서는 1번 리소스의 잠금을 획득한 상태입니다. 이때, 동시에 상대방의 데이터를 엑세스하려고 할때 기존의 Lock이 해제될 때까지 기다리게 되는 상황입니다.

# rest, restful api에 대해서 설명해보시오.
# context switching에 대해서 설명해보시오
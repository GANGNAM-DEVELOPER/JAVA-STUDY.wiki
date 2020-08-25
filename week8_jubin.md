# 자바 8 특징

**Lambda expression**

- 함수 처리 능력

**Method references**

- 함수를 직접 호출하지 않고 이름으로 함수를 참조. 파라미터로 함수를 사용

**Default method**

- interface 는 기본적인 method 의 구현체를 가질 수 있다.

**New tools**

- 종속성을 찾기 위해 jdeps 처럼 새로운 Complier tools 과 utility 가 추가된다.

**Stream API**

- 파이프 라인 처리를 용이하게하는 새로운 스트림 API.

**Date Time API**

- 향상된 날짜, 시간 API

**Optional**

- 적절하게 Null 값을 처리하기 위한 최고의 방법에 중점을 둔다.

**NaShorn, Javascript Engine**

- Javascript code 를 실행하기 위한 Java 기반 엔진

---

1. 람다
2. Method reference
3. Stream API
4. Optional

---

참고 : [https://jamcode.tistory.com/63](https://jamcode.tistory.com/63)

1. **람다와 인터페이스**

    람다 : java 에서 함수형 프로그래밍을 구현하는 방식

    클래스 생성하지 않고 함수 호출만으로 기능 수행 (내부 익명객체가 생성된다고 합니다)

    함수형 프로그래밍이란 ? 

    : 순수 함수로 구현하고 호출, 매개변수만 이용하는 함수로 외부와 사이드 이펙트가 없음

    : 병렬 처리 등 안정적인 확장성 있는 프로그래밍 방식

    ```java
    str -> { System.out.println(str); }
    str -> System.out.println(str);
    x, y -> return x+y; // 안됨
    x, y -> x+y; // 됨

    int max = (x, y) -> (x>=y)? x : y;

    ```

    함수형 인터페이스: 한 개의 추상메서드를 갖는 인터페이스 ( default method 가능)

    ```java
    package lambda;

    interface PrintLambda{
        void printMethod(String str);

    }

    public class labmdaPractice {
        public static void main(String[] args){
            PrintLambda test1 = t -> System.out.println(t); //구현부
    				test1.printMethod("print1");
    				
    				print2(test1); //구현 부 넘겨줌
    				
    				PrintLambda test3 = print3();
    				test3.printMethod("print"); 

        }
    		
    		public static void print2(PrintLambeda test2){
    			test2.printMethod("print2");
    		}

    		public static PrintLambda print3(){
    			return s -> System.out.println( s +"3!!");
    		}
    }
    ```

2. **Method reference** 

참고: [https://imcts.github.io/java-method-reference/](https://imcts.github.io/java-method-reference/)

메서드 이름으로 넘겨주는방법

클래스::인스턴스메소드 

`첫 번째 형태에서는 첫번째 파라미터가 메소드의 수신자가 되고, 나머지 파라미터는 해당 메소드로 전달 됩니다.`

ex) String::compareToIgnoreCase는 (x, y) -> x.compareToIgnoreCase(y) 와 같습니다.

클래스::정적메소드

`두 번째 형태에서는 모든 파라미터가 정적 메소드로 전달됩니다.`

ex) Object::isNull은 x -> Object.isNull(x) 와 같습니다.

객체::인스턴스메소드

`세 번째 형태에서는 주어진 객체에서 메소드가 호출되며 파라미터는 인스턴스 메소드로 전달 됩니다.`

ex) System.out::println은 x -> System.out.println(x)와 동일합니다.

 **3. 스트림 API**

- 자료 대상과 관게없이 동일한 연산 수행
- 한번 생성하고 가용한 스트림 사용 불가
- 일관성 있는 처리 가능, 배열, 컬렉션에 동일한 연산이 수행됨
- 기존 자료를 변경하지 않는다
- 중간연산/ 최종연산으로 구분됨
- 최종연산이 수행되어야 모든 연산 적용
    - 중간연산?
        - filter(), map()

    스트림생성 → 중간연산 → 최종연산

    ```java
    sList.stream().filter(s->s.length() >= 5).forEach(s->System.out.println(s));
    // 
    customerList.stream().map( c -> c.getName() ).forEach(s->System.out.println(s));
    ```

- 자료를 소모하면서 사용함. 최종연산 후 재사용 불가

```java
Stream<String> stream = sList.stream();
stream.forEach(s->System.out.print(s+" "));

stream.filter() -> 재사용 불가
```

- 최종연산
    - forEach
    - count
    - sum()
    - reduce()연산 : 직접 연산 지정 가능

        ```java
        Arrays.stream(arr).reduce(0, (a,b) -> a+b));
        0 : 초기값
        a,b : 전달요소
        a+b : 수행요소
        ```

**4.  옵셔널:**

[https://www.tutorialspoint.com/java8/java8_optional_class.htm](https://www.tutorialspoint.com/java8/java8_optional_class.htm)

**optional : [http://homoefficio.github.io/2019/10/03/Java-Optional-바르게-쓰기/](http://homoefficio.github.io/2019/10/03/Java-Optional-%EB%B0%94%EB%A5%B4%EA%B2%8C-%EC%93%B0%EA%B8%B0/)**

: isPresent()-get() 대신 orElse() , orElseGet() , orElseThrow() 쓰기

```java
Optional<String> test = ...;
return test.orElse(null);

if(test.isPresent()){
// ㄴㄴ
}
```

: optional객체.OrElse(methodA)  -- methodA는 옵셔널이 뭐던 무조건 실행된다 

: optional객체.OrElseGet(Supplier) — supplier 는 객체에 값이 없을 때만 실행된다.

```java

test.orElse(Collections.emptyList()); 
test.orElseGet(supplier);
```

: 단순 값 확인이라면 Optional 보다는 비교 로직이 낫다 

```java
return status != null ? status: READY;
return status != null ? status : Collections.emptyList();
```

:JPA 에서는 비어있는 컬렉션으로 반환해주므로 쓸 필요가 없다.

: 필드로 쓰는 것을 지양한다

: 메서드 인자로 쓰는 것을 지양한다

: ofNull() 과 ofNullable()차이 

: 1. 널인걸 확신할 때, 2. 널 일수도 있을 때

:Optional<Integer> 대신 OptionalInt 사용

---

# 자바 스트링, 스트링빌더, 스트링버퍼 차이

 ![image](https://user-images.githubusercontent.com/39327027/91149785-7bb4a100-e6f6-11ea-9751-0038f7d2883d.png)

- concat 이나 + 쓰면 다른 주소값 가리키게 됨

```java
String test1 = new String("hi");
String test2 = new String("ㅎㅇ");

System.out.println(System.identityCode((test1));

test1 = test1.concat(test2); //or test1 = test1 += test2;

System.out.println(System.identityCode((test1)); //다름

```

문자열 추가, 수정, 삭제 시 힙에 GC가 관리해야될 임시 가비지가 생성 돼 힙메모리 부족을 야기함

## 구조

- String

```java
final byte[] value;
```

- StringBuilder / StringBuffer

    ```java
    byte[] value
    ```

### StringBuilder  VS  StringBuffer

- String Builder:

    동기화 지원 안함

- String Buffer:

    동기화 지원, thread safe

String: 문자열 연산이 적고 멀티쓰레드일 경우

StringBuilder : 문자열 연산이 많고 단일쓰레드일 경우

StringBuffer : 문자열 연산이 많고 멀티쓰레드 환경일 경우 (synchronized 키워드 사용 가능)

StringBuffer -> String  : toString() 이용
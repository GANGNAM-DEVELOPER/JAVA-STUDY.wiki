# 자바 8 특징

1. 람다
2. Method reference
3. Stream API
4. Optional

---

참고 : [https://jamcode.tistory.com/63](https://jamcode.tistory.com/63)

1. 람다와 인터페이스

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

    함수형 인터페이스: 한 개의 추상메서드를 갖는 인터페이스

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

2. Method reference

참고: [https://imcts.github.io/java-method-reference/](https://imcts.github.io/java-method-reference/)

메서드 자체를 넘겨주는 방법

클래스::인스턴스메소드 

String::compareToIgnoreCase는 (x, y) -> x.compareToIgnoreCase(y)

클래스::정적메소드

 Object::isNull은 x -> Object.isNull(x)

객체::인스턴스메소드

 System.out::println은 x -> System.out.println(x)

 3. 스트림 API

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

stream-> 재사용 불가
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

1. 옵셔널:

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

    :Optional<int> 대신 OptionalInt 사용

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

StringBuffer <-> String  : toString() 이용
# 람다 & 클로저란 무엇인가?

## 람다

익명 클래스를 더 간략하게 사용할 수 있도록 하여 함수형 프로그래밍을 할수 있도록 도와주는 기능이다. 

## 클로저

closure란 다른 함수의 scope 변수에 접근할 수 있는 함수를 의미한다. 

특이한 점은 외부 함수가 종료 되더라도 이 값이 유지 된다. 대신 외부의 변수는 변하지 않는 final 변수이어야 한다. 자바 7까지는 명시적으로 final을 붙여 주었지만 자바 8부터는 final을 붙이지 않아도 변경되지만 않는다면 경고 문구를 보내주지 않는다. 

```java
private String someVariable = "9000";

public void anonymousClosure() {
  String someVariable = "1000";
  Function<String, Integer> function = new Function<String, Integer>() {
    @Override
    public Integer apply(String s) {
      return Integer.parseInt(ClosureExample.this.someVariable);
    }
  };
}
public void lambdaClosure() {
  String someVariable = "1000";
  Function<String,Integer> function = i -> Integer.parseInt(this.someVariable);
}
```

람다의 경우에는 호출한 클래스에 접근이 가능하지만 익명 클래스는 익명 클래스내에서만 접근이 가능하다. 이게 anonymous 클래스와 lambda의 차이점이라고 할 수 있겠다.

```java
public void anonymousClosure() {
  Function<String, Integer> function = new Function<String, Integer>() {
    @Override
    public Integer apply(String s) {
      System.out.println(toString("toString")); // 컴파일 에러!!!!
      return null;
    }
  };
}
public void lambdaClosure() {
  Function<String,Integer> function = i -> {
    System.out.println(toString("toString"));
    return null;
  };
}

public String toString(String str){
  return str;
}
```
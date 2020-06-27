## Java8의 heap 메모리 구조를 설명해주세요 그리고 힙영역과 스택영역에 대해서 설명하시오
## 자바8에서 소개된 람다식과 메소드 레퍼런스를 설명하라.
## checked-exception VS unchecked-exception 차이점을 설명해보세요.
![](http://www.nextree.co.kr/content/images/2016/09/Exception-Class.png)
**예외 클래스의 구조**

- 모든 예외클래스는 `Throwable` 클래스를 상속받고 있으며, Throwable은 최상위 클래스 `Object`의 자식 클래스이다. <br>

`Throwable`을 상속받는 클래스는 `Error`와 `Exception`이 있다. 
- Error는 **시스템 레벨의 심각한 수준의 에러**이기 때문에 시스템에 변화를 주어 문제를 처리해야 하는 경우가 일반적이다. 
- 반면 Exception은 개발자가 로직을 추가하여 처리할 수 있다. <br>

- Exception은 수많은 자식클래스를 가지고 있다. 그 중 `RuntimeException`을 주목해야 한다.
- RuntimeException은 `CheckedException`과 `UncheckedException`을 구분하는 기준이다.
- Exception의 자식 클래스 중 **RuntimeException을 제외한 모든 클래스는 CheckedException**이며, 
- RuntimeException과 그의 자식 클래스들을 Unchecked Exception이라 부른다. <br> 

`CheckedException`과 `UncheckedException`에 대해 더 자세히 살펴보자. <br>

![](https://img1.daumcdn.net/thumb/R720x0.q80/?scode=mtistory2&fname=http%3A%2F%2Fcfile7.uf.tistory.com%2Fimage%2F2775144B54D9DA7132856D)
- Checked Exception과 Unchecked Exception의 가장 명확한 구분 기준은 `‘꼭 처리를 해야 하느냐’`이다. <br>

- `Checked Exception`이 발생할 가능성이 있는 메소드라면 **반드시 로직을 try/catch로 감싸거나 throw로 던져서 처리해야 한다.**  <br>

- 반면에 `Unchecked Exception`은 **명시적인 예외처리를 하지 않아도 된다**. 이 예외는 피할 수 있지만 개발자가 부주의해서 발생하는 경우가 대부분이고, 미리 예측하지 못했던 상황에서 발생하는 예외가 아니기 때문에 굳이 로직으로 처리를 할 필요가 없도록 만들어져 있다. <br>

- 또한 예외를 확인할 수 있는 시점에서도 구분할 수 있다. 일반적으로 **컴파일 단계**에서 명확하게 Exception 체크가 가능한 것을 `Checked Exception`이라 하며, **실행과정 중 어떠한 특정 논리에 의해 발견되는 Exception**을 `Unchecked Exception`이라 한다.  <br>

- 따라서 **컴파일 단계에서 확인할 수 없는 예외**라 하여 `Unchecked Exception`이며, 실행과정 중 발견된다 하여서 `Runtime Exception`이라 하는 것이다. <br>

- 또한 **Checked Exception / Unchecked Exception** 예외발생시 **트랜잭션의 roll-back 여부도 다르다.** <br>

- 기본적으로 `Checked Exception`은 예외가 발생하면 **트랜잭션을 roll-back하지 않고 예외를 던져준다.** 
- 하지만 `Unchecked Exception`은 예외 발생 시 **트랜잭션을 roll-back한다**는 점에서 차이가 있다. <br> 

- 트랜잭션의 전파방식 즉, 어떻게 묶어놓느냐에 따라서 `Checked Exception`이냐 `Unchecked Exception`이냐의 영향도가 크다. <br>
roll-back이 되는 범위가 달라지기 때문에 개발자가 이를 인지하지 못하면, 실행결과가 맞지 않거나 예상치 못한 예외가 발생할 수 있다. <br>

그러므로 이를 인지하고 트랜잭션을 적용시킬 때 전파방식(propagation behavior)과 롤백규칙 등을 적절히 사용하면 더욱 효율적인 애플리케이션을 구현할 수 있을 것이다. <br>


## @Service, @Component의 차이는 무엇인가?
## 스프링 MVC 웹 요청 처리과정을 설명하시오
## @EnableWebMvc 는 어디에 필요한지 설명하시오

## heap dump를 튜닝하는 방법에 대해 설명해보세요.
## 레디스 캐시를 어떻게 사용해야하나?
## SSL 핸드쉐이킹 과정은?
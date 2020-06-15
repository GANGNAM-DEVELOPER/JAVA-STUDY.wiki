# 자바

## JVM,JDK,JRE란 무엇인가?
- JDK는 Java Development Kit의 약자
	- JDK는 JRE뿐 아니라 개발에 필요한 프로그램들도 포함되어 있다.
    - 컴파일러, 실행파일을 실행하는 프로그램등이 포함
- JRE는 Java Runtime Environment의 약자
	- JVM을 설치할 때 선택하는 도구
    - 자바 실행에 관련된 파일들도 함께 구성
- Java 11부터는 JDK에 JRE가 포함되어 있음
## 자바 메모리 영역에 대해 설명하시오

![](https://images.velog.io/images/pa324/post/67b7c033-b926-4989-a873-c4244e90f405/image.png)
- 자바의 메모리 영역은 JVM이 실행되면서 OS로부터 메모리를 할당받는다.
- Runtime Data Area가 자바 프로그램의 메모리 영역이다.
- Class(Method)
	- 클래스 멤버 변수의 이름, 데이터 타입, 접근 제어자 정보같은 필드 정보와 메소드의 이름
- Stack	
	- 스레드별로 별도 생성
    - 지역변수, 파라미터, 리턴 값, 연산에 사용되는 임시 값등이 생성되는 영역
- Heap
	- new 키워드로 생성된 객체와 배열이 생성되는 영역
- Native Method
	- java가 아닌 네이티브 코드가 들어가는 영역
- PC Register
	- 스레드가 생성될 때마다 생성되는 영역
    - 현재 스레드가 실행되는 부분의 주소와 명령을 저장
   
- Java8 부터 힙영역에 변화가 생김
	- PERMEN GEN을 없애고 METASPACE라는 공간이 생김
    - Permen Gen 영역에는 클래스,메소드의 메타정보, static 등이 저장
    - static object를 생성하는경우 객체의 모든 부분이 PermGen에 저장되기 때문에 OOM 발생
    - Java8 에서는 Metaspace를 도입해서 Static Object 및 상수화된 String Object를 heap 영역으로 옮겨서 최대한 GC 될 수 있도록 설정
    
    ![](https://images.velog.io/images/pa324/post/82ff9a5e-d3a9-439f-ae4d-0f7933ca4864/image.png)


## 가비지 컬렉터 작동 원리를 설명하시오

### minor GC : Heap 영역의 young generation

young generation은 eden 영역과 survivor영역으로 구분 한다. 새로운 객체 대부분은 eden 영역에 올라가고 더이상 사용하지 않는 객체는 GC당하고 살아 남는 객체는 survivor로 이동시킨다. 
이때, survivor 영역이 꽉 차면 그중 살아남은 객체는 다른 survivor로이동 시킨다. 이 과정을 반복하면서 살아남은 객체는 old generation으로 이동한다.


![](https://images.velog.io/images/pa324/post/01130407-9be2-45fc-bfd4-90c23269e6fd/image.png)


### major GC : Heap 영역의 old generation

#### Serial GC

- 적은 메모리와 CPU코어가 적을때 사용
- Old 영역에서 살아 있는 객체를 식별(Mark)
- heap 앞 부분부터 확인하여 살아있는 것만 남긴다(Sweep)
- 각 객체들이 연속되게 쌓이도록 힙의 가장 앞부분부터 채워서 객체가 존재하는 부분과 존재하지 않는 부분으로 구분한다(Compaction)


![](https://images.velog.io/images/pa324/post/c4b72c43-d85b-4bf0-a1d2-b49b06d453c8/image.png)

#### Parallel GC

- Serial GC와 같은 방식이지만 GC를 처리하는 스레드가 여러개이다.
- 메모리와 CPU 코어가 많을때 유리하다.


![](https://images.velog.io/images/pa324/post/10a31a24-8886-4a5b-bf15-186ed8f190e0/image.png)


#### Concurrent Mark & Sweep GC (CMS)

- mark 단계에서는 살아 있는 객체만 찾는 것으로 끝낸다.
- concurrent mark 단계에서는 방금 살아있다고 확인한 객체에서 참조하고 있는 객체들을 따라가면서 확인(`스레드가 실행 중인 상태에서 동시에 진행`)
- remark 단계에서는 concurrent mark단계에서 새로 추가되거나 참조가 끊긴 객체를 확인
- concurrent sweep 단계에서는 더 이상 사용하지 않는 객체를 정리하는 작업(`스레드가 실행 중인 상태에서 동시에 진행`)
- JVM이 멈추는 시간이 매우 짧다.
- 응답 속도가 매우 중요할때 사용
- CPU 코어와 메모리 사용량이 높다.
- compaction 단계가 없음


![](https://images.velog.io/images/pa324/post/4ec71d75-4ee4-4a88-9667-9c006f632b02/image.png)

#### G1(Garbage First) GC

- initial mark
- root region scan
- concurrent mark
- remark
- cleanup
- copy




![](https://images.velog.io/images/pa324/post/cfd76ea2-7df2-45b2-b1f8-43abe0bd8057/image.png)



https://d2.naver.com/helloworld/1329
https://mirinae312.github.io/develop/2018/06/04/jvm_gc.html

---

# 스프링
## 스프링 부트와 스프링의 차이

### 스프링

![](https://images.velog.io/images/pa324/post/e65ae2d4-457a-4f7d-ae06-8e57e8476700/image.png)

![](https://images.velog.io/images/pa324/post/2a8be99e-ac12-4b21-bbb6-efc831e7fcfb/image.png)


- 스프링 프레임 워크는 자바 플랫폼을 이용해서 웹애플리케이션을 개발하는데 필요한 `하부 구조`를 제공하는 프레임워크이다.
- 개발자는 애플리케이션 개발에 집중
- 핵심은 엔터프라이즈 서비스 기능을 `POJO`에게 제공 
   - POJO 는 Plain Old Java Oeject의 약자로 환경과 기술에 종속되지 않고 필요에 따라 재활용될 수 있는 방식으로 설계된 객체
- Spring JDBC, Spring MVC, Spring Security, Spring AOP, Spring ORM 프로젝트와 Dependency Injection, IoC를 제공한다.
- `리액티브 스택`
    - 스프링 WebFlux
    - 멀티코어, 차세대 프로세서를 활용하여 동시에 많은 요청을 처리하기 위해 만들어진 논블로킹 I/O 
- `서블릿 스택`
  - 스프링 MVC
  - 서블릿 API를 기반으로 스레드당 하나의 요청을 처리하는 모델로 동기 블로킹 I/O 방식이다.
  
  
### 스프링 부트

- 스프링 프레임워크를 사용할때 많은 설정이 필요하다. 스프링 부트 프로젝트는 스프링을 이용해서 웹애플리케이션을 개발하는데 필요한 기본 설정을 자동화한 프로젝트이다.



## 스프링의 특징에 대해서 사용 사례를 빗대어 설명하시오


- AOP
  - 인증 처리 혹은 공통 로그 수집과 같은 횡단 관심사를 AOP를 통해서 구현
- DI  
  - 객체간의 의존관계를 Dependency Injection을 통해서 수행한다.
    
- PSA
  - Spring Data JPA를 사용하면 데이터베이스 벤더에 종속되지 않게 코드를 작성할 수 있다. DB를 교체해도 코드 변화는 없다. 

## 스프링의 서비스 추상화란 무엇인지 설명하시오



![](https://images.velog.io/images/pa324/post/762d064e-380e-4e9c-84fa-2855225c396c/image.png)


- PSA(Portable Service Abstraction)
- 환경과 구현 기술의 변경과 무관하게 일관된 방식으로 기술을 다룰 수 있게 지원
- 엔터프라이즈 애플리케이션에 사용되는 다양한 기술의 서비스 추상화 제공
	- 트랜잭션,캐시,메일,메시징
- POJO기반 순수 객체(비즈니스 오브젝트)는 스프링이 제공하는 서비스 추상화(캐시매니저)로 캐시를 제어
- 구현기술이 변경되더라도 비즈니스 오브젝트에는 영향 주지 않는다.

---

# 아키텍처
## 객체지향과 절차지향의 차이를 설명하시오

- 객체지향 설계기법은 객체들간에 메시지를 주고받으면서 협력을 통해 설계를 한다.
- 절차지향 기법은 프로그램의 실행 절차에 초점을 맞춰서 설계한다.

## SOLID 원칙에 대해 아는대로 설명하시오
- SRP(Single Responsibility Principle) : 한 클래스는 단 한가지 역할을 가져야 한다.
- OCP(Open-Closed Principle) : 동작하고 있던 코드를 변경하는 것이 아니라 새로운 코드를 덧붙여서 확장한다.
- LSP(Liskob Subsitution Principle) : 자식 타입은 부모타입으로 치환가능
- ISP(Interface Segregation Principle) : 클라이언트가 자신이 사용하지 않는 메서드에 의존하지 않아야 한다.
- DIP(Dependency Inversion Principle) : 추상화에 의존하자.


## 캡슐화에 대해 설명하시오

- 캡슐화는 변할 수 있는 어떤 것이라도 감추는 것이다.
- 내부 구현의 변경으로 인해 외부의 객체가 영향을 받으면 안된다.
- 설계에서 변하는것이 무엇인지 고려하고 변하는 개념을 캡슐화 해야한다.

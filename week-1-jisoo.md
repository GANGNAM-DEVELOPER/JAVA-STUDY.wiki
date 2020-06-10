# JAVA

## JDK, JRE, JVM이란
JVM은 CPU나 운영체제의 종류와 무관하게 실행 가능하다.

JVM은 아래와 같이 주요한 기능들을 제공한다.
- `Loads code` : 작성된 코드를 로드 (읽기)
- `Verifies code` : 코드 검증 및 확인 (문법 검증, 정상적으로 동작하는지 확인)
- `Executes code` : 코드 실행 (실제 머신에서 코드를 실행해 프로그램을 구동)
- `Provides Runtime Environment` : 런타임 환경 제공 (어떠한 장비에서건 구동이 되기 위해 기본 베이스 환경 구축)

**JRE** : Java Runtime Environment. 자바 실행 환경을 의미한다.
JVM을 동작시키는데 필요한 각종 자바 클래스 라이브러리들을 담고 있다.

**JDK** : Java Development Kit = 자바 개발 키트 (JRE + 개발툴)
JRE와 javac 등의 **컴파일러, 디버거** 등을 포함하는 프로그램이다.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d9c08f8c-c8f0-473d-921e-d9fe45a62065/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200610%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200610T044704Z&X-Amz-Expires=86400&X-Amz-Signature=7c66c05f3158c4138f70e274e08b8f963c0595471617da4c668da7842d696f66&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

JVM과 JRE, JDK의 포함관계를 나타낸 가장 간단하고 이해가 쉬운 그림이다.

`JVM`를 사용하기 위한 라이브러리가 `JRE`이며, 일반적인 자바 프로그램을 실행하기 위해 사용되는것이 `JRE`이다.

`JDK`는 `JRE`를 포함하고 있으며, **컴파일러와 디버거**등이 포함된 버전이다. 개발자라면 JDK를 설치해야한다.

[https://cryptosalamander.tistory.com/4](https://cryptosalamander.tistory.com/4)

## 자바의 메모리 영역에 대해 설명하시오
> **JVM(Java Virtual Machine)**

: 자바 가상 머신으로 **자바 바이트 코드를 실행할 수 있는 주체**다.

CPU나 운영체제(플랫폼)의 종류와 무관하게 실행이 가능하다.

즉, 운영체제 위에서 동작하는 프로세스로 자바 코드를 컴파일해서 얻은 `바이트 코드`를 해당 운영체제가 이해할 수 있는 `기계어`로 바꿔 실행시켜주는 역할을 한다.

JVM의 구성을 살펴보면 크게 4가지
`(Class Loader, Execution Engine, Garbage Collector, Runtime Data Area)`로 나뉜다.

### **1. Class Loader**

자바에서 소스를 작성하면 `Person.java` 처럼 `.java`파일이 생성된다.

.java 소스를 자바컴파일러가 **컴파일**하면 `Person.class` 같은 `.class`파일**(바이트코드)**이 생성된다.

이렇게 생성된 클래스파일들을 엮어서 JVM이 운영체제로부터 할당받은 메모리영역인 **Runtime Data Area**로 로드하는 역할 (자바 애플리케이션이 **실행중**일 때 이런 작업이 수행된다.)

### **2. Execution Engine**

Class Loader에 의해 메모리에 적재된 클래스(바이트 코드)들을 **기계어로 변경해 명령어 단위로 실행**하는 역할을 한다.

명령어를 하나 하나 실행하는 `인터프리터(Interpreter)`방식이 있고 `JIT(Just-In-Time) 컴파일러`를 이용하는 방식이 있다.

JIT 컴파일러는 적절한 시간에 전체 바이트 코드를 네이티브 코드로 변경해서 Execution Engine이 네이티브로 컴파일된 코드를 실행하는 것으로 성능을 높이는 방식이다.

### **3. Garbage Collector**

`Garbage Collector(GC)`는 **Heap 메모리 영역**에 생성(적재)된 객체들 중에 **참조되지 않는 객체들을 탐색 후 제거하는 역할을 한다.**

GC가 역할을 하는 시간은 정확히 언제인지를 알 수 없다. (참조가 없어지자마자 해제되는 것을 보장하지 않음)

또 다른 특징은 GC가 수행되는 동안 **GC를 수행하는 쓰레드가 아닌 다른 모든 쓰레드가 일시정지된다.**

특히 `Full GC`가 일어나서 수 초간 모든 쓰레드가 정지한다면 장애로 이어지는 치명적인 문제가 생길 수 있는 것이다.

### **4. Runtime Data Area**

JVM의 메모리 영역으로 자바 애플리케이션을 실행할 때 사용되는 데이터들을 저장하는 영역이다.

JVM이 운영체제 위에서 실행되면서 할당받는 메모리 영역이다. Class Loader에서 준비한 데이터들을 보관하는 저장소이다.

이 영역은 크게 `Method Area, Heap Area, Stack Area, PC Register, Native Method Stack`로 나눌 수 있다.

* 자바 런타임 메모리(Runtime Data area)구조
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/851e0040-d8eb-499f-b7aa-f92536402f9c/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200610%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200610T045724Z&X-Amz-Expires=86400&X-Amz-Signature=cb3a46e4d2cdedde0f412d085980551abac5a158d4d73107b1c38841fb85d44c&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

### **1. Method area (메소드 영역)**

JVM이 읽어들인 클래스와 인터페이스 대한 런타임 상수 풀, 멤버 변수(필드), 클래스 변수(Static 변수), `생성자`와 `메소드`를 저장하는 공간이다.

**Runtime Constant Pool**

- 메소드 영역에 포함되지만 독자적 중요성이 있다.
- 클래스 파일 constant_pool 테이블에 해당하는 영역이다.
- 클래스와 인터페이스 상수, 메소드와 필드에 대한 모든 레퍼런스를 저장한다.
- JVM은 런타임 상수 풀을 통해 해당 메소드나 필드의 실제 메모리 상 주소를 찾아 참조한다

**메소드 영역/런타임 상수 풀의 사용기간 및 스레드 공유 범위**

- JVM 시작시 생성
- 프로그램 종료 시까지
- 명시적으로 null 선언 시
- 구성 방식이나 GC 방법은 JVM 벤더마다 다를 수 있다.
- 모든 스레드에서 공유한다.

### **2. Heap area (힙 영역)**

- JVM이 관리하는 프로그램 상에서 데이터를 저장하기 위해 런타임 시 `동적으로 할당`하여 사용하는 영역이다.
- `New` 연산자로 생성된 객체 또는 **객체(인스턴스)와 배열**을 저장한다.
- 힙 영역에 생성된 객체와 배열은 **스택 영역의 변수나 다른 객체의 필드에서 참조**한다.
- 참조하는 변수나 필드가 없다면 의미 없는 객체가 되어 **GC의 대상**이 된다.
- 힙 영역의 사용기간 및 스레드 공유 범위
객체가 더 이상 사용되지 않거나 명시적으로 null 선언 시 GC(Garbage Collection) 대상
구성 방식이나 GC 방법은 JVM 벤더마다 다를 수 있다.
모든 스레드에서 공유한다.

### **3. Stack area (스택 영역)**

**지역 변수, 파라미터, 리턴 값, 연산에 사용되는 임시 값**등이 생성되는 영역이다.

int a = 10; 이라는 소스를 작성했다면 정수값이 할당될 수 있는 메모리공간을 a라고 잡아두고 그 메모리 영역에 값이 10이 들어간다. 즉, 스택에 메모리에 이름이 a라고 붙여주고 값이 10인 메모리 공간을 만든다.

클래스 `Person p = new Person();` 이라는 소스를 작성했다면 Person p는 스택 영역에 생성되고 new로 생성된 Person 클래스의 인스턴스는 힙 영역에 생성된다.

그리고 스택영역에 생성된 p의 값으로 힙 영역의 주소값을 가지고 있다. 즉, 스택 영역에 생성된 p가 힙 영역에 생성된 객체를 가리키고(참조하고) 있는 것이다.

메소드를 호출할 때마다 개별적으로 스택이 생성된다.

- 각 **스레드마다 하나씩** 존재하며, 스레드가 시작될 때 할당된다.
- 메소드를 호출할 때마다 `프레임(Frame)`을 `추가(push)`하고 메소드가 종료되면 해당 프레임을 `제거(pop)`하는 동작을 수행한다.
- 선입후출(FILO, First In Last Out) 구조로 push와 pop 기능 사용
- 메소드 호출 시 생성되는 스레드 수행정보를 기록하는 Frame을 저장
- **메소드 정보, 지역변수, 매개변수, 연산 중 발생하는 임시 데이터 저장**
- **기본(원시)타입 변수는 스택 영역에 직접 값을 가진다.**
- **참조타임 변수는 힙 영역이나 메소드 영역의 객체 주소를 가진다.**

### **4. PC Register (PC 레지스터)**

Thread(쓰레드)가 생성될 때마다 생성되는 영역으로 Program Counter 
즉, **현재 쓰레드가 실행되는 부분의 주소와 명령**을 저장하고 있는 영역이다. (*CPU의 레지스터와 다름)

이것을 이용해서 쓰레드를 돌아가면서 수행할 수 있게 한다.

### **5. Native method stack**

자바 외 언어로 작성된 네이티브 코드를 위한 메모리 영역이다.

보통 C/C++등의 코드를 수행하기 위한 스택이다. (JNI)

쓰레드가 생성되었을 때 기준으로

1,2번인 메소드 영역과 힙 영역을 모든 쓰레드가 공유하고,

3,4,5번인 스택 영역과 PC 레지스터, Native method stack은 각각의 쓰레드마다 생성되고 공유되지 않는다.

## 가비지 컬렉터 작동 원리를 설명하시오

Heap area & Garbage Collector
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f81c7ce3-1193-413b-950b-07b4a7b3dd17/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200610%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200610T045906Z&X-Amz-Expires=86400&X-Amz-Signature=910447b41e4fbbffda0043f17b00ba867b3341ba17f90b29e751289e44a23051&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

힙 영역은 좀 더 살펴봐야하는데 그 이유는 **GC의 주요 대상**이기 때문이다.

(Stack영역과 Method영역도 GC의 대상이 된다)

- **Young Generation**: 이 영역은 자바 객체가 생성되자마자 저장되고, 생긴지 얼마 안되는 객체가 저장되는 공간이다. 시간이 지나 우선순위가 낮아지면 `Old` 영역으로 옮겨진다. 이 영역에서 객체가 사라질 때 `Minor GC`가 발생한다.
- **Old(Tenured) Generation**: Young Generation 영역에서 저장되었던 객체 중에 오래된 객체가 이동되어 저장되는 영역이다. 이 영역에서 객체가 사라질 때 `Major GC(Full GC)`가 발생한다.

힙 영역은 우선 5개의 영역**(eden, survivor1, survivor2, old, permanent)**으로 나뉜다.

-> JDK7까지는 permanent영역이 heap에 존재했습니다. JDK8부터는 permanent 영역은 사라지고 일부가 "meta space 영역"으로 변경되었습니다. (위의 그림 JDK7 기준입니다.) meta space 영역은 Native stack 영역에 포함되었습니다.

(survivor영역의 숫자는 의미없고 두 개로 나뉜다는 것이 중요하다)

힙 영역을 굳이 5개로 나눈 이유는 **효율적으로 GC가 일어나게 하기 위함**이다. 자세한 것은 GC가 일어나는 프로세스를 보면서 설명한다.

GC는 Minor GC와 Major GC로 나뉜다.

- **Minor GC : New 영역에서 일어나는 GC**

1. 최초에 객체가 생성되면 `Eden`영역에 생성된다.

2. `Eden`영역에 객체가 가득차게 되면 첫 번째 GC가 일어난다.

3. `survivor1` 영역에 **Eden영역의 메모리를 그대로 복사**한다. 그리고 survivor1 영역을 제외한 다른 영역의 객체를 제거한다.

4. Eden영역도 가득차고 survivor1영역도 가득차게된다면, Eden영역에 생성된 객체와 survivor1영역에 생성된 객체 중에 **참조되고 있는 객체가 있는지 검사**한다.

5. 참조 되고있지 않은 객체는 내버려두고 **참조되고 있는 객체만 survivor2영역에 복사**한다.

6. survivor2영역을 제외한 다른 영역의 객체들을 제거한다.

7. 위의 과정중에 **일정 횟수 이상 참조되고 있는 객체**들을 **survivor2에서 Old영역으로 이동**시킨다.

- 위 과정을 계속 반복, **survivor2영역까지 꽉차기 전에 계속해서 Old로 비움**

- **Major GC(Full GC) : Old 영역에서 일어나는 GC**

1. `Old` 영역에 있는 모든 객체들을 검사하며 참조되고 있는지 확인한다.

2. 참조되지 않은 객체들을 모아 한 번에 제거한다.

- **Minor GC보다 시간이 훨씬 많이 걸리고** **실행중에 GC를 제외한 모든 쓰레드가 중지**한다.

* Major GC(Full GC)가 일어나면,

Old영역에 있는 참조가 없는 객체들을 표시하고 그 해당 객체들을 모두 제거하게 된다.

그러면서 **Heap 메모리 영역에 중간중간 구멍(**제거되고 빈 메모리 공간)이 생기는데 이 부분을 없애기 위해 **재구성**을 하게 된다. (디스크 조각모음처럼 **조각난 메모리를 정리**함)

따라서 **메모리를 옮기고 있는데 다른 쓰레드가 메모리를 사용해버리면 안되기 때문에 모든 쓰레드가 정지하게 되는 것이다.**

# SPRING
## 스프링부트 와 스프링의 차이를 설명하시오
## 스프링의 특징에 대해서 사용 사례를 빗대어 설명하시오
## 스프링의 서비스 추상화란 무엇인지 설명하시오

# 아키텍처
## 객체지향과 절차지향에 차이에 대해 설명하시오
## SOLID 원칙에 대해 아는대로 설명하시오
## 캡슐화에 대해 설명하시오
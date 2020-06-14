## JVM의 정의
- Java Virtual Machine의 줄임말
- Java Byte Code(.class)를 각 OS에 맞게 해석하고, 해석된 코드의 실행 환경 구성 및 실행을 담당하는 가상 머신 (OS별 JVM 설치 필요)

## JVM을 왜 알아야 할까?
어떤 프로그램을 효율적으로 사용하려면 그 프로그램의 실행 환경 구성을 알아야 한다. 

JVM으로 구동되는 프로그램의 경우, JVM이 프로그램 실행 전반에 관한 환경 구성을 담당한다.

## JVM의 특징
- Java Byte Code(.class)는 기계어가 아니기 때문에 OS에서 바로 실행되지 않는다. JVM은 Java Byte Code를 각 OS에 맞게 해석 해주는 역할을 하여 JVM 상에서 실행되는 프로그래밍 언어에게 '운영체제에 독립적일 수 있다'는 장점을 선물한다.

- JVM에선 코드 실행과 메모리 제어를 위해, Java Byte Code(.class)를 OS에 맞게 기계어로 해석하는 단계가 필수적이다. 
따라서 타 언어(ex C, C++)의 실행환경에 비해 속도가 느리다. 하지만 JIT(Just In Time)컴파일러를 통해 속도 이슈를 극복했다.

## JVM Language (JVM에서 실행가능한 언어)
Scala 

Groovy 

Clojure 

Kotlin 

Ceylon 

Xtend 

Fantom 

X10 
## (Java 실행 과정에서 알아보는) JVM의 구체적인 역할
![](https://t1.daumcdn.net/cfile/tistory/99C4FB4E5D08E97938)

프로그래머가 .java 파일을 작성한다. 

그리고 java 컴파일러는 .java 파일을 .class 라는 Java Byte Code로 컴파일한다. 

이제부터 JVM이 작동된다.
***
### Class Loader
Class Loader(클래스 적재기)는 load, link, initialize 세 단계로 구성된 프로세스를 수행한다. 

Loading

 Java Byte Code를 Runtime Data Area 내의 Method Area로 적재

Linking 

 Java Byte Code가 자바 규칙을 따르는지 검증하고, 클래스에 정의된 

필드, 메소드, 인터페이스들을 나타내는 데이터 구조를 준비하며 

그 클래스가 참조하는 다른 클래스를 로딩한다.

Initialization 

 static block 의 초기화 및 static 데이터들을 할당한다.

Class Loader가 수행되는 방식은 두가지로 나뉜다. 



1. 로드타임 동적 로딩(load-time dynamic loading)



.class 파일들을 로드하는 시점(로드타임)에 필요한 클래스들을 로드한다.



2. 런타임 동적 로딩(run-time dynamic loading)



로드타임 동적 로딩이 끝난 후 프로그램이 실행되면서(런타임) 필요한 



클래스들을 로드한다.
### Execution Engine
Execution Engine(실행 엔진)은 Runtime Data Area의 Method Area에 적재된

Java Byte Code를 기계어로 컴파일한 후 실행시킨다. (컴파일 과정에서 JIT 컴파일러가 

사용된다.) 또한 메모리를 효율적으로 관리하기 위한 Garbage Collection을 수행한다.

## Runtime Data Area
![](https://t1.daumcdn.net/cfile/tistory/992EE9465D08E9B903)

Runtime Data Area는 JVM이 프로그램을 수행하기 위해 OS로부터 할당받는 메모리 

영역이다. WAS의 성능에 문제가 발생했을 때, 대부분 이 영역이 원인이 된다.

(Memory Leak 혹은 GC) Runtime Data Area는 5가지로 구분된다.

PC Register 

JVM stack 

 Native Method stack

 Heap

 Method Area

위 그림에서 볼 수 있다시피, 좌측 3개의 영역은 Thread별로 생성되고

우측 2개의 영역은 모든 Thread가 공유한다.

### PC Register (Thread별로 1개씩 존재)
Java의 PC Register는 CPU 내의 기억장치인 레지스터와는 다르게 작동한다.

(Register-Base가 아닌 Stack-base로 작동)

현재 수행 중인 JVM Instruction 의 주소를 가진다
### JVM stack (Thread별로 1개씩 존재)
Thread의 Method가 호출될 때 수행 정보(메소드 호출 주소, 매개 변수, 지역 변수, 

연산 스택)가 Frame 이라는 단위로 JVM stack에 저장된다.

그리고 Method 호출이 종료될 때 stack에서 제거된다.
### Native Method stack (Thread별로 1개씩 존재)
Java 외의 언어로 작성된 네이티브 코드들을 위한 stack 

(ex JNI를 통해 호출되는 C/C++ 등의 코드)
### Heap (모든 Thread가 공유)
인스턴스와 배열이 동적으로 생성되는 공간.

그리고 Garbage Collection의 대상이 되는 영역. 개발자는 객체를 제거하기

위해 별도의 코드를 작성할 필요가 없고 오히려 부작용만 낳을 가능성이 큼.

모든 Thread가 공유하기 때문에 동기화 문제가 발생할 수 있다.
### Method Area (모든 Thread가 공유)
Class Loader가 적재한 클래스(또는 인터페이스)에 대한 메타데이터 정보가 저장된다.

이 영역에 등록된 class만이 Heap에 생성될 수 있다.

사실 Method Area는 논리적으로 Heap에 포함된다.

더 구제적으로는 Heap의 PermGen이라는 영역에 속한 영역인데, Java 8 이후로는 

Metaspace라는 OS가 관리하는 영역으로 옮겨지게 된다.

Type Information

- Type(class or interface)의 전체 이름

- Type의 직계 하위 클래스 전체 이름

- Type의 class/interface 여부

- Type의 modifier (public / abstract / final)

- 연관된 interface 이름 리스트

Field Information

- Field Type

- Field Modifier

(public / private / protected / static / final / volatile / transient)

Method Information

- Constructor를 포함한 모든 Method의 메타 데이터를 저장

Runtime Constant Pool

- Type, Field, Method로의 모든 레퍼런스를 저장

- JVM은 이 영역을 통해 실제 메모리 상의 주소를 찾아 참조

Class Variable

- static 키워드로 선언된 변수를 저장

- 기본형이 아닌 static 변수는 레퍼런스 변수만 저장되고 

실제 인스턴스는 Heap에 저장됨

- 클래스를 사용하기 이전에 이 변수들은 미리 메모리를 할당받음
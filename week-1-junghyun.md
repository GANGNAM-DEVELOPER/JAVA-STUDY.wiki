![](https://t1.daumcdn.net/cfile/tistory/99342B425C11E80C15)
## JVM이란?
Java Virtual Machine의 약자로 Java, Kotlin 등의 Java기반 언어가 실행되는 기본적인 환경이다.

Machine이라서 물리적인 장치로 생각할 수 있지만 c로 개발된 소프트웨어이다.

## JRE란?
Java Runtime Environment의 약자로 Java를 실행할 수 있는 환경이다.
JVM과 자바 라이브러리를 포함하고 있다.
단순히 실행을 할 수 있는 환경이기 때문에, 개발을 하려면 아래 JDK가 필요하다.

## JDK란?
Java Development Kit의 약자로 Java 개발에 필요한 도구 모음이다.
JRE를 포함하고 있다.

# JVM 자세히 들여다보기
## JVM의 정의
- Java Virtual Machine 의 줄임말
- Java Byte Code(.class)를 각 OS에 맞게 해석하는 가상 머신 (OS별 JVM 설치 필요)
## JVM의 특징
- Java Byte Code(.class)는 기계어가 아니기 때문에 OS에서 바로 실행되지 않는다.

JVM은 Java Byte Code를 각 OS에 맞게 해석 해주는 역할을 하여 JVM 상에서 실행되는

프로그래밍 언어에게 '운영체제에 독립적일 수 있다'는 장점을 선물한다.
- JVM에선 코드 실행과 메모리 제어를 위해, Java Byte Code(.class)를 OS에 맞게 

기계어로 해석하는 단계가 필수적이다. 따라서 타 언어(ex C, C++)의 실행환경에 

비해 속도가 느리다. 하지만 JIT(Just In Time)컴파일러를 통해 어느정도 

속도 이슈를 극복했다.
- JVM Language (JVM에서 실행가능한 언어)

Scala, Groovy, Clojure, Kotlin, Ceylon, Xtend, Fantom, X10 

## (Java 실행 과정에서 알아보는) JVM의 구체적인 역할
![](https://t1.daumcdn.net/cfile/tistory/99C4FB4E5D08E97938)

프로그래머가 .java 파일을 작성한다. 그리고 java 컴파일러는 .java 파일을 .class 라는 

Java Byte Code로 컴파일한다. 이제부터 JVM이 작동된다. 아래 나오는 개념들은 모두 JVM 내의 구성요소이다.

Class Loader(클래스 적재기)는 load, link, initialize 세 단계로 구성된 프로세스를 수행한다.

- Loading

-> Java Byte Code를 Runtime Data Area 내의 Method Area로 적재

- Linking 

-> Java Byte Code가 자바 규칙을 따르는지 검증하고, 클래스에 정의된 필드, 메소드, 인터페이스들을 

나타내는 데이터 구조를 준비하며 그 클래스가 참조하는 다른 클래스를 로딩한다.

- Initialization 

-> static block 의 초기화 및 static 데이터들을 할당한다.
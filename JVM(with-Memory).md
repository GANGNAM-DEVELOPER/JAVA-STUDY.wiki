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

이제부터 JVM이 작동된다. 아래 나오는 개념들은 모두 JVM 내의 구성요소이다.
1주차
# JAVA
    * JVM, JDK, JRE란 무엇인가?
    JVM은 물리적인 형태가 아닌 소프트웨어로서 하나의 개념으로 존재합니다. 이것은 "VIRTUAL"을 뜻하는 것입니다. 그리고 JVM은 독자적으로 작동할 수                 있는 메커니즘과 구조를 가지고 있습니다. 이는 하나의 축약된 컴퓨터와 같은 의미에서 "MACHINE"이라는 단어가 조합된 것입니다. 
    JVM은 JAVA 프로그램과 OS의 사이의 중간 다리 역활이며 JAVA 프로그램이 OS에 독립적으로 실행 될 수 있게 해줍니다.
    Java Compiler를 통해 Java Source File을 ByteCode로 변환하여 JVM에 넘겨주면 JVM은 OS가 ByteCode를 이해할 수 있도록 해석 해줍니    
다. 

* 자바의 메모리 영역에 대해 설명하시오
Java 메모리 영역중 stack과 heap 영역의 초점에 맞추어서 설명한다. 

* 가비지 컬렉터 작동 원리를 설명하시오.
Serial GC

old 영역의 GC는 mark-sweep-compact이라는 알고리즘을 사용합니다. 
Old영역에 있는 참조가 없는 객체들을 표시(Mark) 하고 해당 객체들을 모두 제거(Sweep)합니다. 
그러면서 Heap 메모리 영역에 중간중간 빈 공간이 생기고 이 부분을 제거 하기 위해 각 객체들이 연속되게 쌓이도록 힙의 앞 부분부터 채워서 공간을 정리합니다.(Compact)

Parallel GC

Parallel GC는 Serial GC와 기본적인 알고리즘은 같습니다하지만 Serial GC는 GC를 처리하는 스레드가 하나인 반면 Parallel GC는 GC를 처리하는 쓰레드가 여러 개입니다. 그렇기 때문에 Serial GC 보다 빠르게 객체를 처리할 수 있습니다. Parallel GC는 메모리가 충분하고 코어의 갯수가 많을 때 유리합니다.

Permanent 영역
보통 Class의 Meta 정보나 Method의 Meta 정보, Static 변수와 상수 정보들이 저장되는 공간으로 흔히 메타데이터 저장 영역이라고 합니다.
이 영역은 Java 8부터는 Native 영역으로 이동하여 Metaspace영역으로 변경되었습니다.
기존 Prem 영역에 존재하던 Static Object는 Heap 영역으로 옮겨져서 GC의 대상이 될 수 있도록 하였습니다.
이유는 Perm 영역이 꽉 차면 OOM(Out Of MemoryError)이 발생 하기 때문에 이 해결 방안으로 이러한 해결 방안이 나오게 되었습니다.
(Heap 영역은 JVM에 의해 관리된 영역이며, Native 메모리는 OS 레벨에서 관리하는 영역으로 구분)



# SPRING 
    * 스프링부트와 스프링의 차이를 설명하시오
    * 스프링의 특징에 대해서 사용 사례를 빗대어 설명하시오
    * 스프링의 서비스 추상화란 무엇인지 설명하시오
# 아키텍처 
    * 객체지향과 절차지향에 차이에 대해 설명하시오
    * SOLID 원칙에 대해 아는대로 설명하시오
    * 캡슐화에 대해 설명하시오

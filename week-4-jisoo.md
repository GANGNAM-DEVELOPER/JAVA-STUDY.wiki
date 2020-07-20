## 멀티스레드 & 스레드세이프티 & 스레드풀 각각의 특징을 설명하시오

- 스레드 : 프로세스(실행중인 프로그램)에서 하나의 **실행 흐름**.
- 멀티스레드 : 하나의 프로그램에서 **여러 개의 실행 흐름**을 만들고 실행 할 수 있다는 것이다.
- 스레드 세이프티 : 클래스나 함수, 객체등이 멀티쓰레드 환경에서 같은 데이터에 대해 동시 참여하여 예상치 못한 결과값을 얻게 되는 등의 side-effect 없이 정상적으로 동작을 보장하는 것을 의미한다.
- 스레드 풀 : 
스레드가 생성될 때 OS가 요청을 받아들여 메모리 공간을 확보하고 메모리를 스레드에게 할당. 스레드는 동일한 메모리영역에서 생성되고 관리되지만, 생성 / 수거에 드는 비용을 무시할 수 없다. 따라서 요청이 들어올 때마다 스레드를 생성하고, 완료시 스레드를 수거하는 작업은 퍼포먼스에 지대한 영향을 줄 수 있다. 따라서 스레드를 이 풀에 미리 만들어놓는다.
 
또한 서비스 측면에서 바라볼때, 다수의 사용자의 요청을 빠르게 처리하고 대응하기 위해 스레드 풀을 사용한다.

애플리케이션에서는 사용자로부터 들어온 요청을 작업큐에 넣고, 스레드풀은 작업큐에 들어온 Task를 미리 생성해놓은 Thread들에게 할당한다. 일을 다 처리한 Thread는 결과값을 리턴한다.

![https://t1.daumcdn.net/cfile/tistory/231B374B595F67F43A](https://t1.daumcdn.net/cfile/tistory/231B374B595F67F43A)

- java의 스레드 풀 생성 / 사용
java.util.concurrent.Package에서 ExecuterService 인터페이스와 Executor 클래스를 제공
Executors 클래스의 다양한 정적 메소드를 통해 ExecutorService 구현 객체를 만들어서 사용할 수 있다. (스레드 풀 생성)
- java의 스레드 풀 종류
- **newFixedThreadPool** : 주어진 스레드 개수만큼 생성하고 그 수를 유지. 생성된 스레드 중 일부가 종료되었으면 스레드를 다시 생성.
- **newCachedThreadPool** : 처리할 스레드가 많아지면 그만큼 스레드를 증가(최대 스레드 개수 : **Integer.MAX_VALUE**)
- **newSingleThreadExecutor** : 스레드를 하나만 생성(1개로 계속 유지)
- **newScheduledThreadPool** : 특정 시간 이후, 또는 주기적 작업 스레드 사용시 활용

[https://limkydev.tistory.com/55](https://limkydev.tistory.com/55)

## Hashtable과 HashMap의 차이점은 무엇인가요?

### 공통점

- 둘다 맵의 순서를 보장하지 않음
- 둘다 key / value의 구조
- 객체들이 버켓에 전체적으로 고르게 분포되어 있다고 가정했을때 put 과 get 메소드들에 대해서 둘다 일정한 시간성능을 제공한다.
- 둘다 해실 원리에 기반하여 동작한다.

### HashMap

- 멀티쓰레드 환경에서의 동기화 지원하지 않음 → ConcurrentHashMap 사용 권장
- 저장된 요소들의 순회를 위해 Fail-Fast-Iterator 사용 (ConcurrentHashMap은 Fail-Safe-Iterator 사용)
Fail-Fast Iterator : 다른 스레드(에서 해당 자료에 요소를 수정(삽입, 삭제, 수정 등)이 발생하면 ConcurrentModificationException을 발생시켜 일관성을 보장한다.

    Fail-Safe-Iterator: ConcurrentHashMap의 경우 Map의 복사본을 참조하는 Iterator를 반환하며 다시 반환받은 시점에 Map에 수정이 있을 경우 해당 Iterator는 반영되지 않는다. 고로 ConcurrentModificationException또한 발생하지 않는다. 이는 약한 일관성(Weakly Consistent)를 제공하지만 다중 스레드상황에서 해당 Map의 무결성을 보장한다.

- 1개의 null키와 다수의 null값 사용 가능

### HashTable

- 멀티쓰레드 환경에서 동기화 처리 가능 → 동기화 처리 비용 발생. 더 느림(모든 데이터 변경 메소드에 syncronized 키워드 사용되어 있음 → 매우 느린 동작)
- 저장된 요소들의 순회를 위해 Enumeration 사용 (컬렉션 프레임워크 이전에 사용되었던 인터페이스로 Iterator 사용을 권장한다.)
- key / value에 null값 사용 불가
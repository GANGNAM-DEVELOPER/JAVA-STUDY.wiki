# JAVA
## 자바에서 쓰레드를 구현하는 방법과 동기화되는 과정을 설명하시오.
Thread 클래스를 상속한 클래스의 객체를 활용
1. Thread class를 상속
2. run()을 오버라이딩하여 구현
3. start()로 run() 메소드를 호출

Runnable 인터페이스를 구현한 클래스의 객체를 활용
1. Runnable 인터페이스 구현
2. run()을 오버라이딩하여 구현
3. Thread(Runnable) 객체를 만들어 start()로 run() 메소드를 호출

쓰레드를 동기화하는 과정
synchronized를 이용해서 임계영역을 설정하는 방법
1. synchronized 함수를 만들어 사용한다. ex) public synchronized void 메소드(){}
 -> 문제점 : 함수 전체에 lock 이 걸린다.
함수에 synchronized를 걸면 그 함수가 포함된 해당 객체에 lock을 거는것과 같다.

2. synchronized block을 사용한다. ex)  synchronized(this) { 동기화 필요한 부분 }
 -> 필요한 block에서만 락이 걸린다.

***

## hashCode() 값이 모두 같다면 어떤 일이 벌어지나요? hashcode()와 equls()는 언제 사용하고 왜 사용하는지?
-> 일반적으로 hashcode를 이용하여 map이나 set에 저장된 값을 빠르게 불러오는데 값이 모두 같다면 의미가 없어지므로 원하는 객체를 찾을 수 업다.

hashCode()
두 객체가 같은 객체인지 확인하는 Method
hashcode()메소드(정확히 말하면, Object클래스의 hashcode메소드)는 각 객체에 대응되는 고유한 정수값(int)을 리턴한다.
예외) String 의 hashcode는 같은 객체가 아니라 같은 문자열을 가지면 hashcode의 값이 같다.

equals()
두 객체의 내용이 같은지 확인하는 Method

일반적으로 hashcode 와 equals 는 오버라이딩 하기 전까지 Object 클래스에서 정의된 것을 사용한다.
따라서 클래스를 새로 정의하여 두 객체를 비교하는 hashcode 를 재정의 해주어 객체를 올바르게 비교할 수 있도록 해야한다.

자바의 hashcode 규약
equals(Object)메소드가 true이면 두 객체의 hashCode 값은 같아야 한다.
equals(Object)메소드가 false이면 두 객체의 hashCode가 꼭 다를 필요는 없다.
하지만 서로 다른 hashCode 값이 나오면 해시 테이블(hash table)의 성능이 향상될 수 있다는 점은 이해하고 있어야 한다.

***
## 패러럴GC, G1GC의 차이점 설명해주세요

***

# SPRING


***

# Database / SQL


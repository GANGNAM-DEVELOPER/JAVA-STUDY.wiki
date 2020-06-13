## 자바에서 쓰레드를 구현하는 방법과 동기화되는 과정을 설명하시오.
### 프로세스와 쓰레드

- 프로세스란 `'실행 중인 프로그램'`. 프로그램을 실행하면 OS로부터 실행에 필요한 자원(메모리)을 할당받아 프로세스가 된다.
- 프로세스는 프로그램 수행에 필요한 데이터, 메모리등의 자원과 쓰레드로 구현되어 있다.
- 즉 쓰레드는 **프로세스의 자원을 이용해서 실제로 작업을 수행**
- 모든 프로세스에는 **최소 하나 이상의 쓰레드**가 존재, 둘 이상의 스레드를 가진 프로세스는 `멀티쓰레드` 프로세스라고 한다.

### 쓰레드의 구현과 실행

- `Thread`클래스를 상속받는 방법

```java
public static class ThreadTest2 extends Thread {
        public void run() {
            System.out.println(getName());
        }
    }

// 메인 메서드에서 인스턴스 생성 방법
Thread t1 = new ThreadTest2();
```

- `Runnabele` 인터페이스를 구현하는 방법 (다중 상속이 가능하여 더 일반적으로 사용)

```java
public static class ThreadTest implements Runnable {
        public void run() {
            System.out.println(Thread.currentThread().getName());
        }
    }

// 메인 메서드에서 인스턴스 생성 방법
Thread t1 = new Thread(new ThreadTest()); // new Thread(Runnable target) 생성자 이용
```
## hashCode() 값이 모두 같다면 어떤 일이 벌어지나요? hashcode()와 equls()는 언제 사용하고 왜 사용하는지?
## 패러럴GC, G1GC의 차이점 설명해주세요


## Spring의 AOP의 특징과 어드바이스 종류와 사용된 proxy 패턴에 대해 설명해보세요.
## 스프링에서 @Transactional은 어떻게 동작하며 어떤 옵션이 있는가?
## 스프링에서 인증과 인가를 처리하는 방식에 대해 설명해보세요.


## SQL의 HINT를 설명해주세요.
## memcached보다 redis의 공통점과 차이점은?
## 트랜잭션 격리 수준 (Isolation Level) 에 대해서 설명하세요.
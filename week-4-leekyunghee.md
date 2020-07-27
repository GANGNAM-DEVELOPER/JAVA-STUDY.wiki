#### JAVA (이경희)

* 멀티스레드 & 스레드세이프티 & 스레드풀 각각의 특징을 설명하시오
* Hashtable과 HashMap의 차이점은 무엇인가요?

#### SPRING (정인철)
* Spring Security 과정을 간략히 설명하시오
* Spring 메시지 큐 Rabiit MQ vs KAFKA

#### DATABASE/SQL (장지수)
* RDB의 데드락이 일어나는 상황과 교착상태에 대해서 설명하시오
* DB 옵티마이저에 대해 아는가?



***



## JAVA (이경희)

#### 멀티스레드, 스레드세이프티, 스레드풀 각각의 특징을 설명하시오.
쓰레드 : 프로세스(실행중인 프로그램)에서 하나의 실행 흐름.

자바는 멀티 쓰레드를 지원하는 언어로 하나의 프로그램에서 여러 개의 실행 흐름을 만들고 실행 할 수 있다는 것이다.

멀티쓰레드를 사용 하는 이유 : 외부와의 연계같이 대기 시간이 발생했을 때 기다리는 동안 다른 일을 처리할 수 있게 해서 처리 속도를 빠르게 하기 위함이다.

* 단, CPU코어 수가 적으면 쓰레드를 그 만큼 만들 수 없기 때문에 드라마틱하게 빨라지지 않고, 처리하는 데이터 양이 적을 때에도 속도가 많이 빨라지지 않기 때문에 쓰레드를 적절한 경우에 사용하는 것이 좋다.




### 쓰레드 세이프 (Thread Safe)

* 멀티쓰레드로 동작하는 프로그램에서 개발자가 의도한 대로 동작하는 것을 가리킨다.

* 전혀 다른 일을 처리할 때는 발생 상황이 없겠으나 공유 자원을 참조할 때라면 개발자는 반드시 처리해야한다.

 
import java.util.Date;
import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.Calendar;
 
public class UnsafeSample {
    public static void main(String[] args){
        //안전하지 않은 객체
        DateFormat unsafeDateFormat = new SimpleDateFormat("yyyy/MM/dd");
        Calendar cal1 = Calendar.getInstance();
        cal1.set(1989,Calendar.MARCH,10);//1989/03/10
        Date date1 = cal1.getTime();
        Calendar cal2 = Calendar.getInstance();
        cal2.set(2020, Calendar.JUNE,20);//2020/06/20
        Date date2 = cal2.getTime();
        
        Thread thread1 = new Thread(() -> {
            for(int i=0;i<100;i++) {
                try {
                    String result = unsafeDateFormat.format(date1);
                    System.out.println("Thread1: " + result);
                } catch(Exception e) {
                    e.printStackTrace();
                    break;
                }
            }
        });
        Thread thread2 = new Thread(() -> {
            for(int i=0;i<100;i++) {
                try {
                    String result = unsafeDateFormat.format(date2);
                    System.out.println("Thread2: " + result);
                } catch(Exception e) {
                    e.printStackTrace();
                    break;
                }
            }
        });
        
        thread1.start();
        thread2.start();
    }
}
 


단순히 결과를 예측해보면 Thread1은 1989/03/10 만 100번 나오고 Thread2는 2020/06/20 만 100번 나와야 한다.

그러나 자세히보면 2020/06/10, 1989/03/20 이런 내용이 섞여나온다. 왜일까?

답은 SimpleDateFormat 클래스를 동시에 사용하려고 했기때문이다.

내부적으로 처리 속도가 상당히 빠른데 그 와중에 겹쳐서 date1의 1989/03/까지 찍고 있는데 갑자기 

date2도 SimpleDateFormat클래스를 이용해서 20을 찍어버리는 결과가 나올 수 있기 때문이다.

이렇게되면 개발자가 기대하는 대로 프로그램이 수행되지 않게 되는 것이다.


#### 스레드 풀 


[참고]
https://gmlwjd9405.github.io/2018/09/14/process-vs-thread.html

#### Hashtable과 HashMap의 차이점은 무엇인가요?
https://www.notion.so/Data-Structure-508312c0e9424829b847bf8c298d1679?p=55a872b8df3d4fb58a281f09aadf7068&showMoveTo=true


## SPRING (정인철)

Spring Security 과정을 간략히 설명하시오
Spring 메시지 큐 Rabiit MQ vs KAFKA
Spring의 Filter와 Interceptor의 차이점을 아는가?
DATABASE/SQL (장지수)

## DB/ Infra 
#### RDB의 데드락이 일어나는 상황과 교착상태에 대해서 설명하시오
#### DB 옵티마이저에 대해 아는가?
#### 복합인덱스, 단일인덱스의 차이와 복합인덱스 사용시 주의점은?
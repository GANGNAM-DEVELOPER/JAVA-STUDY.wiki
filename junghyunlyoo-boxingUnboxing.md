## 자바의 데이터 타입 2가지
- 기본 타입 : int, double, boolean 등
- 참조 타입 : String, List 등

기본 타입은 1:1대응으로 '참조 타입'을 하나씩 가지고 있다.

이를 '박싱된 기본 타입' 이라고 부른다. (Integer,Double,Boolean 등)

### 박싱 & 언박싱
```java
int num = 10;

Integer integer = new Integer(num); //@Deprecated(since="9")

int newNum = integer.intValue();
```
그리고 jdk 1.5부터 지원되는 오토 박싱과 오토 언박싱 덕분에 기본 타입과 박싱된 기본 타입을 편하게 구분 없이 사용할 수 있다.
### 오토 박싱 & 오토 언박싱
```java
ArrayList<Integer> list = new ArrayList<Integer>();

list.add(10);

int integer = list.get(0);
```
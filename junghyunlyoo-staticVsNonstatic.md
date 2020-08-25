## static 멤버 선언 방법
```java
class StaticSample {
  int n; // non-static 필드
  void g() {...} // non-static 메서드

  static int m; // static 필드
  static void f() {...} // static 메서드
}
```
## static 멤버 vs non-static 멤버
|  | static 멤버 | non-static 멤버 |
| :---         |     :---      |          :--- |
| 생성되는 공간   | 멤버는 클래스당 하나가 생성된다. | 멤버는 객체마다 별도로 존재한다. |
| 생성되는 시간   | 클래스가 로딩될 때 생성된다. | 객체가 생성될 때 생성된다. |
| 객체간 공유 | o | x |

## static 멤버가 생성되는 공간

java 7까지는 java heap 내의 permanent 영역에 저장되었다. 하지만 GC의 대상이 되진 않았다.

하지만 java 8부터 heap의 permanent가 metaspace로 분리 되었고, permanent영역에 저장되었던 static object들은 그대로 heap에 남게 되었다.

그리고 GC의 대상이 되도록 수정되었다.

## non-static 멤버가 생성되는 공간

객체가 생성될 때, 그 객체가 소유하고 있는 non-static 멤버도 생성된다.

그리고 생성된 객체는 runtime data area 내의 heap에 저장된다.

## static 멤버의 제약 조건

1. static 멤버는 오직 static 멤버만 접근할 수 있다.

static 메서드는 객체가 생성되지 않은 상황에서도 사용이 가능하므로 객체에 속한 인스턴스 메소드, 인스턴스 변수 등을 사용할 수 없다.
```java
class StaticMethod {
  int n;
  void f1(int x) { n = x; } // 정상
  void f2(int x) { n = x; } // 정상

  static int m;
  static void s1(int x) { n = x; } // 컴파일 오류. static 메서드는 non-static 필드 사용 불가
  static void s2(int x) { f1(3); } // 컴파일 오류. static 메서드는 non-static 메서드 사용 불가

  static void s3(int x) { m = x; } // 정상. static 메서드는 static 필드 사용 가능
  static void s4(int x) { s3(3); } // 정상. static 메서드는 static 메서드 호출 가능
}
```
2. static 메서드에서는 this 키워드를 사용할 수 없다.

this는 호출 당시 실행 중인 객체를 가리키는 레퍼런스이다.
```java
class StaticAndThis {
  int n;
  static int m;
  void f1(int x) { this.n = x; } // 정상
  void f2(int x) { this.m = x; } // non-static 메서드에서는 static 멤버 접근 가능
  static void s1(int x) { this.n = x; } // 컴파일 오류. static 메서드는 this 사용 불가
}
```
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
### 자바 8 특징
### String, StringBuilder, StringBuffer 차이

### dispatcherServlet이란?
### JPA Persistence란?


***

### jwt란 무엇이며, 구성은 어떻게 되어 있고, oauth와 차이는?
## **일반 토큰 기반의 인증과 클레임(Claim) 토큰 기반 인증**

일반 토큰 기반은 과거에 많이 사용하던 방식이다.주로 의미가 없는 문자열(Random string) 기반으로 구성되어 있으며 아래와 같이 표현이 된다

그런데 이런 일반 토큰은 단순한 문자열이기 때문에 정보를 담거나 할 수 없다.크게 보자면 아래와 같은 문제점을 가지고 있다.

- 발급된 토큰에 대해서 만료를 시킬 수단이 없다.
- 발급된 토큰을 검사하거나 처리할 때마다 DB에 접근하여 검사할 경우 부담이 생긴다.
- 사용자 로그아웃 등으로 인한 토큰을 관리할 수 있는 방법이 없다.

이와 같은 문제를 어느정도 해결할 수 있는 것이 클레임(Claim) 기반 토큰 방식이다.

클레임(Claim)이란 사용자 정보나 데이터 속성 등을 의미한다.

그래서 클레임 토큰이라 하면 토큰 안에 저런 정보를 담고 있는 토큰이라 생각하면 된다.

예를 들면 아래와 같이 정보를 담고 있는 것을 클레임 기반이라 할 수 있다.

이런 클레임을 기반한 토큰 중 가장 대표적인 것이 바로 JWT다.

## **What is JWT?**

JWT(Json Web Token)은 위에서 이야기 한 클레임 기반 토큰이며, 이름에서 알 수 있는 것처럼 JSON을 이용한 토큰이고 웹 표준(RFC 7519)를 구현한 것이다.자세한 것은 [JWT 공식페이지](https://jwt.io/)에서 확인 가능하다.

JWT는 **헤더(header)**, **페이로드(payload)**, **서명(signature)** 세 가지로 나눠져 있으며, 아래와 같은 형태로 구성되어 있다.

각 구분은 **.** 구분자로 나눠 표현되며, 각 값은 **BASE64**로 인코딩 되어 있다.

JOSE 헤더(JSON Object Signing and Encryption), JWT Claim Set, Signature라고 부른다.

### **Header**

헤더에는 **typ**와 **alg** 두 가지 정보로 구성되어 있다.

- typ
    - 토큰의 타입을 지정 (jwt)
- alg
    - 해싱 알고리즘을 지정
    - 주로 HMAC SHA256 또는 RSA를 사용하며 이 알고리즘은 **서명(signature)**에서 사용한다.


* https://jwt.io/#debugger
* https://meetup.toast.com/posts/239
* https://bcho.tistory.com/999


***


### 온프로미스 환경과 클라우드 환경의 차이 및 장단점
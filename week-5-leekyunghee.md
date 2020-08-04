### JAVA (박효원)

* 해시맵 충돌 해결방법(확인필요)
* thread safe란? 해결/회피 방법?

### SPRING (유정현)
* n+1 쿼리 문제란?
* @ControllerAdvice, @ExceptionHandler에 대해 설명하시오

### Infra/운영 (김지훈)

* rest api method 에 대해서 설명하시오
* http status code

***
## 해시맵 충돌 해결 방법


[지난 시간 내용 해시맵과 해시 테이블]
" HashTable의 현재 가치는 JRE 1.0, JRE 1.1 환경을 대상으로 구현한 Java 애플리케이션이 잘 동작할 수 있도록 하위 호환성을 제공하는 것에 있기 때문에, 이 둘 사이에 성능과 기능을 비교하는 것은 큰 의미가 없다고 할 수 있다."


[HashMap과 HashTable 성능 비교는 무의미]
> 즉 "같은 환경에서라면 보조 해시 함수를 사용하는 HashMap이 성능상 이점이 있는 것은 맞지만 상황에 따라 HashTable을 사용하는 것이 옳을 수도 있다."로 결론 내릴 수 있을 것 같다.

### 해시 충돌 - Collision Resolution (해시 충돌)
- [x] 해시함수를 사용하여 해시값으로 특정 자료를 분류하는데 있어 항상 따라오는 문제로 충돌에 대한 이슈가 있다.

* 특히 암호값을 해시함수를 사용한 값을 통해 사용자 인증을 하는(리눅스의 passwd)시스템의 경우 서로 다른 값을 해싱한 결과가 같을 수 있는 문제는 큰 문제라 할 수 있다. 

> 자바의 HashMap에서 키값을 해싱하는 과정에서의 충돌

* 해시맵에서 키로 사용되는 각종 자료형들에 대해 완벽한 해시 함수를 제공할 수는 없다.

* 서로가 구별되거나 Number객체는 객체가 나타내려는 값 자체를 해시 대상 값으로 사용할 수 있기 때문에 완전한 해시 함수 대상으로 삼을 수 있지만 String이나 POJO(plain old java object)에 대하여 완전한 해시 함수를 제작하는 것은 사실상 불가능 하다.

* 자바에서 해시값을 생성하는 메소드인 hashCode()의 결과 자료형은 int이다. 32비트 정수 자료형으로는 완전한 자료 해시 함수를 만들 수 없다.

* 객체의 수가 2의 32승보다 많을 수 있고, 모든 hashMap이 2의 32승만큼의 배열을 가지고 있을 수는 없기 때문이다.

* 따라서 HashMap을 비롯한 많은 해시 함수를 이용하는 associative array(Dictionay, Map, Symbol Table 등) 구현체에서는 메모리 절약을 위해 실제 해시 함수의 표현 정수 범위 N보다 작은 M개의 원소가 있는 배열만을 사용한다. 

```java
int index = X.hashCode() % M;  
```

* 다음과 같이 객체에 대한 해시 코드의 나머지 값을 해시 버킷 인덱스 값으로 사용한다.

* 이런 방식을 사용하면, 서로 다른 해시 코드를 가지는 서로 다른 객체가 1/M의 확률로 같은 해시 버킷을 사용하게 된다. 
* 이것이 자바의 해시 충돌 문제이다. 해시 함수 구현상의 문제가 아닌 또 다른 종류의 해시 충돌인 셈이다.

## 해시 충돌 회피 방법

* 이런 충돌이 일어나도 키-값 쌍데이터를 안정적으로 저장하고 조회할 수 있도록 하는 대표적인 방법으로 두가지가 있다.

- [x] 대표적으로 Open Addressing과 Separate Chaining이 있다.


1. 첫 번째로 Open Addressing은 해시 충돌이 발생하면 다른 해시버킷에 해당 자료를 삽입하는 방식이다. 

2. 두 번째인 Separate Chaining은 충돌 시 해당 버킷값을 첫 부분으로 하는 링크드 리스트로 해결한다.

* 첫 번째인 Open Addressing은 데이터 개수가 적다면 Separate chaining보다 더 성능이 좋다. 
* 하지만 배열의 크기가 커질수록(M값) 연속된 공간에 데이터를 저장하여 캐시효율이 높다는 장점이 사라지게 되어 Separate chaining을 사용하는 것이 더 현명 해 보인다.


* 또한 remove()호출 빈도에 따라 효율이 달라진다. 
* 삭제 처리 시 효율이 높은 linked list방식인 Separate chaining이 open addressing보다 remove() 메소드 호출이 잦은 HashMap에서 더 좋은 효율을 보인다.

* 자바는 HashMap에서 Separete Chaning방식을 채용하고 있다.

## 향상된 충돌 회피 방법 - 자바 8
판단 기준으로 해시 함수 값을 사용하고 Total Ordering?을 해결하기 위해 tieBreakOrder()메소드로 해결한다.

```java
static int tieBreakOrder(Object a, Object b) {

    // TreeNode에서 어떤 두 키의comparator 값이 같다면 서로 동등하게 취급된다.
    // 그런데 어떤 두 개의 키의 hash 값이 서로 같아도 이 둘은 서로 동등하지 않을 수 있다. 
    // 따라서 어떤 두 개의 키에 대한 해시 함수 값이 같을 경우, 
    // 임의로 대소 관계를 지정할 필요가 있는 경우가 있다. 
}
```

***

## HTTP Status code 

## Responses are grouped in five classes:
### Informational responses ( 100 – 199 )
### Successful responses ( 200 – 299 )
### Redirects ( 300 – 399 )
### Client errors ( 400 – 499 )
### Server errors ( 500 – 599 )

### Informational responses
#### [100 Continue]
* This interim response indicates that everything so far is OK and that the client should continue the request, or ignore the response if the request is already finished.

#### [101 Switching Protocol]
* This code is sent in response to an Upgrade request header from the client, and indicates the protocol the server is switching to.

#### [102 Processing (WebDAV)]
* This code indicates that the server has received and is processing the request, but no response is available yet.

#### [103 Early Hints]
* This status code is primarily intended to be used with the Link header, letting the user agent start preloading resources while the server prepares a response.

### [Successful responses]
#### [200 OK]
* The request has succeeded. The meaning of the success depends on the HTTP method:
# GET: The resource has been fetched and is transmitted in the message body.
# HEAD: The entity headers are in the message body.
# PUT or POST: The resource describing the result of the action is transmitted in the message body.
# TRACE: The message body contains the request message as received by the server

#### [201 Created]
* The request has succeeded and a new resource has been created as a result. This is typically the response sent after POST requests, or some PUT requests.
#### [202 Accepted]
* The request has been received but not yet acted upon. It is noncommittal, since there is no way in HTTP to later send an asynchronous response indicating the outcome of the request. It is intended for cases where another process or server handles the request, or for batch processing.
#### [203 Non-Authoritative Information]
* This response code means the returned meta-information is not exactly the same as is available from the origin server, but is collected from a local or a third-party copy. This is mostly used for mirrors or backups of another resource. 
* Except for that specific case, the "200 OK" response is preferred to this status.

#### [204 No Content]
* There is no content to send for this request, but the headers may be useful. The user-agent may update its cached headers for this resource with the new ones.
#### [205 Reset Content]
* Tells the user-agent to reset the document which sent this request.

#### [206 Partial Content]
* This response code is used when the Range header is sent from the client to request only part of a resource.

#### [207 Multi-Status (WebDAV)]
* Conveys information about multiple resources, for situations where multiple status codes might be appropriate.

#### [208 Already Reported (WebDAV)]
* Used inside a <dav:propstat> response element to avoid repeatedly enumerating the internal members of multiple bindings to the same collection.

#### [226 IM Used (HTTP Delta encoding)]
* The server has fulfilled a GET request for the resource, and the response is a representation of the result of one or more instance-manipulations applied to the current instance.

### [Redirection messages]
#### [300 Multiple Choice]
* The request has more than one possible response. The user-agent or user should choose one of them. (There is no standardized way of choosing one of the responses, but HTML links to the possibilities are recommended so the user can pick.)

#### [301 Moved Permanently]
* The URL of the requested resource has been changed permanently. The new URL is given in the response.

#### [302 Found]
* This response code means that the URI of requested resource has been changed temporarily. Further changes in the URI might be made in the future. 
* Therefore, this same URI should be used by the client in future requests.

#### [303 See Other]
* The server sent this response to direct the client to get the requested resource at another URI with a GET request.

#### [304 Not Modified]
* This is used for caching purposes. It tells the client that the response has not been modified, so the client can continue to use the same cached version of the response.

#### [305 Use Proxy] 
* Defined in a previous version of the HTTP specification to indicate that a requested response must be accessed by a proxy. 
* It has been deprecated due to security concerns regarding in-band configuration of a proxy.

#### [306 unused]
* This response code is no longer used; it is just reserved. 
* It was used in a previous version of the HTTP/1.1 specification.

#### [307 Temporary Redirect]
* The server sends this response to direct the client to get the requested resource at another URI with same method that was used in the prior request. 
* This has the same semantics as the 302 Found HTTP response code, with the exception that the user agent must not change the HTTP method used: If a POST was used in the first request, a POST must be used in the second request.

#### [308 Permanent Redirect]
* This means that the resource is now permanently located at another URI, specified by the Location: HTTP Response header. 
* This has the same semantics as the 301 Moved Permanently HTTP response code, with the exception that the user agent must not change the HTTP method used: If a POST was used in the first request, a POST must be used in the second request.

### [Client error responses]
#### [400 Bad Request]
* The server could not understand the request due to invalid syntax.

#### [401 Unauthorized]
* Although the HTTP standard specifies "unauthorized", semantically this response means "unauthenticated". 
* That is, the client must authenticate itself to get the requested response.

#### [402 Payment Required] 
* This response code is reserved for future use. 
* The initial aim for creating this code was using it for digital payment systems, however this status code is used very rarely and no standard convention exists.

#### [403 Forbidden]
* The client does not have access rights to the content; 
* that is, it is unauthorized, so the server is refusing to give the requested resource. Unlike 401, the client's identity is known to the server.

#### [404 Not Found]
* The server can not find the requested resource. In the browser, this means the URL is not recognized. 
* In an API, this can also mean that the endpoint is valid but the resource itself does not exist. 
* Servers may also send this response instead of 403 to hide the existence of a resource from an unauthorized client. 
* This response code is probably the most famous one due to its frequent occurrence on the web.

#### [405 Method Not Allowed]
* The request method is known by the server but has been disabled and cannot be used. 
* For example, an API may forbid DELETE-ing a resource. 
* The two mandatory methods, GET and HEAD, must never be disabled and should not return this error code.

#### [406 Not Acceptable]
* This response is sent when the web server, after performing server-driven content negotiation, doesn't find any content that conforms to the criteria given by the user agent.

#### [407 Proxy Authentication Required]
* This is similar to 401 but authentication is needed to be done by a proxy.

#### [408 Request Timeout]
* This response is sent on an idle connection by some servers, even without any previous request by the client. 
* It means that the server would like to shut down this unused connection. 
* This response is used much more since some browsers, like Chrome, Firefox 27+, or IE9, use HTTP pre-connection mechanisms to speed up surfing. 
* Also note that some servers merely shut down the connection without sending this message.

#### [409 Conflict]
* This response is sent when a request conflicts with the current state of the server.

#### [410 Gone]
* This response is sent when the requested content has been permanently deleted from server, with no forwarding address. 
* Clients are expected to remove their caches and links to the resource. 
* The HTTP specification intends this status code to be used for "limited-time, promotional services". 
* APIs should not feel compelled to indicate resources that have been deleted with this status code.

#### [411 Length Required]
* Server rejected the request because the Content-Length header field is not defined and the server requires it.
#### [412 Precondition Failed]
* The client has indicated preconditions in its headers which the server does not meet.
#### [413 Payload Too Large]
* Request entity is larger than limits defined by server; the server might close the connection or return an Retry-After header field.
#### [414 URI Too Long]
* The URI requested by the client is longer than the server is willing to interpret.
#### [415 Unsupported Media Type]
* The media format of the requested data is not supported by the server, so the server is rejecting the request.
#### [416 Range Not Satisfiable]
* The range specified by the Range header field in the request can't be fulfilled; it's possible that the range is outside the size of the target URI's data.
#### [417 Expectation Failed]
* This response code means the expectation indicated by the Expect request header field can't be met by the server.
#### [418 I'm a teapot]
* The server refuses the attempt to brew coffee with a teapot.
#### [421 Misdirected Request]
* The request was directed at a server that is not able to produce a response. 
* This can be sent by a server that is not configured to produce responses for the combination of scheme and authority that are included in the request URI.
#### [422 Unprocessable Entity (WebDAV)]
* The request was well-formed but was unable to be followed due to semantic errors.
#### [423 Locked (WebDAV)]
* The resource that is being accessed is locked.
#### [424 Failed Dependency (WebDAV)]
* The request failed due to failure of a previous request.
#### [425 Too Early]
* Indicates that the server is unwilling to risk processing a request that might be replayed.
#### [426 Upgrade Required]
* The server refuses to perform the request using the current protocol but might be willing to do so after the client upgrades to a different protocol. 
* The server sends an Upgrade header in a 426 response to indicate the required protocol(s).
#### [428 Precondition Required]
* The origin server requires the request to be conditional. 
* This response is intended to prevent the 'lost update' problem, where a client GETs a resource's state, modifies it, and PUTs it back to the server, when meanwhile a third party has modified the state on the server, leading to a conflict.

#### [429 Too Many Requests]
* The user has sent too many requests in a given amount of time ("rate limiting").
#### [431 Request Header Fields Too Large]
* The server is unwilling to process the request because its header fields are too large. 
* The request may be resubmitted after reducing the size of the request header fields.
#### [451 Unavailable For Legal Reasons]
* The user-agent requested a resource that cannot legally be provided, such as a web page censored by a government.

### [Server error responses]
#### [500 Internal Server Error]
* The server has encountered a situation it doesn't know how to handle.
#### [501 Not Implemented]
* The request method is not supported by the server and cannot be handled. 
* The only methods that servers are required to support (and therefore that must not return this code) are GET and HEAD.
#### [502 Bad Gateway]
* This error response means that the server, while working as a gateway to get a response needed to handle the request, got an invalid response.
#### [503 Service Unavailable]
* The server is not ready to handle the request. 
* Common causes are a server that is down for maintenance or that is overloaded. 
* Note that together with this response, a user-friendly page explaining the problem should be sent. 
* This responses should be used for temporary conditions and the Retry-After: HTTP header should, if possible, contain the estimated time before the recovery of the service. 
* The webmaster must also take care about the caching-related headers that are sent along with this response, as these temporary condition responses should usually not be cached.
#### [504 Gateway Timeout]
* This error response is given when the server is acting as a gateway and cannot get a response in time.
#### [505 HTTP Version Not Supported]
* The HTTP version used in the request is not supported by the server.
#### [506 Variant Also Negotiates]
* The server has an internal configuration error: the chosen variant resource is configured to engage in transparent content negotiation itself, and is therefore not a proper end point in the negotiation process.
#### [507 Insufficient Storage (WebDAV)]
* The method could not be performed on the resource because the server is unable to store the representation needed to successfully complete the request.
#### [508 Loop Detected (WebDAV)]
* The server detected an infinite loop while processing the request.
#### [510 Not Extended]
* Further extensions to the request are required for the server to fullfil it.
#### [511 Network Authentication Required]
* The 511 status code indicates that the client needs to authenticate to gain network access.



***
#### REST API Method 

### 요청메소드 (GET/POST/PUT/DELETE)
> 메소드별 용도
* GET : 리소스 상태의 표현을 얻을 때 사용
* POST : 컬렉션에 새로운 리소스를 만들거나 컨트롤러를 실행할 때 사용
* PUT : 새로운 리소스를 스토어에 추가하거나 기존 리소스를 갱신할 때 사용
* DELETE : 리소스 제거
* HEAD
* OPTIONS

### REST의 문제점
> 사용할 수 있는 메소드가 4가지 밖에 없다!
> Send mail 이라던가, Log Writer와 같은 기능(Function or method)은 어떻게 표현해야할까?
- [x] 이 문제를 해결할 것인가?
* ‘메일을 보낸다 send mail’라는 행위의 의미를 바꾼다.
* ‘POST /employees/1/send-mail’ : 직원 1에게 메일을 보낸다!

### 문맥상으로 의미 변환이 불가능한 경우
* ‘PUT’과 URI를 사용하여 제어 control의 의미를 부여
* ‘PUT /employees/1/grade’ : 직원 1의 등급을 변경한다.
* REST 기반의 아키텍처를 설계하려면 가장 어려운 것이 이 URI를 어떻게 정의하는 것이다. 
* REST의 장점 중 하나는 이 URI와 HTTP Method만으로도 쉽게 의미를 파악할 수 있다는 것이기 때문에, URI 정의에 많은 노력을 기울이는 것이 좋다.

### 응답상태코드
* 1xx : 전송 프로토콜 수준의 정보 교환
* 2xx : 클라어인트 요청이 성공적으로 수행됨
* 3xx : 클라이언트는 요청을 완료하기 위해 추가적인 행동을 취해야 함
* 4xx : 클라이언트의 잘못된 요청
* 5xx : 서버쪽 오류로 인한 상태코드


[Refernece]
* Using HTTP Methods for RESTful Services [https://www.restapitutorial.com/lessons/httpmethods.html]
* https://bcho.tistory.com/321
* https://www.slipp.net/wiki/pages/viewpage.action?pageId=12878219
* https://github.com/ihoneymon/rest-api-study



***

#### n+1 쿼리 문제란?




#### @ControllerAdvice, @ExceptionHandler에 대해 설명하시오
https://jeong-pro.tistory.com/195
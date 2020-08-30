## REST API의 의미 

- REST(REpresentational State Transfer) '대표적인 상태 전달'

- REST란, "웹에 존재하는 모든 자원(이미지, 동영상, DB 자원)에 고유한 URI를 부여해 활용"하는 것

- 자원을 정의하고 자원에 대한 주소를 지정하는 방법론을 의미

- 따라서 Restful API는 REST 특징을 지키면서 API를 제공하는 것

## ​REST API의 탄생

- HTTP의 주요 저자 중 한 사람인 로이 필딩의 논문에서 최초로 소개

- 당시 웹(HTTP) 설계의 우수성에 비해 제대로 사용되어지지 못하는 모습에 안타까워하며 웹의 장점을 최대한 활용할 수 있는 아키텍처로써 REST를 발표

- 모바일, PC, 어플리케이션 등 다양한 클라이언트 플랫폼에서 사용될 수 있도록 함

## REST API의 예시

`http://uniesta.com/news/view.do?ncd=3421128`

이 URI는 Non RESTful URI로, 어떤 자원(resource)인지 쉽게 파악할 수 없다.

`http://uniesta.com/boards/1/posts/406`

이 URL는 RESTful URI로, 요청하는 자원(resource)이 게시판들 중 첫번째 게시판에 있고, 그 게시판의 글들 중 406번째 글임을 쉽게 알 수 있다.

## REST API의 구성

|요소|예시|
|------|---|
|자원(RESOURCE)|URI|
|행위(Verb)|HTTP METHOD|
|표현(Representations)|/users GET|

## REST API의 특징
### Stateless
```
HTTP는 Stateless Protocol 이므로, REST 역시 무상태성을 갖는다. 
즉, HttpSession과 같은 컨텍스트 저장소에 상태정보를 따로 저장하고 관리하지 않고, API 서버는 들어오는 요청만을 단순 처리한다.
세션과 같은 컨텍스트 정보를 신경쓸 필요가 없어 구현이 단순해진다.
```
### Cacheable
```
HTTP 기존의 웹 표준을 그대로 사용하므로, 웹에서 사용하는 기존의 인프라를 그대로 활용 가능하다.
HTTP 프로토콜 기반의 로드밸런서나, SSL은 물론이고 HTTP가 가진 가장 강력한 특징 중의 하나인 캐싱 기능을 적용 가능하다.
```
### Self-descriptiveness
```
동사(Method) + 명사(URI) 로 이루어져있어 어떤 메서드에 무슨 행위를 하는지, 문서를 보지 않고도 파악할 수 있다.
```
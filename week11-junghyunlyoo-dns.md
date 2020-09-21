## DNS(Domain Name System)?
Domain과 Ip Address의 mapping 시스템

## DNS 구성
- 도메인 네임 스페이스(Domain Name Space)
```
도메인 네임 시스템에서 사용할 데이터 자료구조를 정의하는 사항에 해당. 

도메인 네임 공간은 도메인 네임을 중복되지 않게 네임을 생성하여 사용하도록 정의된 도메인 네임 구성 체계.

도메인 네임 시스템에서 하나의 도메인 네임은 유일한 값을 갖는다.
```
- 네임 서버(Name Server)
```
네임서버는 도메인의 데이터를 보유한다. 그리고 외부 인터넷으로부터 도메인 네임과 그 네임에 대한 데이터 질의를 수신했을 때

보유한 데이터를 검색하여 조회하고 응답하는 역할을 담당하도록 구현한 서버 프로그램.
```
- 리졸버(Resolver)
```
리졸버는 도메인 네임의 데이터 조회기능을 수행하는 S/W 라이브러리 형태의 루틴을 가리킨다. 

리졸버는 응용 어플리케이션으로부터 도메인 네임과 조회대상 레코드 타입을 입력받아 인터넷 상에서 해당 도메인이 설정되어 있는 네임서버를 자동으로 추적 탐색하여 

원하는 데이터를 응답받아 최종 결과를 응용 어플리케이션으로 되돌려 주는 기능을 한다. 도메인 네임 시스템이 분산구조 방식의 데이터베이스이기 때문에

데이터가 하나의 시스템이 아니라 인터넷 각 네임서버에 흩어져 산재하고 있어 이를 조회하기 위한 리졸버가 필요하다.
```

## DNS 동작 과정
<img src="https://idchowto.com/wp-content/uploads/2015/09/dns.png" width="70%">


1. Local 네임 서버에 `www.url.com`에 대한 정보를 요청
2. Local 네임 서버는 `www.url.com`에 대한 정보가 없기 때문에 root 네임 서버에 다시 질의
3. root 네임 서버는 `www.url.com`에 대한 정보는 없지만, 대신 `.com` 도메인을 관리하고 있는 서버 정보를 반환
4. Local 네임 서버는 `.com` 네임 서버에 `www.url.com`에 대한 정보 요청
5. `.com` 네임 서버는 `url` 도메인을 관리하고 있는 네임 서버 정보 반환
6. Local 네임 서버는 `url.com` 네임 서버에 `www.url.com`에 대한 정보를 요청
7. `url.com` 네임서버는 Local 네임 서버에 `www.url.com`에 대한 IP 반환
8. Local 네임 서버는 `www.url.com`의 IP 정보를 사용자 PC에 반환
9. `www.url.com`에 접속

## DNS 계층 구조
<img src="http://cfs13.tistory.com/image/7/tistory/2008/11/16/21/38/49201440d00f4" width="70%">

**Top-level 주요 도메인**
- com : 영리목적의 기관 (Commercial organization)
- net : 네트워크 기관 (dacom, hitel 등이 사용하고 있다)
- org : 비영리 기관
- gov : 정부 기관
- mil : 군사 기관
- edu : 교육 기관
- kr (Korea), jp (Japan), au (Australia) 등 : 국가 이름

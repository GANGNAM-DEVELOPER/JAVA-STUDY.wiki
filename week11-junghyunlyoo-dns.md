## DNS(Domain Name System)?
Domain과 Ip Address의 mapping 시스템

## DNS 구성
- 도메인 네임 스페이스(Domain Name Space)
- 네임 서버(Name Server)
- 리졸버(Resolver)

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

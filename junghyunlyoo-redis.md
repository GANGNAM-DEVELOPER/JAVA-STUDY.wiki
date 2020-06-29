## Redis란?
- Remote Dictionary Server의 약자

- 비 관계형 DB인 NoSql에 속하는 In-Memory DB 형태의 시스템

- 주로 RDBMS의 부하를 줄이기 위한 캐시 솔루션으로 사용

## Redis의 특징

- key-value 구조로 데이터를 저장하고 조회

- Memory에 데이터가 저장되기 때문에 시스템이 꺼지면 모든 데이터가 삭제됨. <br>
따라서 데이터를 지속적으로 유지하기 위해 모든 작업을 로그에 기록해서 Disk에 저장한 후<br>
시스템을 구동할 때 로그를 기반으로 데이터를 다시 메모리에 올리는 방식으로 데이터를 Backup한다.

## Redis의 사용 사례
* 캐싱
* 세션 관리(유저의 정보 관리 등)
* 실시간 순위표(sorted set 데이터 사용)
* 대기열(List)
* 채팅(메세지)

## Memcached와 비교한 Redis의 장단점
Redis는 Memcached와 자주 비교된다. 왜냐하면 캐시 솔루션으로써 Memcached가 먼저 등장했고 

그 이후에 Memcached의 단점이 보완된 캐시 솔루션으로 Redis가 등장했기 때문이다.

> Memcached는 2003년 Brad Fitzpatrick에 의해, Redis는 2009년 Salvatore Sanfilippo에 의해 만들어졌다고 한다


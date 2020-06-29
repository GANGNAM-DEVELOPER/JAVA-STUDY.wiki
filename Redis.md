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

|Memcached|Redis|
|------|---|
|다양한 프로그래밍 언어 지원(c, ptyhon, java, etc)|_동일_|
|In Memory Storage|_동일_|
|명료하고 단순|복잡하고 다양한 활용 가능|
|멀티 스레드|싱글 스레드|
|String value 타입 지원|다양한 value 타입 지원|
|Memory에만 데이터 저장 가능|Memory와 Disk에 데이터 저장 가능|
|LRU 알고리즘을 이용하여 Eviction|6가지 방법을 통해 Eviction|
|읽기 전용 데이터 캐싱에 사용|값이 변경되는 데이터 캐싱에 사용|

대부분 Redis가 더 우수해 보인다. 하지만 Redis 사용시 주의할 점이 있다.

Redis는 싱글 스레드이기 때문에 1번에 1개의 명령어만 실행할 수 있다.

이는 Memchached보다 데이터 처리 속도가 떨어지는 이유가 되기도 한다.

또한 RDB(Snapshotting)는 처리 속도가 느린 작업이다. [출처](https://medium.com/@chrisjune_13837/redis-vs-memcached-10e796ddd717)

## Redis의 6가지 Eviction 방법

- **noeviction**: 메모리 제한에 도달하여 클라이언트가 더 많은 메모리를 사용하려 할 때 오류를 리턴

- **allkeys-lru** : 가장 최근에 사용되지 않은 (LRU) 키를 먼저 제거하여, 새 데이터를 위한 공간을 추가

- **volatile-lru** : 가장 최근에 사용되지 않은 (LRU) 키와 만료 집합이있는 키를 먼저 제거하여, 새 데이터 공간을 추가

- **Allkeys-random** : 새 데이터를 추가 할 수 있도록 임의의 키를 제거

- **volatile-random** : 새 데이터를 추가 할 공간을 만들기 위해 무작위 키를 제거 (만료 세트가 있는 키만 제거)

- **volatile-ttl** : 새 데이터를 저장할 공간을 만들기 위해 만료 집합이있는 키만 제거하고 TTL (Short Time to Live) 키를 먼저 제거

[출처](https://postitforhooney.tistory.com/entry/DBRedisRedis%EC%97%90-%EB%8C%80%ED%95%B4%EC%84%9C-%EA%B3%B5%EB%B6%80%ED%95%98%EA%B8%B0-Redis-vs-Ehcache-vs-Memcached-%EB%B9%84%EA%B5%90%ED%95%98%EB%A9%B0-%ED%8C%8C%EC%95%85%ED%95%98%EA%B8%B0)

## value 타입

![](https://t1.daumcdn.net/cfile/tistory/9997FC415EF4AAE601)

| 타입 | 설명 |
| ---------- | :--------- |
| String | 일반적인 문자열로 최대 512Mbyte 길이까지 지원. Text 문자열뿐만 아니라 Integer와 같은 숫자나 JPEG와 같은 Binary 파일까지 저장 가능|
|||
|||
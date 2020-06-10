# JAVA

## JDK, JRE, JVM이란
JVM은 CPU나 운영체제의 종류와 무관하게 실행 가능하다.

JVM은 아래와 같이 주요한 기능들을 제공한다.
- `Loads code` : 작성된 코드를 로드 (읽기)
- `Verifies code` : 코드 검증 및 확인 (문법 검증, 정상적으로 동작하는지 확인)
- `Executes code` : 코드 실행 (실제 머신에서 코드를 실행해 프로그램을 구동)
- `Provides Runtime Environment` : 런타임 환경 제공 (어떠한 장비에서건 구동이 되기 위해 기본 베이스 환경 구축)

**JRE** : Java Runtime Environment. 자바 실행 환경을 의미한다.
JVM을 동작시키는데 필요한 각종 자바 클래스 라이브러리들을 담고 있다.

**JDK** : Java Development Kit = 자바 개발 키트 (JRE + 개발툴)
JRE와 javac 등의 컴파일러, 디버거 등을 포함하는 프로그램이다.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d9c08f8c-c8f0-473d-921e-d9fe45a62065/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200610%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200610T044704Z&X-Amz-Expires=86400&X-Amz-Signature=7c66c05f3158c4138f70e274e08b8f963c0595471617da4c668da7842d696f66&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

JVM과 JRE, JDK의 포함관계를 나타낸 가장 간단하고 이해가 쉬운 그림이다.

`JVM`를 사용하기 위한 라이브러리가 `JRE`이며, 일반적인 자바 프로그램을 실행하기 위해 사용되는것이 `JRE`이다.

`JDK`는 `JRE`를 포함하고 있으며, **컴파일러와 디버거**등이 포함된 버전이다. 개발자라면 JDK를 설치해야한다.

[https://cryptosalamander.tistory.com/4](https://cryptosalamander.tistory.com/4)

## 자바의 메모리 영역에 대해 설명하시오
## 가비지 컬렉터 작동 원리를 설명하시오

# SPRING
## 스프링부트 와 스프링의 차이를 설명하시오
## 스프링의 특징에 대해서 사용 사례를 빗대어 설명하시오
## 스프링의 서비스 추상화란 무엇인지 설명하시오

# 아키텍처
## 객체지향과 절차지향에 차이에 대해 설명하시오
## SOLID 원칙에 대해 아는대로 설명하시오
## 캡슐화에 대해 설명하시오
Netflix OSS
=> EvCache, Hystrix, Spectator, Eureka, Ribbon, Archaius

스프링 클라우드 제공기능
=> Config, Stream, Sleuth, Contract, Eureka, Ribbon, Hystrix

중복되는 내용
=> Eureka, Ribbon, Hystrix
=> netflex에서 제공하는 좋은 기능들을 한겹 싸서 spring cloud에서 제공

Hystrix Circuit Braker

<Hystrix 적용하기>

@HystrixCammand
public void callAPI() {
   restTemplate.getForObject(uri, Object.class)
}

=> 이렇게 호출된다면 함수가 호출되기 전에 어떤 동작을 할까? 
1) 메소드 호출했을 때 interceptor 되어서 이 함수는 누군가의 의해서 대신실행
2) 실행된 결과를 성공 실패로 누군가의 의해서 기록되고 통계를 내어짐
3) 기록된 통계를 통해서 상황별로 조치가 취해짐

=> 서킷이 오픈된다는 의미는 메세지 호출이 차단되는 것을 의미(소모되는 메모리를 차단해버리기 위해)
   * 비정상적인 상태의 서버와 반복적인 호출을 통해서 나의서버가 영향받지 않기 위해 보호조치


기본설정
=> 10초동안 20개 이상의 호출이 발생 했을때 50% 이상의 호출에서 에러가 발생하면 Circuit Open
=> 5초마다 재시도 , 성공시 circuit close됨

관리자 (Hystrix Thread Pool)
통계내는놈 (Circuit Breaker 객체가)

Hystrix 에 서킷브레이킹 단위
@HystrixCammand 적용단위 
=> 동일한 호스트, 비슷한 경로로 전달시 따로따로 적용하는것보다 
동일한 호스트 자체에 거는것이 좋으나? 

다른 함수들을 동일 한 서킷의 영향을 받게 하고 싶다면 @HystrixCammand(commandKey ="ExtDep1")
이런식으로 CommandKey를 넣어주면 됨
=> 동일한 쓰레드풀에서 놀게된다는 의미
=> maxThread 수를 지정함으로써 장애 전파를 막을수 있음
 * 세마포어방식을 사용해서 같은 워커스레드를 사용하는 방식도 있음

Circuit이 오픈됬을때 Fallback 설정으로 호출될 함수를 설정할수 있음.
 
특정 메소드에 대한 timeout을 예측하기가 힘듬.. 
=> resTemplate에 대한 timoutException을 기대하는 것이아니라 서킷 브레이커 자체에 timeout을 설정할수 있음.(default값은 1000ms)
=> 만약에 circuit에 대한 타임아웃을 사용하고 싶지 않다면, 글로벌하게 무시 설정바께 할수 없음.

RIBBON

L4는 비용이 비싸고, 유연성이 떨어짐
로드발랜싱 스킴이 제한적임 라운드로빈, 스티키

=> Client 쪽에 로드 발런싱을 맡길수 있음.
=> 로드발랜싱 스킴은 목적에 맡게 변경이 가능

1. 서버목록 설정방법
1) Configuration을 통한 서버목록설정
2) Discovery를 이용해서 현재 런타임의 동적인 서버동작

2. IRule
1) Simple Round Robin
2) Response Time Weighted - 서버별 응답시간 조절
3) Availability Filter
 - 최근 3번 연속 에러를 발생시킨 서버를 로드발랜싱 대상에서 일정시간동안 제외시킴

3. IPing 
1) 특정서버가 떠있음을 확인
 - 특정 URL 확인
 - 디스커버리를 이용해서 동적으로 적용가능

4. Retry
1) 특정서버로 호출실패시 Retry 횟수 설정가능
2) Exception 발생혹은 HTTP 특정 Status

5. 사용방법

@LoadBalance
@Bean
RestTemplate restTemplate() {
   return new RestTemplate
}
@LoadBalance 이렇게 하는것만으로도 
Client Side Ribbon이 내장되어 사용되어짐

=> Ribbon이 내장되어 잇는 라이브러리(Spring Cloud Feign Client, Zuul Api Gateway)


EUREKA

=> 서버가 동적으로 투입되면 인식해서 서버 목록에 추가되고 빼지는것

@EnableEurekaServer
@EnableEurekaClient

=> 고로 Ribbon 이랑 Eureka랑 같이 써야되는데, Ribbon 에서 서버 목록들을 Eureka가 동적으로 줌

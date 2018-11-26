Spring Integration
* Spring 환경의 어플리케이션에서 가벼운 메시징 기능을 제공
* 특정 어뎁터를 통해서 외부 시스템의 통합을 지원함
* 어뎁터는 고차원의 추상적인 레벨의 리모팅, 메시징, 스케쥴링을 지원
* 궁극적인 목표는 본질적인 생산 코드에서 분리할 수 있는 엔터프라이즈의 통합 솔루션

Spring Cloud Stream
* Spring Integration + Spring Boot의 결합

통합 기능들 중에서
Messaging Middleware를 통합사용하기 위해서 Spring Cloud Stream을 사용

Spring Cloud Stream 에서 제공하는 기본적인 형태의 Binding
```java
public interface Sink {
  String INPUT = "input";

  @Input(Sink.INPUT)
  SubscribableChannel input();
}
```
```java
public interface Source {
    String OUTPUT = "output";

    @Output("output")
    MessageChannel output();
}
```
```java
public interface Processor extends Source, Sink {
}
```
기본코드
```java
@SpringBootApplication
@EnableBinding(Sink.class)
public class VoteRecordingSinkApplication {

  public static void main(String[] args) {
    SpringApplication.run(VoteRecordingSinkApplication.class, args);
  }

  @StreamListener(Sink.INPUT)
  public void processVote(Vote vote) {
      votingService.recordVote(vote);
  }
}
```
=> Sink Binding을 사용할 수 있음
=> 프레임 워크에 신호가 보내짐. 메시징 미들웨어는 Sink.INPUT 채널에 바인딩 된 대상 (즉, 대기열, 주제 등)을 자동으로 만듬.

```
@StreamListener(Sink.INPUT)
public void handle(Person person) {
	System.out.println("Received: " + person);
}
```	
=> 자동의로 Payload를 Person으로 변경할수 있게 함


### 1. Spring Integration
* Spring 환경의 어플리케이션에서 가벼운 메시징 기능을 제공
* 특정 어뎁터를 통해서 외부 시스템의 통합을 지원함
* 어뎁터는 고차원의 추상적인 레벨의 리모팅, 메시징, 스케쥴링을 지원
* 궁극적인 목표는 본질적인 생산 코드에서 분리할 수 있는 엔터프라이즈의 통합 솔루션

### 2. Spring Cloud Stream
* Spring Integration + Spring Boot의 결합

Spring Cloud Stream 에서 제공하는 중에서 Kafka를 적용을 위해 Messaging 기능을 적용

### 3. Concept
![](https://raw.githubusercontent.com/spring-cloud/spring-cloud-stream/master/docs/src/main/asciidoc/images/SCSt-with-binder.png)

* Spring Cloud Stream 애플리케이션은 미들웨어를 추상화한 코어로 구성됨. 응용 프로그램은 Spring Cloud Stream에 의해 입력 및 출력 채널을 통해 외부 메시징 미들웨어와 통신함. 채널은 미들웨어 관련 바인더 구현을 통해 외부 브로커에 연결됨
* 동일한 코드로 다른 middleware를 사용할 수 있음

![](https://raw.githubusercontent.com/spring-cloud/spring-cloud-stream/master/docs/src/main/asciidoc/images/SCSt-overview.png)

* Destination Binders : 외부 메시징 시스템과의 통합을 담당하는 역할
* Destination Bindings : 외부 메시징과 어플리케이션 사이의 브릿지를 제공하는 역할(개발에서 생성해야하는 부분)

### 4. Binding interface 만드는 법
* Spring Cloud Stream에서는 기본적으로 3가지의 Binding interface를 제공

```java
public interface Sink {
  String INPUT = "input";

  @Input(Sink.INPUT)
  SubscribableChannel input();
}
```
=> 단건 Input 용 인터페이스
```java
public interface Source {
    String OUTPUT = "output";

    @Output("output")
    MessageChannel output();
}
```
=> 단건 Output 용 인터페이스
```java
public interface Processor extends Source, Sink {
}
```
=> 단건 Input, Output 용 인터페이스
```java
public interface Barista {
    String baristaInput = "baristaInput";
    String baristaOutput = "baristaOutput";

    @Input
    SubscribableChannel orders();

    @Output
    MessageChannel hotDrinks();

    @Output
    MessageChannel coldDrinks();
}
```
=> Customizing 바인딩 인터페이스(회원파트에서도 대부분의 경우에 Customizing 바인딩 인터페이스 구현필요)


* SubscribableChannel : @Input용 Channel를 생성할 때 return 값(리스너)
* MessageChannel : @Output용 Channel를 생성할 때 사용
* PollableMessageSource : @Input용 Channel를 생성할 때 return 값(polling)

### 5. Destination Binding 과 Binding Interface를 연결하는 법
```java
@SpringBootApplication
@EnableBinding(Barista.class)
public class MyApplication {
	...
}
```
* @EnableBinding : 프레임 워크에 신호가 보내지면, 프레임워크에서는 바인딩을 초기화하고 Messaging Middleware에서는 Processor.INPUT 채널에 바인딩 된 대상을 자동으로 만듬.
* 적용방법 : @EnableBinding(Binding Interface.class)

### 6. Input Channel 연결하는 법
```
EnableBinding(Barista.class)
public class VoteHandler {

  @StreamListener(Barista.baristaInput)
  public void handle(Vote vote) {
   
  }
}
```
* 적용방법 :  @StreamListener(Barista 바인딩 인터페이스가 가진 Input용 채널이름 = "baristaInput")

### 6. Output Channel 연결하는 법
```
EnableBinding(Barista.class)
public class VoteHandler {
  @Autowired
  @Qualifier(Barista.baristaOutput)
  private MessageChannel outputStream;

  public void send(String payload) {
	outputStream.send(MessageBuilder.withPayload(payload).build());
  }
}
```
* 적용방법 :  MessageChannel중에서 "baristaOutput"의 이름을 가진 채널을 가져와서 send를 해줌

### Kafka 설정
★ 여기서 ChannelName은 @Input, @Output의 파라미터로 들어가는 Channel이름을 넣어주어야함
* Producer
```properties
spring.cloud.stream.bindings.<ChannelName>.destination=member
spring.cloud.stream.bindings.<ChannelName>.consumer.headerMode=raw
```

* Consumer
```properties
spring.cloud.stream.bindings.<ChannelName>.destination=member
spring.cloud.stream.bindings.<ChannelName>.group=npart
spring.cloud.stream.bindings.<ChannelName>.consumer.headerMode=raw
spring.cloud.stream.bindings.<ChannelName>.consumer.max-attempts=5
spring.cloud.stream.kafka.bindings.<ChannelName>.consumer.enableDlq=true
spring.cloud.stream.kafka.bindings.<ChannelName>.consumer.auto-bind-dlq=true //auto-bind-dlp는 dlq이름을 error.<topic>.<group>으로 생성해줌
spring.cloud.stream.kafka.bindings.<ChannelName>.consumer.requeue-rejected=true
```

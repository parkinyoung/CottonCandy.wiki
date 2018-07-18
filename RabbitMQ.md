# RabbitMQ 설정
## RabbitMQ Management > Paths 에 있는 경로들이 설정관련 파일
* Config file : TLS, 네트워크(TCP listeners), 인증, 메시지 저장소 세팅, 리소스 제약사항(알람)
* 환경변수 : node name, file/directory location
* rabbitmqctl : rabbitMQ CLI tool
* rabbitmq-plugins : 플러그인 ($RABBIT_MQ/etc/rabbitmq/enabled_plugins 에서 확인가능)
* Runtime Parameters and Policies : 런타임도중 exchages, queues등 변경할수 있음. MQ management에서 관리가능
* rabbitMQ 설정 확인 명령어 : rabbitmqctl environment : [MQ기본설정](https://www.rabbitmq.com/configure.html#config-items)

# RabbitMQ 용어설명
## Simplest MQ
![](https://www.rabbitmq.com/img/tutorials/python-one.png)
### Sender
```java
import com.rabbitmq.client.ConnectionFactory;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.Channel;
```
```java
ConnectionFactory factory = new ConnectionFactory();
factory.setHost("localhost");
Connection connection = factory.newConnection();
Channel channel = connection.createChannel();
```
* Publisher(sender) : 메시지 생산자, RabbitMQ에 메세지를 보내는 주체
* Connection : socket connection, 인증, three-hand-shaking  
* Channel : connection이 이루어진 다음에 실질적으로 통과할 Channel을 생성(rabbitMQ의 대부분 API 여깃음)
```java
channel.queueDeclare(QUEUE_NAME, false, false, false, null);
String message = "Hello World!";
channel.basicPublish("", QUEUE_NAME, null, message.getBytes());
System.out.println(" [x] Sent '" + message + "'");
```
* [Queue](https://www.rabbitmq.com/queues.html) : channel 이 생성된 다음 queue를 만들어야 데이터 전송가능
    * Queue는 없는 것만 생성됨
    * 메세지는 Byte[] 
### Reciver
```java
import com.rabbitmq.client.ConnectionFactory;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Consumer;
import com.rabbitmq.client.DefaultConsumer;
```
```java
ConnectionFactory factory = new ConnectionFactory();
factory.setHost("localhost");
Connection connection = factory.newConnection();
Channel channel = connection.createChannel();

channel.queueDeclare(QUEUE_NAME, false, false, false, null);
System.out.println(" [*] Waiting for messages. To exit press CTRL+C");
```
```java
Consumer consumer = new DefaultConsumer(channel) {
  @Override // Callback 함수
  public void handleDelivery(String consumerTag, Envelope envelope,
                             AMQP.BasicProperties properties, byte[] body)
      throws IOException {
    String message = new String(body, "UTF-8");
    System.out.println(" [x] Received '" + message + "'");
  }
};
channel.basicConsume(QUEUE_NAME, true, consumer);
```
* Consumer(receiver) : 메시지 소비자, RabbitMQ에서 보낸 메세지를 소비하는 주체
    * consumer가 특정 Queue를 사용하기 전에 만들어져 있어야 사용가능하므로 늘 선언 후 사용
## Work Queues
![](https://www.rabbitmq.com/img/tutorials/python-two.png)
* 어떤 무거운 작업이 완료되기 전에 다음 메세지를 전송
* 하나의 작업을 하나의 Worker가 처리
* publisher 하나에 여러개의 consumer(worker) Queue 이름으로 접근.
* rabbitMQ는 round-robbin 방식으로 work를 분배함
```java
channel.basicQos(1); // accept only one unack-ed message at a time (see below)

final Consumer consumer = new DefaultConsumer(channel) {
  @Override
  public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
    String message = new String(body, "UTF-8");

    System.out.println(" [x] Received '" + message + "'");
    try {
      doWork(message);
    } finally {
      System.out.println(" [x] Done");
      channel.basicAck(envelope.getDeliveryTag(), false);
    }
  }
};
boolean autoAck = false;
channel.basicConsume(TASK_QUEUE_NAME, autoAck, consumer);
```
* 기본적으로 MQ는 worker들이 메시지를 받는 순간 Queue에서 message를 삭제함, 그 이후에 worker가 죽는 것은 MQ에서는 관여하지않음
=> [MQ가 제공하는 해결방안](https://www.rabbitmq.com/confirms.html) : Ack 이후에 Queue에서 message를 제거하는방법, Requeue
```java
boolean durable = true;
channel.queueDeclare("hello", durable, false, false, null)
```
* durable 설정은 'hello' Queue가 처음 만들어 질때 설정해야함(MQ은 동일한 Queue이름은 절대로 재성성 X)
* durable 설정은 publisher, consumer 모두에게 필요함.
```java
import com.rabbitmq.client.MessageProperties;

channel.basicPublish("", "task_queue",
            MessageProperties.PERSISTENT_TEXT_PLAIN,
            message.getBytes());
```
* messageType이 MessageProperties.PERSISTENT_TEXT_PLAIN으로 변경
## Publish/Subscribe
* Sender가 Queue에 넣은 메세지를 해당 Queue를 구독중인 모든 Subscriber(consumer)에게 전달
### Exchanges
* RabbitMQ의 중점적인 생각은 Publisher가 직접 Queue로 메세지를 전달하지 못하게 하는것
* Publisher가 메세지를 어느 Queue로 보내야하는지 알필요가 없음
* 중간에 exchange라는 단계를 두어서 Publisher는 exchange에게 전달
* message가 어떻게 다루어져야할지는 exchange type에 의해서 결정됨
* "" exchage 이름이 빈칸일때는 default exchage를 사용하는것
### Exchange Types
#### fanout
* exchage가 알고 있는 모든 Queue에게 메세지를 전달
* routing key를 무시
```java
channel.basicPublish( "logs", "", null, message.getBytes());
```
#### direct(Routing)
![](https://www.rabbitmq.com/img/tutorials/direct-exchange.png)
![](https://www.rabbitmq.com/img/tutorials/direct-exchange-multiple.png)
* routing key값이랑 정확이 일치하는 Queue로 메시지전달

### temporary queues
* producer/consumer 사이에 Queue 이름은 매우 중요한것
* 로그 시스템을 만들때, 일부로그가 아니라 전체로그를 필요로하며, 과거가 아니라 현재의 로그를 요함
* RabbitMQ 에 붙을때 Queue는 refresh 되어야함, Queue 이름 자체를 랜덤으로 짓는것이 좋음.
* consumer와 queue가 끊어진다면 자동적으로 queue는 삭제되어야함.
```java
String queueName = channel.queueDeclare().getQueue();
```
* 랜덤한 Queue이름을 생성(지속적이지 않고, 배타적이고, 자동삭제되는 것)
### bindings
```java
channel.queueBind(queueName, "logs", "");
```
* Queue 랑 exchage를 생성했다면, 이 둘을 연결하는 과정이 필요하고 이걸 binding이라고 함.
### putting it all together
* publisher는 메세지를 exchage에 전달할때, 라우팅키를 전달함.
* channel 연결까지 후에, exchange, queue를 연결하는것은 존재하지않는 exchange에 대한 조회를 막기위함???먼말.. ㅠㅜ
* exchage가 아직 Queue 바인딩 되기전에 들어온 데이터들은 안전하게 날리는 방법이 있음.
![](http://corecode.pe.kr/img/2018_02_04/image0.png)


### Topic
* topic은 하나의 알파벳으로 이루어진 routing_key가 아니라 routing_key의 문자열 목록
* .으로 구분되어진다(stock.usd.nyse / nyse.vmw / quick.orange.rabbit)(255bytes 까지)
* 구분되어지는 모든 문자열들이 일치하는 Queue에 Message 전달
```
 *(star) 는 임의의 하나의 단어가 있어야함
 #(hash) 임의의 단어가 없어도 되고 여려개라도 됨
```
![](https://www.rabbitmq.com/img/tutorials/python-five.png)
#### Sender.java
```java
import com.rabbitmq.client.*;

import java.io.IOException;

public class EmitLogTopic {

    private static final String EXCHANGE_NAME = "topic_logs";

    public static void main(String[] argv)
                  throws Exception {

        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();

        channel.exchangeDeclare(EXCHANGE_NAME, "topic");

        String routingKey = getRouting(argv);
        String message = getMessage(argv);

        channel.basicPublish(EXCHANGE_NAME, routingKey, null, message.getBytes());
        System.out.println(" [x] Sent '" + routingKey + "':'" + message + "'");

        connection.close();
    }
    //...
}
```
#### Receiver.java
```
import com.rabbitmq.client.*;

import java.io.IOException;

public class ReceiveLogsTopic {
  private static final String EXCHANGE_NAME = "topic_logs";

  public static void main(String[] argv) throws Exception {
    ConnectionFactory factory = new ConnectionFactory();
    factory.setHost("localhost");
    Connection connection = factory.newConnection();
    Channel channel = connection.createChannel();

    channel.exchangeDeclare(EXCHANGE_NAME, "topic");
    String queueName = channel.queueDeclare().getQueue();

    if (argv.length < 1) {
      System.err.println("Usage: ReceiveLogsTopic [binding_key]...");
      System.exit(1);
    }

    for (String bindingKey : argv) {
      channel.queueBind(queueName, EXCHANGE_NAME, bindingKey);
    }

    System.out.println(" [*] Waiting for messages. To exit press CTRL+C");

    Consumer consumer = new DefaultConsumer(channel) {
      @Override
      public void handleDelivery(String consumerTag, Envelope envelope,
                                 AMQP.BasicProperties properties, byte[] body) throws IOException {
        String message = new String(body, "UTF-8");
        System.out.println(" [x] Received '" + envelope.getRoutingKey() + "':'" + message + "'");
      }
    };
    channel.basicConsume(queueName, true, consumer);
  }
}
```

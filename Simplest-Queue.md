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
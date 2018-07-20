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
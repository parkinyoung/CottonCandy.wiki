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
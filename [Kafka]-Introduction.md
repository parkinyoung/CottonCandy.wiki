Kafka는 스트리밍 플랫폼

* 주요한 기능 3가지
1. Data이 Stream을 생산하고 구독함(Message Queue랑 유사한 기능을 함)
2. 장애 상황이 발생하더라도 Data의 Stream을 내구성 있게 저장함
3. Data Stream이 발생한 순간 기록함

Kafka는 일반적으로 두종류의 어플리케이션에서 사용됨
1. 시스템 또는 응용 프로그램간에 데이터를 안정적으로 얻는 실시간 스트리밍 데이터 파이프 라인 구축
2. 데이터 스트림을 변환하거나 이에 반응하는 실시간 스트리밍 애플리케이션 구축

Kafka가 어떻게 동작하는지 이해하기 위해서, Bottom up으로 Kafka를 살파보자

Kafka의 컨셉
1. Kafka는 하나이상의 클러스터로 동작, 다수의 데이터센터를 가짐
2. Kafka 클러스터는 Data Stream을 topics이라 불리는 카테고리 안에 저장함
3. Kafka 의 각각의 Data는 key, value, timestamp로 구성되어짐

Kafka는 4개의 주요한 API를 가짐
1. Producer API : 하나이상의 Kafka 토픽에다가 Data Stream을 보냄
2. Consumer API : 하나이상의 Kafka 토픽을 구독함(생산된 Data Stream을 처리함)
3. Streams API : Stream 처리할수 있도록 함. 하나이상의 토픽에서 input Stream을 소비하고 output Stream을 생산함.
효율적으로 input Streams 에서 output Stream으로 전달
4. Connector API : Producer, Consumer가 Kafka topic과 재사용 가능한 연결을 할수 있도록 해줌. 예를 들어, 관계형 데이터베이스에 대한 커넥터는 테이블에 대한 모든 변경 사항을 캡처 할 수 있슴(?????무슨상관)

Kafka 에서 클라이언트와 서버의 커뮤니케이션은 간단하고, 고성능성을 가진 TCP protocol을 사용함. 
이 프로토콜은 버전이 지정되며 이전 버전과의 하위 호환성을 유지함. Kafka는 많은 언어들용 Client를 제공함.

Topics and Logs

Data Stream을 위해 Kafka가 만든 추상개념 topic을 살펴보자
 
topic은 생산된 data의 카테고리임. 카프카의 Topic은 항상 멀티 구독자를 가짐. 즉, topic은 0,1,혹은 다수의 소비자를 가짐

각각의 topic 에서, Kafka 클러스터는 분산된 로그를 아래 보이는것과 같이 유지함
![](https://kafka.apache.org/20/images/log_anatomy.png)

각각의 파티션들은 정렬되있고, 불변의 순서를 가진 Data 
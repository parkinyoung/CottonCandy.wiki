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

각각의 파티션들은 정렬되있고, 지속적으로 붙는 구조화된 커밋 로그 Data 모임임. 불변이고, 순서를 가짐.
각각의 offset이라 불리는 Data들은 시퀀셜한 Id값을 가짐(파티션 안에서 유일한 식별자)

Kafka 클러스터는 보유기간 설정에 따라 모든 생산된 Data를 저장함.(소비되었던지 안되었던지)
예를들어, 만약 보유정책이 2일로 설정되어 있다면, Data가 생성된 후 2일 동안 소비가 가능함, 그 후에는 공간을 free해 버림.
Kafka는 긴 시간동안 저장하는 데이터 사이즈가 크더라도 문제없음
![](https://kafka.apache.org/20/images/log_consumer.png)

사실은, 각 소비자가 로그에서 위치해 있는 곳 혹은 offset 값을 메타데이터로 저장함(각 소비자가 메타데이터를 가짐). offset 값은 소비자에 의해서 다루어짐 : 일반적으로 소비자는 Data를 읽음으로서 선형적으로 메타데이터를 변경함.

소비자에 의해서 위치가 다루어지기 때문에 소비자가 원하는 순서대로 소비를 할수 있음. 예를들어, 구 offset 번호를 초기화하고 지난 Data부터 다시 소비하거나 최근기록까지 뛰어넘기를 해서 "현재"부터 소비를 할 수도 있슴.

이러한 특징의 조합은 Kafka 소비자들은 매우 싸다(??? ㅋㅋㅋ)고 생각할수 있음 : Kafka 클러스터나 다른 소비자들에게 알리지 않고, 가고오고 할수 있음. 예를들어, 다른 소비자들이 소비한 Data의 변경없이 Command Tool을 topic의 "꼬리" Contents에다가 사용할 수 있음.
(좀 더 이해해보자)

로그의 파티션들은 여러 목적을 재공한다.
1. single server에 맞는 사이즈로 확장을 제공함. 각각의 파티션들이 호스트 서버에 맞아야함.
2



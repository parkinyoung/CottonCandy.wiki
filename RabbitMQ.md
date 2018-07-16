## RabbitMQ 설정
### RabbitMQ Management > Paths 에 있는 경로들이 설정관련 파일
* Config file : TLS, 네트워크(TCP listeners), 인증, 메시지 저장소 세팅, 리소스 제약사항(알람)
* 환경변수 : node name, file/directory location
* rabbitmqctl : rabbitMQ CLI tool
* rabbitmq-plugins : 플러그인 ($RABBIT_MQ/etc/rabbitmq/enabled_plugins 에서 확인가능)
* Runtime Parameters and Policies : 런타임도중 exchages, queues등 변경할수 있음. MQ management에서 관리가능
* rabbitMQ 설정 확인 명령어 : rabbitmqctl environment : [MQ기본설정](https://www.rabbitmq.com/configure.html#config-items)



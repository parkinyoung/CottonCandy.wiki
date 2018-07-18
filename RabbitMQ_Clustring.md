# Overview
1. 클러스트링에 필요한것
2. 클러스트 사이에 복제하는 데이터와 그렇지 않은것
3. 클라이언트에게 클러스트링의 의미란
4. 클러스트는 어떻게 구성되어 있는가
5. 클러스트들은 서로 어떻게 인증하는가
6. 노드들이 재시작시 어떻게 다시 붙는가
7. 클러스트 노드를 제거하는 방법

* rabbitMQ의 브로커들은 논리적으로 묶인 얼랭 노드들의 집합
* 각 노드들은 사용자, 가상호스팅, 큐, exchage, 바인딩, 런타임 파라미터를 공유함

# Cluster Formation 
## [클러스터를 구성하는 방법](https://www.rabbitmq.com/cluster-formation.html)
1. config file에 설정하는 방법
2. Declaratively using DNS-based discovery
3. Declaratively using AWS (EC2) instance discovery (via a plugin)
4. Declaratively using Kubernetes discovery (via a plugin)
5. Declaratively using Consul-based discovery (via a plugin)
6. Declaratively using etcd-based discovery (via a plugin)
Manually with rabbitmqctl
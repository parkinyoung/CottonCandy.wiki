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

* 다이나믹하게 클러스트링했다가 제거 했다가 할수 있음

## Cluster Formation Requirements
* 각 클러스터의 노드들을 호스트네임을 해석할줄 알아야함
* 해석순서
```
 DNS records
 Local host files
```
* 제한적인 환경(host설정이 어려운경우)에서 사용하는경우, 얼랭VM을 통해서 머 [설정하는법](http://erlang.org/doc/apps/erts/inet_cfg.html)이 있음
* FQDNs를 사용하기 위해서 Config에 RABBITMQ_USE_LONGNAME 값을 설정하면됨.

## Nodes in a cluster([자세한내용](https://www.rabbitmq.com/ha.html))
* RabbitMQ의 브로커는 모든 노드의 데이터를 복제시킴. 
* 특정 Queue에서 Exception이 발생하더라도 default Node에서 데이터를 가져감
### Nodes are Equal Peers
* 분산시스템중 리더/팔로우어가 구분되어져 있는 것들이 있지만, RabbitMQ는 아님.
* RabbitMQ에서는 모든 노드들이 Peer관계를 가짐/ 동일하다고 생각되어져야함.
* 개인 플러그인들은 특정 노드를 특정한 기간동안에 '특별하다'라고 지정할수 있음.

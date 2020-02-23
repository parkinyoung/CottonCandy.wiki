Spring Cloud Config는 분산 시스템에서 외부화 된 구성을위한 서버 및 클라이언트 측 지원을 제공합니다. 구성 서버를 사용하면 모든 환경에서 응용 프로그램의 외부 속성을 관리 할 수 ​​있습니다. 클라이언트와 서버의 개념은 Spring 환경 및 PropertySource 추상화와 동일하게 매핑되므로 Spring 응용 프로그램에 매우 적합하지만 모든 언어로 실행되는 모든 응용 프로그램과 함께 사용할 수 있습니다. 응용 프로그램이 배포 파이프 라인을 통해 개발에서 테스트 및 프로덕션으로 이동함에 따라 해당 환경 간의 구성을 관리하고 응용 프로그램이 마이그레이션시 실행해야하는 모든 것을 갖출 수 있습니다. 서버 스토리지 백엔드의 기본 구현은 git을 사용하므로 레이블이 지정된 구성 환경 버전을 쉽게 지원할뿐만 아니라 컨텐츠 관리를위한 광범위한 툴링에 액세스 할 수 있습니다. 대체 구현을 쉽게 추가하고 스프링 구성으로 플러그인 할 수 있습니다.
## Quick Start  
* Server 
```
$ cd spring-cloud-config-server
$ mvn spring-boot:run
```
* Server 호출
```
$ curl localhost:8888/foo/development
{"name":"development","label":"master","propertySources":[
  {"name":"https://github.com/scratches/config-repo/foo-development.properties","source":{"bar":"spam"}},
  {"name":"https://github.com/scratches/config-repo/foo.properties","source":{"foo":"bar"}}
]}
```
> * 기본적인 방식은 git clone을 받아서 spring config server를 초기화 시키는데 사용하고, spring config server는 데이터의 endpoint로 json 형태로 property를 제공합니다.

* The HTTP service has resources in the form:
```
/{application}/{profile}[/{label}]
/{application}-{profile}.yml
/{label}/{application}-{profile}.yml
/{application}-{profile}.properties
/{label}/{application}-{profile}.properties
```
> * application : spring.application.name / profile : spring.active.profile / label(optional) 
* Spring Cloud Config 서버는 git 저장소에서 원격 클라이언트 구성을 가져옵니다.
```
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/spring-cloud-samples/config-repo
```
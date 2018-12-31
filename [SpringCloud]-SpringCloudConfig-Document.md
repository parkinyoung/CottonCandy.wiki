## SpringCloudConfig Server 적용
### 1. springCloudConfig Dependency 추가
```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-config-server</artifactId>
</dependency>
```
### 2. @EnableConfigServer로 Config설정 활성화
```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServer {
  public static void main(String[] args) {
    SpringApplication.run(ConfigServer.class, args);
  }
}
```
### 3. 백엔드 타입 설정
```yaml
spring:
  profiles:
    active: git // 어떤 백엔드를 사용할 것인가 (ex. vault, svn, git, jdbc)
```
1) SpringCloudConfig에서 spring.profile.active는 Config서버 백엔드 종류를 설정하는데 사용
2) 다수의 백엔드를 사용하고 싶다면, ','로 구분해서 사용가능
3) 동일한 환경의 백엔드를 여러개 등록해서 사용하고 싶다면, composite이라고 설정해야함 
4) 모든 Default 설정값들은 configserver.yaml 파일에서 가지고 있음

### 3. Git 백엔드 설정
```yaml
spring:
  cloud:
    config:
      server:
        git:
          uri: {GitCloneURL}
          order: {Properties 적용 우선순위}
          ignoreLocalSshSettings: true // 로컬(.ssh)에 있는 설정을 바라보지 않도록 설정 추가
          searchPaths : {Property 파일 가져올 경로}
          privateKey: {ssh 키}
```
=> HTTP 연동을 사용할 경우, username/password 로 인증, SSH 연동을 사용할 경우, SSH 키값으로 인증
### 4. Properties 값조회
```shell
> curl localhost:8888/foo/development
```
``` 
/{application}/{profile}[/{label}]
/{application}-{profile}.yml
/{label}/{application}-{profile}.yml
/{application}-{profile}.properties
/{label}/{application}-{profile}.properties
```
=> 이와같은 URL 경로로 사용하는 Properties파일과 값을 조회할수 있음
1) application : spring.application.name, spring.cloud.config.name
2) profile : spring.active.profile
3) label : spring.cloud.config.label

### 5. Custom 백엔드 연결하기
```java
public class MongodbEnvironmentRepository implements EnvironmentRepository, Ordered { 
        ...	
        @Override public Environment findOne(String application, String profile, String label) {
		String[] profiles = StringUtils.commaDelimitedListToStringArray(profile);
		Environment environment = new Environment("mongo", profiles, "master", null, null);
		Property property = propertyRepository.findOneByProfile(profile);
		Map<String, String> propertiesValueMap = property.getValue();

		environment.add(new PropertySource("text-" + profile + ".xml", propertiesValueMap));
		// 형태는 이런식으로 Environment에 Property파일명과 Property의 Key와 Value값을 넣어주면된다.
                return environment;
	}

	@Override public int getOrder() {
		return order;
	}
}
```
1) EnvironmentRepository : Property 조회 URL이 호출될때마다 수행될 findOne() 구현, extends 받은 구현체의 findOne()가 모두 호출되어 짐
2) Ordered : Properties 적용 우선순위가 필요한 경우 extends, 사용하지 않는 경우, 가장 우선순위가 낮음


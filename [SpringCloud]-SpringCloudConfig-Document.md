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
### 3. Git 백엔드 설정
```yaml
spring:
  profiles:
    active: git // 어떤 백엔드를 사용할 것인가 (ex. vault, svn, git, jdbc)
```
##### 1) SpringCloudConfig에서 spring.profile.active는 Config서버 백엔드 종류를 설정하는데 사용
##### 2) 다수의 백엔드를 사용하고 싶다면, ','로 구분해서 사용가능
##### 3) 
```yaml
spring:
  cloud:
    config:
      server:
        git:
          uri: {GitCloneURL}
          order:  
          ignoreLocalSshSettings: true
          searchPaths : properties-alpha, properties-local
          privateKey: 
```
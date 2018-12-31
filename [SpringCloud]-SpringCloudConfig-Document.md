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
    active: git // 어떤 백엔드를 사용할 것인가
  cloud:
    config:
      server:
        git:
          uri: git@oss.navercorp.com:naverpay-user/naverPayUserConfig.git
          order: 1
          ignoreLocalSshSettings: true
          searchPaths : properties-alpha, properties-local
          privateKey: 
```
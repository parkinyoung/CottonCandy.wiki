### 23. SpringApplication

SpringApplication 클래스는 스프링 어플리케이션을 main()을 통해서 쉽게 시작하는 방법을 제공한다. 많은 상황에서 너는 SpringApplication.run에 권한을 위임할 수 있다.
```java
public static void main(String[] args) {
	SpringApplication.run(MySpringConfiguration.class, args);
}
```
스프링 어플리케이션이 시작할때, INFO 레벨로 많은 어플리케이션 정보를 볼수 있음.
=> [LogLevel변경](https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#boot-features-custom-log-levels)

### 23.1 Stratup Failure
만약 너의 어플리케이션의 시작을 실패한다면, 등록된 FailureAnalyzers가 에러메세지를 찾고 문제를 해결한다. 예를들어, 만약 너가 이미 사용중인 8080 포트로 어플리케이션을 시작하려한다면, 아래와 같은 메세지를 얻을 수 있다.
```
***************************
APPLICATION FAILED TO START
***************************

Description:

Embedded servlet container failed to start. Port 8080 was already in use.

Action:

Identify and stop the process that's listening on port 8080 or configure this application to listen on another port.
```
### 23.2 Customizing the Banner
스프링 어플리케이션 시작시 나오는 배너문구를 Customize 가능 

### 23.3 Customizing SpringApplication
SpringApplication도 Customizing 가능
SpringApplication Construct Arg 에는 @Configuration Classes 및 xml Configuration이 들어감

### 23.4 Fluent Builder API
Spring Context 사이의 관계설정



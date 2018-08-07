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
Spring Context 사이의 관계설정(상송)

### 23.5 Application Events and Listeners
SpringApplication.addListeners(…​) / SpringApplicationBuilder.listeners(…​) 함수를 이용해서 SpringApplication의 특정 이벤트 리스너들을 등록할 수 있음.
* ApplicationStartingEvent : 초기화 작업 및 리스너 등록 이후, ApplicationContext Process 들이 수행되기 직전
* ApplicationEnvironmentPreparedEvent : 환경을 알게 됬을 경우 이후, Context가 생성되기 직전
* ApplicationPreparedEvent : 로드될 빈이 정의된 후, Context가 새로고침이 시작되기 전
* ApplicationStartedEvent : Context가 새로고침 된 후, 어떤 CommandLine 혹은 어플리케이션이 수행되기 전
* ApplicationReadyEvent : 어떤 CommandLine 혹인 어플리케이션이 호출됬을 경우 / 서비스 요청을 받을 수 있는 상태로 인식
* ApplicationFailedEvent : Application 이 시작하다가 exception이 발생했을 경우
이벤트 발생시, 자식 Context 한테로 이벤트 전이가됨

### 23.6 Web Environment
스프링 어플리케이션은 맞는 타입의 ApplicationContext 생성하려한다. WebApplicationType을 결정짓는 알고리즘은 간단하다
* Spring MVC 가 나타나면, AnnotationConfigServletWebServerApplicationContext가 사용됨.
* Spring MVC 가 나타나지 않고, WebFlux가 나타나면, AnnotationConfigReactiveWebServerApplicationContext가 사용됨.
* 나머지는 AnnotationConfigApplicationContext가 사용됨.

### 23.8 Using the ApplicationRunner or CommandLineRunner
```java
import org.springframework.boot.*;
import org.springframework.stereotype.*;

@Component
public class MyBean implements CommandLineRunner {

	public void run(String... args) {
		// Do something...
	}

}
```
ApplicationRunner, CommandLineRunner의 run 은 SpringApplication.run(...) 이 완성되기 전에 호출됨




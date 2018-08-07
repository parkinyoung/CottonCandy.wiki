### 23. SpringApplication

SpringApplication 클래스는 스프링 어플리케이션을 main()을 통해서 쉽게 시작하는 방법을 제공한다. 많은 상황에서 너는 SpringApplication.run에 권한을 위임할 수 있다.
```java
public static void main(String[] args) {
	SpringApplication.run(MySpringConfiguration.class, args);
}
```
스프링 어플리케이션이 시작할때, INFO 레벨로 많은 어플리케이션 정보를 볼수 있음.
[LogLevel변경](https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#boot-features-custom-log-levels)

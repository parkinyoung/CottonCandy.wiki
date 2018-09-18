1) Stereotype Annotation : 스프링 안에서의 역할을 표시해주는 어노테이션
```
Component, Controller, Service, Repository
```
2) @RestController : Web 요청이 들어올때, Spring에 의해서 핸들링됨, 결과값을 Return 할때, Spring에게 Rendering을 요청함
3) @RequestMapping : '/'를 기준으로 Spring에게 라우팅 정보를 알려주는 어노테이션
4) @EnableAutoConfiguration : 추가된 dependency들을 보고 스프링에서 필요한 설정을 자동으로 해줌
```
예를들어 spring-boot-starter-web에 dependency가 있으면, 
스프링에서 웹어플리케이션이구나 하고 자동으로 웹관련 설정을을 해줌
starter랑 궁합이 잘맞게 설계됬지만 두가지 컨셉이 딱 묶여있는 것은 아님
jar 디펜던시를 자유롭게 할수 있으며, Autoconfigure를 하는 것이 최선의 방안
```
5) @SpringBootApplication
```
 @EnableAutoConfiguration, @ComponentScan(Spring에서 찾는 모든 것의 기준 패키지), @Configuration 
 어노테이션을 합친것
```
=> 기본적으로 스프링부트를 사용하려는 개발자면 기본적으로 필요한 설정들이므로
spring-boot-starter-parent 의 Default 값

- Java 1.8
- UTF-8 source-encoding
- spring-boot-dependencies 상속
- repackage goal 설정
- resource filtering 리소스 경로 설정
- plugin 설정(exec plugin, Git commit ID, shade)
- profile 에 따른 properties 설정
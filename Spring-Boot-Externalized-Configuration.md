### Externalized Configuration
https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html
#### 설정가능한 형태 
 * Properties files
 * YAML files
 * 환경변수
 * Command line Argument
#### Bean 에 Configuration을 주입하는 형태
 * @Value를 이용해서 스프링 환경변수에 접근하는 방법
 * @ConfigurationProperties를 이용해서 바운드 설정하고 사용하는법
=> 두개 동시에 쓰면 어케 되지? 

#### Bean 순서 있게 로드하는 방법
 * @PropertySource

#### 기본 프로포티 로드 순서
 * Devtools global settings properties on home directory (~/.spring-boot-devtools.properties.)
 * 테스트 클래스 파일 위에 (@TestPropertySource)
 * 테스트 클래스 파일 위에 (@SpringBootTest#properties) 
 * Command Line Argument
 * SPRING_APPLICATION_JSON 환경변수나 시스템 프로포티즈에 있는 값
 * ServletConfig 초기화 변수
 * ServletContext 초기화 변수
 * JNDI attributes from java:comp/env ?? => 이건 어케 설정하는것인가..
 * java System Properties (System.getProperties())
 * 
 

 

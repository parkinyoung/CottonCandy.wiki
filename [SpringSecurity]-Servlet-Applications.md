## Servlet Applications
표준 서블릿 필터를 사용. 어떤 서블릿 컨테이너안에서 동작하는 어플리케이션이라도 사용할 수 있음.
더 구체적으로, Spring Security를 ​​이용하기 위해 서블릿 기반 애플리케이션에서 Spring을 사용할 필요는 없음.

## 8. HelloSpringSecurity
### 8.3. Spring Boot Auto Configuration
* springSecurityFilterChain 을 디폴트 빈으로 생성함. 
(애플리케이션 URL 보호, 제출 된 사용자 이름 및 비밀번호 유효성 검증, 로그 양식으로 경로 재 지정 등)
* UserDetailService 빈을 생성 (User의 Username, 랜덤으로 생성된 비밀번호가 Console 로그로 찍힘)
* 모든 요청을 springSecurityFilterChain에 연결되도록 함.

#### 스프링 시큐리티 특징
* 어플리케이션과 사용자의 인터렉션마다 인증이 요구됨
* 기본적인 로그인 폼이 제공됨
* Username과 Password가 콘솔에 찍힘
* BCrypt를 이용해서 비밀번호 저장함
* CSRF 공격 보호
* 세션 고정 공격 보호
* ServletAPI함수제공
```
HttpServletRequest#getRemoteUser()
HttpServletRequest.html#getUserPrincipal()
HttpServletRequest.html#isUserInRole(java.lang.String)
HttpServletRequest.html#login(java.lang.String, java.lang.String)
HttpServletRequest.html#logout()
```

## 9. Servlet Security: The Big Picture
## 9.1. A Review of Filters
스프링 시큐리티 서블릿은 서블릿의 필터를 기본으로 기능제공함. 그래서 필터의 역할을 찾아보는 것이 기본적으로 도움이 됨.
![](https://docs.spring.io/spring-security/site/docs/5.3.3.BUILD-SNAPSHOT/reference/html5/images/servlet/architecture/filterchain.png)

1. 클라이언트는 어플리케이션에 요청을 보냄
2. 컨테이너는 Filter를 포함하고 있는 FilterChain을 생성함
3. Servlet은 HttpServletRequest객체를 requestController 로 넘김
4. Servlet은 DispatcherServlet instance
5. Servlet은 하나의 HttpServletRequest / HttpServletResponse를 다룸

## 9.2. DelegatingFilterProxy
* DelegatingFilterProxy : ServletContainer 라이프사이클, SpringContext 라이프사이클사이의 다리역할을하는  Filter, 스프링 빈을 인지하지는 못함

## 9.3. FilterChainProxy
* SecurityFilterChain을 포함함.
* DelegatingFilterProxy로 랩핑되어있음.

## 9.4 SecurityFilterChain
* FilterChainProxy 에 의해서 사용되어지며, 이 요청에대해서 어떤 스프링 시큐리티 필터를 사용할지를 결정
* SecurityFilterChain 안에 들어있는 SecurityFilter들은 빈으로 구성
* FilterChainProxy에 의해서 등록되어 진다.
* FilterChainProxy 는 스프링 시큐리티 서블릿의 시작점을 알수 있음 => 스프링 시큐리티 서블릿 트러블 슈팅이 필요하다고 하면, FilterChainProxy에다가 디버깅 포인트를 넣으면 됨
* FilterChainProxy 스프링 시큐리티 사용의 중심이고 옵셔널이 아니다. 스프링 시큐리티의 HttpFirewall를 제공한다.
* SecurityFilterChain은 URL를 기준으로 호출되어진다. FilterChainProxy는 HttpServletRequest의 어느값이든 기준으로 호출될 Filter를 결정할 수 있다.
* FilterChainProxy는 어떤 SecurityFilterChain을 호출할지 구분한다.(multipleSecurityFilterChain을 사용할 수 있음)
=> 최초에 조건에 맞는 FilterChain만이 호출됨.

## SecurityFilters
Ordering:
````
ChannelProcessingFilter
ConcurrentSessionFilter
WebAsyncManagerIntegrationFilter
SecurityContextPersistenceFilter
HeaderWriterFilter
CorsFilter
CsrfFilter
LogoutFilter
OAuth2AuthorizationRequestRedirectFilter
Saml2WebSsoAuthenticationRequestFilter
X509AuthenticationFilter
AbstractPreAuthenticatedProcessingFilter
CasAuthenticationFilter
OAuth2LoginAuthenticationFilter
Saml2WebSsoAuthenticationFilter
UsernamePasswordAuthenticationFilter
ConcurrentSessionFilter
OpenIDAuthenticationFilter
DefaultLoginPageGeneratingFilter
DefaultLogoutPageGeneratingFilter
DigestAuthenticationFilter
BearerTokenAuthenticationFilter
BasicAuthenticationFilter
RequestCacheAwareFilter
SecurityContextHolderAwareRequestFilter
JaasApiIntegrationFilter
RememberMeAuthenticationFilter
AnonymousAuthenticationFilter
OAuth2AuthorizationCodeGrantFilter
SessionManagementFilter
ExceptionTranslationFilter
FilterSecurityInterceptor
SwitchUserFilter
```
## 9.6. Handling Security Exceptions
ExceptionTranslationFilter로 AccessDeniedException, AuthenticationException
을 Custom HttpResponse로 변경해서 올릴수 있음
![](https://docs.spring.io/spring-security/site/docs/5.3.3.BUILD-SNAPSHOT/reference/html5/images/servlet/architecture/exceptiontranslationfilter.png)


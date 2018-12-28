 - ApplicationContext의 포함되 있는 Bean의 
 - EndPoint를 Enabled/Disabled 할 것이냐.
=> 기본적으로 actuator/shutdown 을 제외하고 나머지는 enabled 상태임
```
management.endpoints.enabled-by-default=false //모든 Actuator의 Endpoint의 Enabled의 기본 상태설정
management.endpoint.<endpoint>.enabled //특정 Endpoint enabled의 여부를 설정

```
 - Enabled한 EndPoint를 외부로(HTTP)로 노출할 것이냐. 
=> JMX는 기본 Enabled/ Web은 기본 Disabled
```
management.endpoints.jmx.exposure.exclude
management.endpoints.jmx.exposure.include
// jmx 통신 endpoint 노출 설정 ',' 구분해서 endpoint 목록 사용하면 됨

management.endpoints.web.exposure.exclude
management.endpoints.web.exposure.include
// http 통신 endpoint 노출 설정 ',' 구분해서 endpoint 목록 사용하면 됨
```
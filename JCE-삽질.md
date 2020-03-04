1. spring cloud config 를 적용하면서 특정 property 값을 암호화하고 싶으면 아래 과정을 거쳐야함.
[적용](https://cloud.spring.io/spring-cloud-config/reference/html/#_encryption_and_decryption)

2. 적용하기 위해서는 동작하는 java 환경에 JCE가 설치되어 있어야한다.
- 오라클 JDK이고, JDK 9 이하인경우에는 기본 jre/lib 없어서, JAR파일 직접 넣어주어야함
- OpenJDK인 경우, JDK 1.5_151 이상버전에서는 기본적으로 JAR파일을 가지고 있음 

3. 직접등록하는 방법
- [JAR파일 다운로드](https://zamezzz.tistory.com/135)
- crypto.policy 값 unlimited로 변경
```java
Security.setProperty("crypto.policy", "unlimited");
```
```
<java-home>/lib/security/java.security 파일을 열어 826번째 줄에서
 crypto.policy=unlimited
의 주석 처리 부분을 제거
```
> * JDK 1.8_151 버전이상에서도 기본값이 unlimited이기는 하지만 파일로 JAR 파일을 다시 넣는 경우에는 Default값이 limited이므로, 안전을 위해서 설정을 해주는것이 좋다
> * $JAVA_HOME/jre/lib/security/java.security 파일에 해당 값이 무슨의민지 설명되어 있음(참고)

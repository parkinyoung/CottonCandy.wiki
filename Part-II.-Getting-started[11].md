### 11. Developing your first Spring Boot application

Spring의 핵심 기능 중 일부를 강조하는 간단한 "Hello World!"웹 애플리케이션을 Java로 개발해 보겠습니다. 대부분의 IDE가 Maven을 지원하기 때문에 Maven을 사용하여이 프로젝트를 빌드 할 것이다.

★ spring.io 웹 사이트에는 Spring Boot를 사용하는 많은 "Getting Started"안내서가 있습니다. 특정 문제를 해결하려는 경우 먼저 확인하십시오.
start.spring.io로 이동하여 종속성 검색기에서 웹 스타터를 선택하여 아래 단계를 바로 수행 할 수 있습니다. 이렇게하면 자동으로 새로운 프로젝트 구조가 생성되므로 즉시 코딩을 시작할 수 있습니다. 자세한 내용은 설명서를 확인하십시오.

시작하기 전에 유효한 Java 및 Maven 버전이 설치되어 있는지 확인하기 위해 터미널을 엽니다.
```
$ java -version
java version "1.8.0_102"
Java(TM) SE Runtime Environment (build 1.8.0_102-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)
```
```
$ mvn -v
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T16:41:47+00:00)
Maven home: /usr/local/Cellar/maven/3.3.9/libexec
Java version: 1.8.0_102, vendor: Oracle Corporation
```
#### 11.2 Adding classpath dependencies
Spring Boot는 클래스 패스에 항아리를 쉽게 추가 할 수있게 해주는 많은 "Starter"를 제공합니다. 샘플 애플리케이션은 POM의 부모 섹션에서 이미 spring-boot-startter-parent를 사용하고 있습니다. spring-boot-startter-parent는 유용한 Maven 기본값을 제공하는 특수 시작 프로그램입니다. 또한 "blessed"종속성에 대한 버전 태그를 생략 할 수 있도록 종속성 관리 섹션을 제공합니다.

Spring Boot 또는 Spring 을 시작하는 사람이라면 이 섹션을 읽어보십시오! 여기서 우리는 기본적인 "what?", "how?"및 "why?" 질문의 답을
 얻을 수 있습니다. Spring Boot에 대한 소개는 설치 방법과 함께 제공됩니다. 그런 다음 첫 번째 Spring Boot 애플리케이션을 빌드하고 몇 가지 핵심 원칙을 논의합니다.
### 8. Introducing Spring Boot
Spring Boot를 사용하면 독립 실행 형, 프로덕션 급 Spring 기반 응용 프로그램을 쉽게 만들 수 있습니다. 우리는 Spring 플랫폼 및 써드 파티 라이브러리에 대해 의견을 개진하여 최소한의 자원으로 시작할 수 있습니다. 대부분의 Spring Boot 애플리케이션은 Spring 구성이 거의 필요하지 않습니다.

Spring Boot를 사용하여 'java -jar' 또는보다 전통적인 war 배포를 사용하여 시작할 수있는 Java 응용 프로그램을 만들 수 있습니다. 또한 "spring scripts"를 실행하는 명령 줄 도구도 제공합니다.

우리의 주요한 목적은
* 모든 Spring 개발을위한 빠르고 광범위하게 접근 할 수있는 시작 경험을 제공.
* 독창적 인 태도로 의견을 말하고, 하지만 요구 사항이 논점에서 벗어나기 시작하면 고려하지 않음.
* 대규모 프로젝트 (예 : 임베디드 서버, 보안, 메트릭, 상태 확인, 외부화 된 구성)에 공통적인 다양한 비 기능을 제공.
* 코드 생성이나 XML 구성에 대한 요구사항이 없음.

### 9. System Requirements
요구조건(Spring Boot 1.5.6 RELEASE) : Java7, Spring Framwork 4.3.10.RELEASE, Maven 3.2, Gradle 2.9
부가적인 설정을 추가하면 Java6에서도 사용가능

#### 9.1 Servlet containers
```
Tomcat 8(Java 7+), Tomcat 7(Java 6+)
Jetty 9.3(Java 8+), Jetty 9.2(Java 7+), Jetty 8(Java 6+), Undertow 1.3(Java 7+)
```

### 10. Installing Spring Boot
스프링 부트는 고전적인 Java 개발 도구와 함께 사용하거나 명령 줄 도구로 설치할 수 있습니다. 그럼에도 불구하고 Java SDK v1.6 이상이 필요합니다. 시작하기 전에 현재 Java 설치를 확인해야합니다.
```
java -version
```
자바 개발을 처음 접했거나 스프링 부트를 시험하기를 원한다면 먼저 스프링 부트 CLI를 시도해보십시오. 그렇지 않으면 고전적인 설치 지침을 읽으십시오.

★ Java 1.6으로도 사용할 수 있지만 되도록 최신버전을 쓰도록 하자.

#### 10.1 Installation instructions for the Java developer
Spring 부트는 표준 Java 라이브러리와 같은 방법으로 사용할 수 있습니다. classpath에 적절한 spring-boot - *. jar 파일을 포함하기 만하면됩니다. 스프링 부트는 특별한 도구 통합을 필요로하지 않으므로 IDE 또는 텍스트 편집기를 사용할 수 있습니다. Spring Boot 애플리케이션에는 특별한 것이 없으므로 다른 Java 프로그램처럼 실행하고 디버깅 할 수 있습니다.

Spring Boot jar를 복사 할 수는 있지만 종속성 관리를 지원하는 빌드 도구 (예 : Maven 또는 Gradle)를 사용하는 것이 좋습니다.

##### 10.1.1 Maven installation

Spring Boot는 Apache Maven 3.2 이상과 호환됩니다. Maven을 아직 설치하지 않았다면 maven.apache.org의 지침을 따를 수 있습니다.

★ 많은 운영 체제에서 Maven은 패키지 매니저를 통해 설치할 수 있습니다. OSX Homebrew 사용자라면 brew install maven을 사용해보십시오. 우분투 사용자는 sudo apt-get install을 실행할 수 있습니다.


스프링 부트 의존성은 org.springframework.boot groupId를 사용합니다. 일반적으로 Maven POM 파일은 spring-boot-startter-parent 프로젝트를 상속 받아 종속성을 하나 이상의 "Starters"에 선언합니다. Spring Boot는 또한 실행 가능한 jar를 생성하기위한 선택적인 Maven 플러그인을 제공합니다.


일반적인 pom.xml 파일은 다음과 같습니다.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>myproject</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <!-- Inherit defaults from Spring Boot -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.0.0.BUILD-SNAPSHOT</version>
    </parent>

    <!-- Add typical dependencies for a web application -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    <!-- Package as an executable jar -->
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

    <!-- Add Spring repositories -->
    <!-- (you don't need this if you are using a .RELEASE version) -->
    <repositories>
        <repository>
            <id>spring-snapshots</id>
            <url>http://repo.spring.io/snapshot</url>
            <snapshots><enabled>true</enabled></snapshots>
        </repository>
        <repository>
            <id>spring-milestones</id>
            <url>http://repo.spring.io/milestone</url>
        </repository>
    </repositories>
    <pluginRepositories>
        <pluginRepository>
            <id>spring-snapshots</id>
            <url>http://repo.spring.io/snapshot</url>
        </pluginRepository>
        <pluginRepository>
            <id>spring-milestones</id>
            <url>http://repo.spring.io/milestone</url>
        </pluginRepository>
    </pluginRepositories>
</project>
```

★ pring-boot-startter-parent는 Spring Boot를 사용하는 좋은 방법이지만, 항상 적합한 것은 아닙니다. 때로는 다른 상위 POM에서 상속해야 할 수도 있고, 기본 설정이 마음에 들지 않을 수도 있습니다. 가져 오기 범위를 사용하는 대체 솔루션은 13.2.2 절. "부모 POM없이 스프링 부트 사용"을 참조하십시오.

##### 10.1.1 Gradle installation

Spring Boot는 Gradle 4와 호환됩니다. 아직 Gradle이 설치되어 있지 않은 경우 www.gradle.org/의 지침을 따르십시오.

Spring Boot 의존성은 org.springframework.boot 그룹을 사용하여 선언 할 수있다. 일반적으로 프로젝트는 종속성을 하나 이상의 "시작"으로 선언합니다. Spring Boot는 의존성 선언을 단순화하고 실행 가능한 jar를 생성하는 데 사용할 수있는 유용한 Gradle 플러그인을 제공합니다.

```
★ Gradle Wrapper

Gradle Wrapper는 프로젝트를 구축해야 할 때 Gradle을 "획득"하는 좋은 방법을 제공합니다. 
빌드 프로세스를 시작하기 위해 코드와 함께 커밋하는 작은 스크립트 및 라이브러리입니다. 
자세한 내용은 docs.gradle.org/4.0.2/userguide/gradle_wrapper.html을 참조하십시오
```
다음은 일반적인 build.gradle 파일입니다.

```gradle
buildscript {
    repositories {
        jcenter()
        maven { url 'http://repo.spring.io/snapshot' }
        maven { url 'http://repo.spring.io/milestone' }
    }
    dependencies {
        classpath 'org.springframework.boot:spring-boot-gradle-plugin:2.0.0.BUILD-SNAPSHOT'
    }
}

apply plugin: 'java'
apply plugin: 'org.springframework.boot'
apply plugin: 'io.spring.dependency-management'

jar {
    baseName = 'myproject'
    version =  '0.0.1-SNAPSHOT'
}

repositories {
    jcenter()
    maven { url "http://repo.spring.io/snapshot" }
    maven { url "http://repo.spring.io/milestone" }
}

dependencies {
    compile("org.springframework.boot:spring-boot-starter-web")
    testCompile("org.springframework.boot:spring-boot-starter-test")
}
```

#### 10.2 Installing the Spring Boot CLI

Spring Boot CLI는 Spring을 사용하여 신속하게 프로토 타입을 작성하려는 경우 사용할 수있는 명령 행 도구입니다. 그것은 Groovy 스크립트를 실행할 수 있도록합니다. 즉, 코드가 그리 많지 않은 익숙한 Java 형식의 구문을 사용합니다.

Spring Boot로 작업하기 위해 CLI를 사용할 필요는 없지만 Spring 애플리케이션을 지상에서 꺼내는 가장 빠른 방법입니다.

##### 10.2.1 Manual installation

Spring 소프트웨어 저장소에서 Spring CLI 배포본을 다운로드 할 수있다.
* [spring-boot-cli-2.0.0.BUILD-SNAPSHOT-bin.zip](http://repo.spring.io/snapshot/org/springframework/boot/spring-boot-cli/2.0.0.BUILD-SNAPSHOT/spring-boot-cli-2.0.0.BUILD-SNAPSHOT-bin.zip)
* [spring-boot-cli-2.0.0.BUILD-SNAPSHOT-bin.tar.gz](http://repo.spring.io/snapshot/org/springframework/boot/spring-boot-cli/2.0.0.BUILD-SNAPSHOT/spring-boot-cli-2.0.0.BUILD-SNAPSHOT-bin.tar.gz)

다운로드가 끝나면 압축을 푼 보관 파일에서 INSTALL.txt 지침을 따릅니다. 요약하면 .zip 파일의 bin / 디렉토리에 스프링 스크립트 (Windows 용 spring.bat)가 있거나 .jar 파일과 함께 java -jar를 사용할 수 있습니다 (이 스크립트는 클래스 경로 가 올바르게 설정되어 있는지 확인하십시오).

##### 10.2.2 Installation with SDKMAN!

SDKMAN! (The Software Development Kit Manager)는 Groovy 및 Spring Boot CLI를 포함한 다양한 바이너리 SDK의 여러 버전을 관리하는 데 사용할 수 있습니다. SDKMAN을 구입하십시오! sdkman.io에서 Spring Boot를 설치하십시오.

```
$ sdk install springboot
$ spring --version
Spring Boot v2.0.0.BUILD-SNAPSHOT
```

CLI 기능을 개발하고 방금 만든 버전에 쉽게 액세스하려면 다음 추가 지침을 따르십시오.

```
$ sdk install springboot dev /path/to/spring-boot/spring-boot-cli/target/spring-boot-cli-2.0.0.BUILD-SNAPSHOT-bin/spring-2.0.0.BUILD-SNAPSHOT/
$ sdk default springboot dev
$ spring --version
Spring CLI v2.0.0.BUILD-SNAPSHOT
```
이렇게하면 dev 인스턴스라는 스프링의 로컬 인스턴스가 설치됩니다. 그것은 당신의 타겟 빌드 위치를 가르키므로 스프링 부트를 재 빌드 할 때마다 스프링이 최신 상태가됩니다.

```
$ sdk ls springboot

================================================================================
Available Springboot Versions
================================================================================
> + dev
* 2.0.0.BUILD-SNAPSHOT

================================================================================
+ - local version
* - installed
> - currently in use
================================================================================
```

##### 10.2.3 OSX Homebrew installation

Mac을 사용하고 Homebrew를 사용하는 경우 Spring 부팅 CLI를 설치하기 위해 필요한 모든 작업은 다음과 같습니다.
```
$ brew tap pivotal/tap
$ brew install springboot
```

Homebrew는 / usr / local / bin에 spring을 설치합니다.

##### 10.2.4 MacPorts installation

Mac을 사용하고 MacPorts를 사용하는 경우 Spring Boot CLI를 설치하기 위해해야 ​​할 일은 다음과 같습니다.
```
$ sudo port install spring-boot-cli
```
##### 10.2.5 Command-line completion

Spring Boot CLI는 BASH 및 zsh 쉘에 대한 명령 완료를 제공하는 스크립트와 함께 제공됩니다. 임의의 쉘에서 스크립트 (spring이라고도 함)를 제공하거나 개인용 또는 시스템 전체 bash 완료 초기화에 넣을 수 있습니다. 데비안 시스템에서 시스템 전체의 스크립트는 / shell-completion / bash에 있고 그 디렉토리의 모든 스크립트는 새로운 쉘이 시작될 때 실행됩니다. 수동으로 스크립트를 실행하려면 다음과 같이하십시오. SDKMAN을 사용하여 설치 한 경우!

```
$ . ~/.sdkman/candidates/springboot/current/shell-completion/bash/spring
$ spring <HIT TAB HERE>
  grab  help  jar  run  test  version
```

##### 10.2.6 Quick start Spring CLI example

다음은 설치를 테스트하는 데 사용할 수있는 아주 간단한 웹 응용 프로그램입니다. app.groovy라는 파일을 만듭니다.
```java
@RestController
class ThisWillActuallyRun {

    @RequestMapping("/")
    String home() {
        "Hello World!"
    }

}
```

그런 다음 쉘에서 간단히 실행하십시오
```
$ spring run app.groovy
```

즐겨 찾는 웹 브라우저에서 localhost : 8080을 열면 다음과 같은 결과가 출력됩니다.
```
Hello World!
```

#### 10.3 Upgrading from an earlier version of Spring Boot

스프링 부트의 이전 버전에서 업그레이드하는 경우 프로젝트 위키에서 호스팅되는 "릴리스 노트"를 확인하십시오. 업그레이드 지침은 각 릴리스의 "새롭고 주목할만한"기능 목록과 함께 제공됩니다.

기존 CLI 설치를 업그레이드하려면 해당 패키지 관리자 명령 (예 : brew upgrade)을 사용하거나 CLI를 수동으로 설치 한 경우 PATH 환경 변수를 업데이트하여 이전 참조를 제거하는 것을 기억하는 표준 지침을 따르십시오.
<img src="https://user-images.githubusercontent.com/8326293/38185833-f0f4efca-368a-11e8-8d48-4558b7b83a58.png" width="450" height="300"></img>

### 1. JVM(Java Virtual Machine : 자바가상머신)
#### 1) 특징
* 자바 바이너리 파일(.class)파일 실행
* 플랫폼에 의존적
* 컴파일된 바이너리 코드는 어떤 JVM에서도 동작시킬수 있음
#### 2) 역할
* 바이너리 코드 읽고, 검증하고, 실행


<img src="https://upload.wikimedia.org/wikipedia/commons/d/dd/JvmSpec7.png" width="600" height="400"></img>
### 2. JRE(Java Runtime Environment : 자바실행환경)
#### 1) 특징
* 물리적으로 존재하는 JVM을 구현하는 역할
* JVM이 Class 파일을 실행하기 위해 필요한 라이브러리 파일을 가지고 있음
* JVM + 자바 클래스 라이브러리

<img src="http://cfile3.uf.tistory.com/image/2160F24D58E0D317361D71" width="300" height="350"></img>
### 2-1. 자바 클래스 로더
#### 1) 특징
* 자바 클래스 로더는 라이브러리를 위치시키고 내용물을 읽으며 라이브러리들 안에 포함된 클래스들을 메모리에 올리는 역할을 함
* 3개의 클래스 로드
```
 1. 부트스트랩 클래스 로더 : JAVA_HOME/jre/lib에 위치한 자바 핵심 라이브러리 로드, 이 클래스로더는 네이티브 코드로 작성
 2. 확장 클래스 로더 : JAVA_HOME/jre/lib/ext 위치 하거나 java.ext.dirs 시스템 속성에 지정된 기타 디렉터리에 코드 로드
 3. 시스템 클래스 로더 : java.class.path 에 지정되고 CLASSPATH 환경변수에 매핑됨
```

### 3. JDK(Java Development Kit : 자바개발도구)
#### 1) 특징
* JRE + 개발에 필요한 도구(실행파일)
* JDK 실행파일
```
 * javac : 자바 컴파일러, 자바소스코드를 바이트코드로 컴파일([EX]javac Hello.java)
 * java : 자바 인터프리터, 바이트코드를 해석하고 실행([EX]java Hello)
 * javap : 역어셈블러, 컴파일된 클래스파일을 원래의 자바소스로 변환([EX]javap Hello > Hello.java)
 * javadoc : 자바문서생성기, 소스파일에 있는 주석을 이용하여 Java API문서와 같은 형식의 문서를 자동생성
 * jar : jar 파일로 압축하거나 해제(압축 : jar cvf Hello.jar Hello1.class Hello2.class / 해제 : jar xvf Hello.jar)
```
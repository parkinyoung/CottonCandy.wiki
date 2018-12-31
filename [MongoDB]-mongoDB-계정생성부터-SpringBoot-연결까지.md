## MongoDB계정연동
### 1. MongoDB 계정생성
```shell
use admin
> db.createUser({user: "{ID}", pwd: "{PASSWORD}", roles:["root"]})
```
#### 1-1. 간단한 MongoDB 명령어
```shell
show dbs; // 데이터베이스 목록 노출

use {databaseName}  
db.dropDatabase(); // 데이터베이스 제거 
```
### 2. 계정으로 MongoDB 접속 방법
```shell
.mongo localhost:{PORT} -u "{ID}" -p "{PASSWORD}" --authenticationDatabase "{AuthenticationDB}"
```
=> 계정으로 접속하기 위해서는 인증정보를 가진 DB명을 명시글 해야한다.

### 3. MongoDB Config에 인증 사용을 Enable로 변경
[MongoConfiguration문서](https://docs.mongodb.com/manual/reference/configuration-options/)
```yaml
security:
  authorization: enabled
```
=> 이걸 명시하지 않으면 인증하지 않은 사용자도 DB로 접근이 가능함

## MongoDB 스프링부트 연동
### 1. Dependency 추가 
```xml
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
  </dependency>
```
### 2. MongoTemplete 객체생성
#### 1.1 SpringDataMongoDB 기본 객체 사용을 통한 MongoTemplete생성 
```yaml
spring:
  data:
    mongodb:
      username: {ID}
      password: {PASSWORD}
      authentication-database: {계정인증 데이터베이스} 
      database: {접근 데이터베이스}
      host: {DB HOST}
      port: {DB PORT}
```
=> Mongo 관련 기본 Configuration은 MongoPropertie.java에 설정되어있음/ MongoTemplete을 자동으로 생성

#### 1.2 SpringDataMongoDB 커스텀 객체 사용을 통한 MongoTemplete생성
```java
 public class MongoConfig extends AbstractMongoConfiguration { ... }
```
=> AbstractMongoConfiguration extends를 받고, override를 받아서 구현
```java
	@Override public MongoClient mongoClient() {
		ServerAddress address = new ServerAddress({HOST}, {PORT});
		MongoCredential credential = MongoCredential.createCredential({ID}, {AuthenticationDB}, {PASSWORD}.toCharArray());
		MongoClientOptions options = MongoClientOptions.builder().build();
		return new MongoClient(address, credential, options);
	}

	@Override protected String getDatabaseName() {
		return {접근 데이터베이스};
	}
```
## 5. Features
스프링 시큐리티는 인증, 인가, 공격상황에 대한 방어에 대한 포괄적인 지원을 제공한다. 
간단하게 다른 라이브러리들을 통합적으로 사용할 수 있는 기능 제공한다.

## 5.1 Authentication(인증)
인증은 어떤 사용자가 어떤 리소스에 접근하려고 시도하는지 확인.
일반적인 확인방법은 아이디 비밀번호가 있음.

### 5.1.1 Authentication Support
Servlet, WebFlux 두가지 지원

### 5.1.2 Password Storage
PasswordEncoder 인터페이스 : 시큐어하게 비밀번호를 저장할 수 있게 도와줌
PasswordEncoder는 단방향 변환이므로 양방향에서는 사용할 수 없음

#### Password Storage History
첨엔 걍 디비에 생 비밀번호를 저장, 디비 직접접근은 권한이 필요하므로 불가능. 
=> SQL Injection 같은 공격으로 대량의 비밀번호 노출.
그래서 단방향 해쉬코드(SHA-256) 같은결로 변환 저장.
=> Rainbow Table같은 걸로 찾아낼수 있음
그래서 랜덤바이트를 각 유저의 비밀번호 마다 생성, 기존 비밀번호와 결합해서 사용

컴퓨터 성능의 발달에 의해서 암호 해쉬값이 더이상 시큐어하지않음을 알게됨
=> 적응형 단반향 검증(bcrypt, PBKDF2, scrypt, argon2) 사용, 리소스를 많이 사용하는 단점이 있음

적응형 단방향 검증은 매번요청마다 확인해서 성능을 안좋게함. 유효성 검증 자원을 집중적으로 사용하여 보안을 확보함으로 성능을 더 좋게하는 방법이 없다.
=> LongTermCredential을 (i.e. username and password) ShortTermCredential로 변경 (i.e. session, OAuth Token, etc)
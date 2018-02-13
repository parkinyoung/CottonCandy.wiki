### 1. LocalStorage
```
 1. HTML5 부터 지원되는 로컬저장공간
 2. Cookie는 도메인당 4KB, LocalStorage 2.5MB - 5MB 저장가능(브라우저마다 다름)
 3. Cookie는 서버로 전송되지만 LocalStorage는 서버로 전송되지 않음
 4. localStorage는 String 형식으로만 저장가능, object 같은경우 넣을때, JSON.stringify() / 꺼낼때, JSON.parse() 
```
##### 예제코드1
```
 1. localStorage.lastname = "Park"
 2. localStorage.setItem("lastname","Park")
 3. localStorage.clear()
```
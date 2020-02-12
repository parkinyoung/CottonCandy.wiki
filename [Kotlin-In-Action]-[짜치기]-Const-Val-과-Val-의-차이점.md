### Const Val
1) 파일의 최상위 레벨에서 선언이 가능
2) Getter 가 생성되지 않음
3) Primitive 타입 + String 타입만 들어 올 수 있으며, static 함수를 사용하지 못함 
```java
public static final int AAA = 30; 
```
> * java로 compile을 했을 경우

### Val 
1) 파일의 위치 어디든 선언이 가능
2) Getter가 생성되는 프로퍼티임
3) static 함수의 return 값으로 선언니 가능함
```java
private static final int AAA = 30; 
```
> * java로 compile을 했을 경우

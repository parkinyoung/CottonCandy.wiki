## 2.1 기본 요소 : 함수와 변수
### 2.1.2 함수 
> * 'if'는 '문'에서 '식'이 됨(자바와 비교했을 경우)
> * '='은 '식'에서 '문'이 됨(자바와 비교했을 경우)
1) 식이 본문인 함수
```kotlin
fun max(a: Int, b: Int): Int = if(a > b) a else b
```
> * 사용자가 반환 타입을 적지 않아도 컴파일러가 함수 본문 식을 분석해서 식의 결과 타입을 함수 반환 타입으로 정해줌
> * 식이 본문인 함수의 반환 타입만 생략 가능

### 2.1.3 변수
```kotlin
val string = "AAA"
val number = 45
```
> * 초기화 식을 사용하지 않고 변수를 선언하려면 변수 타입을 반드시 명시해야함 (초기화가 없으면 형을 명시할 수 없기 때문)
1) 변경 가능한 변수와 변경 불가능한 변수
- val(변경 불가능한 참조를 저장하는 변수) : 자바로 말하면 ***final*** 에 해당됨
- var(변경 가능한 참조) : 자바의 변수와 동일
> * 기본적으로는 val을 사용해 불변 변수로 선언, 나중에 필요할 떄만 var로 변경
> * val 을 사용할때 오직 한 초기화 문장만 실행됨을 컴파일러가 확인할 수 있다면 val 이 여러값으로 초기화 하게 구현할 수 있음
> * 변수의 타입을 컴파일시 고정되고 변경되지 않음

### 2.1.4 더 쉽게 문자열 형식 지정: 문자열 템플릿
```kotlin
println("Hello, $name!!")
println("Hello, \$name!!")
println("Hello, ${name}!!") 
=> 뒤의 문자랑 하나의 변수처럼 생각할 수 있으므로 괄호를 붙이는 습관을 들이는 것이 좋음
=> ${} 표현하면 안에서 식을 사용할 수 의미
```
## 2.2 클래스와 프로포티
> * [값객체] : 코드가 없이 데이터만 저장하는 클래스 
1) 코틀린은 간결하게 값객체를 표현할 수 있는 방식 제공
2) 코틀린의 기본 가시성은 public 이므로 변경자를 생략해도 됨

### 2.2.1 프로포티
```kotlin
person.getName()
person.name
person.isMarried() : 프로퍼티명이 is로 시작할 경우에 getter/setter 네이밍 참고
person.setMarried(true)
person.isMarried = true
```
1) 필드와 접근자를 한데 묶은 것
2) val 로 선언한 프로퍼티는 읽기 전용(getter), var로 선언한 프로퍼티는 변경 가능(getter,setter)
> * [Backing Field] : 프로퍼티의 값을 저장하기 위한 필드 <br> (대부분의 프로퍼티들이 가지고 있음 / 매번계산해서 뱉는 getter/setter가 아니라면)

### 2.2.2 커스텀 접근자
```kotlin
class Rectangle(val height: Int, val width: Int) {
    val isSquare: Boolean
       get() {
           return height == width
       }
}
```
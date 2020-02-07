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

### 2.2.3 코틀린 소스코드 구조: 디렉터리와 패키지
1) 같은 패키지에 속해 있다면 다른 파일에서 정의한 선언일지라도 직접 사용할 수 있다
2) 함수도 클래스와 동일하게 import해서 사용가능
3) 임포트를 사용하게 되면, 패키지 안에 있는 클래스 + 최상위에 정의된 함수나 프로퍼티까지 모두 불러온다는 점에 유의
4) 자바와는 다르게 폴더경로와 패키지가 영향받지 않는다 (하지만 폴더경로랑 패키지를 맞춰주는 것을 권유함)

## 2.3 선택 표현과 처리: enum과 when
### 2.3.1 enum 클래스 정의
> * [소프트 키워드] : 특정 위치 앞에서만 키워드로 인지
> * [에시] enum class AAA (class 앞에서만 enum 키워드로 인지됨)
1) enum 에 function을 넣으려면 상수선언부에 ;을 넣어야함

### 2.3.2 when으로 enum 클래스 다루기
1) 자바의 switch 문과 비교해서 break 표시가 필요없음
```kotlin
when(color) {
    Color.RED, Color.Black -> "back"
    Color.Yellow -> "go"
}
```
2) ','를 이용하여 여러개의 enum 값 표현가능
```kotlin
import Color
when(color) {
    RED, Black -> "back"
    Yellow -> "go"
}
```
3) import를 통해서 enum 이름 생략가능

### 2.3.3 when과 임의의 객체를 함께 사용
```kotlin
import Color
when(setOf(c1,c2)) {
    setOf(RED, Black) -> "back"
    setOf(Yellow, Green) -> "go"
}
```
1) 상수사용만 가능한 switch 와는 다르게 when 에서는 임의의 객체를 허용 
> * when문에 파라미터가 있으면 동등성 검사로 사용
```kotlin
import Color
when {
    c1 == c2 -> "back"
    else -> "go"
}
```
2) when의 조건문에 Boolean 식을 조건으로 사용할 수 있음
> * when문에 파라미터를 생략하면 Boolean식으로 판단

### 2.3.5 스마트 캐스트: 타입 검사와 타입 캐스트를 조합(is)
1) 자바에서는 Runtime에 코드에 의해서 casting이 되는데(코틀린에서의 as와 동일), 코틀린에서는 컴파일러에서 이미 casting할 형으로 바꿔버림
2) is로 변경가능한지 확인 후 변경할 수 없는 경우에만 타입캐스팅을 진행 
> * 자식객체를 부모타입으로 is casting하는 경우, 변경가능이 true지만 타입캐스팅 할 필요없는 경우(캐스팅을 하지 않아도 타입이 꺠지지 않음)이므로 캐스팅 하지 않음
> * 부모객체를 자식타입으로 casting하는 경우, 변경가능이 false이므로 타입캐스팅을 하지않음
3) 클래스의 프로퍼티에 대해 스마트 캐스트를 사용하는 경우, 프로퍼티는 반드시 val 이여야함 

### 2.3.6 리팩토링: if를 when으로 변경
1) if 자체가 식을 만들어내기 떄문에 코틀린에서는 삼항연산자가 없음
2) 분기 태우는 식이 복잡해질때 if 대신 when을 사용

### 2.3.7 if와 when의 분기에서 블록 사용
1) 함수블럭을 제외하고는 블럭의 마지막줄이 모든 결과의 리턴값이 됨
1) 함수에서는 식만 값을 return없이 반환하고 블럭인 경우에는 명식적으로 return을 해줘야함

## 대상을 이터레이션: while과 for 루프
```kotlin
while(조건) {
    /*...*/
}
do {
    /*...*/
} while(조건)
for <아이템> in <원소들>
```
### 2.4.2 수에 대한 이터레이션: 범위와 수열
1) 초기값, 증가값, 최종값을 사용한 루프가 없기 때문에 코틀린에서는 범위를 사용함
```kotlin
val range = 1..10 // 양끝을 포함하는 구간
val range = 100 downTo 1 step 2 // 100부터 1까지 -2씩 하면서 수열을 만듬
val range = 1 until 10 // 오른쪽 끝을 포함하지 않는 구간 
```

### 2.4.3 맵에 대한 이터레이션 
```kotlin
val range = 'A'..'F' //이런식으로 문자에서도 범위 적용이 가능
binaryReps[c] = binary // = binaryReps.put(c,binary) 와 동일
for((letter, binary) in binaryReps) { // 이런식으로 map을 pair로 표현할 수 있음(구조분해구문)
    println("$letter=$binary") 
} 
val list = listOf("AAA","BBB","CCC")
for((index, string) in list.withIndex()) { // 이런식으로 map을 pair로 표현할 수 있음(구조분해구문)
    ...
}
```

### 2.4.4 in으로 컬렉션이나 범위의 원소 검사
```kotlin
val isExist = c in 'a'..'z'
val isNotExist = c in 'a'..'z'
```
1) when 식에서 사용할 수 있다
2) java.lang.Comparable 인터페이스를 구현한 클래스라면 범위내에 값이 속하는지 확인할 수 있음
> * Comparable의 구현 함수를 이용해서 비교하는 객체가 사이에 속하는지 확인

## 2.5 코틀린의 예외 처리
1) throw Exception은 식(Nothing 이란 객체를 리턴함)임
2) throws 절이 코드에 없음
> * 자바에서는 Checked Exception인 경우, 함수 선언 뒤에 throws IOException을 붙었어야했지만(Checked Exception은 자바에서는 명시적으로 표시해야하기 때문), 코틀린에서는 Checked Exception과 Unchecked Exception 을 구분하지 않는다
> <br> 코틀린 컴파일 할때, Checked Exception이 있고 그 처리를 해주지 않더라도 무시해주는 듯하당(아직은 뇌피셜)

### 2.5.2 try를 식으로 사용
1) 코틀린의 try키워드도 식이므로 값을 대입할 수 있음


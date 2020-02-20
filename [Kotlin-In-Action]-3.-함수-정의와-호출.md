## 3.1 코틀린에서 컬렉션 만들기
> * javaClass는 자바 getClass()에 해당하는 코드
```kotlin
public infix fun <A, B> A.to(that: B): Pair<A, B> = Pair(this, that)
```
> * infix : 두개의 변수 가운데 오는 함수 // A to B 로 표현되는 방식, A.to(B)가 아니라
1) to : A타입에 대한 확장함수로 Pair를 만들어서 return 해주는 함수
```kotlin
>>> println(set.javaClass)
class java.util.HashSet
>>> println(list.javaClass)
class java.util.ArrayList
>>> println(map.javaClass)
class java.util.HashMap
```
2) 코틀린만의 컬렉션 기능 제공하지 않음, 기존 자바 컬렉션을 활용함
3) 코틀린의 부가적인 기능 제공 (last(), max())
## 3.2 함수를 호출하기 쉽게 만들기
### 3.2.1 이름 붙인 인자
```kotlin
joinToString(collection, separator = " ", prefix = " ", postfix = ".")
```
1) 함수에 전달하는 인자의 파라미터명을 명시적으로 지정할수 있음

### 3.2.2 디폴트 파라미터 값
1) 함수선언에 디폴트 값을 지정할 수 있음 / 오버로드 중 상당수의 중복을 제거할 수 있음
> *** 주의할 점 : 디폴트 값을 변경 하려고 할때, 호출하는 쪽에서 영향을 받을 가능성이 있는지 늘 생각
> 함수를 호출하는 쪽이 아니라 선언하는 쪽에서 지정하기 떄문
2) 자바에서는 디폴트 값이라는 것이 없기 때문에 코틀린의 디폴트값을 사용할수가 없음
> * 위 기능을 사용하고 싶다면, @JvmOverloads를 함수에 추가하면 되는데, 코틀린컴파일러가 파라미터를 하나씩 생략한 함수를 오버로딩한 자바 메소드를 추가해줌

### 3.2.3 정적인 유틸리티 클래스 없애기: 최상위 함수와 프로퍼티
#### 최상위 함수
1) Util 성격의 정적인 메소드만 모아져 있는 의미없는 객체들을 없앨 수 있음
2) 코틀린에서는 파일의 최상위 수준에서 함수를 선언하면 됨 
```kotlin
package strings
fun joinToString(...) : String {...}
```
```java
package strings;
public class JoinKt {
    public statuc String joinToString(...) {...}
}
```
> * [Java로 컴파일한 결과] 코틀린 컴파일러에서는 이파일을 컴파일할때 새로운 클래스를 정의해줌
3) 기본적으로 파일 이름 + 확장자명으로 컴파일이 됨
> * 파일이름을 변경하고 싶다면, 파일의 맨 앞(패키지 이름 선언 이전에) @file:JvmName("fileName") 이런식으로 선언해주면 됨 

#### 최상위 프로퍼티
[[ [Kotlin In Action] [짜치기] Const Val 과 Val 의 차이점 ]]

## 3.3 메소드를 다른 클래스에 추가: 확장 함수와 확장 프로퍼티
1) 기존 자바의 인터페이스에 함수를 추가를 하게 되면 자식들이 그 함수를 모두 구현해야함 
2) 확장함수 (이런 문제를 해결할 수 있는기능) 
```kotlin
fun [수신객체타입].lastChar(): Char = [수신객체].get([수신객체].length - 1)
fun [수신객체타입].lastChar(): Char = get(length - 1) // this 생략가능
```
* 수신객체타입 : 확장하려는 클래스 이름
* 수신객체 : 확장 함수가 호출되는 대상이 되는 값
* 일반적인 인스턴스의 내부 함수와 마찬가지로 수신 객체의 메소드나 프로퍼티에 접근가능
* 내부에서만 사용할 수 있는 private나 protected 멤버를 사용할 수 없음
* 확장함수를 사용하려면, 확장함수 클래스를 임포트 해야함 (as 키워드를 사용하면 다른이름으로 명명가능)
* 확장함수보다 멤버함수가 우선순위가 더 높으므로 이름이 같은경우 맴버함수가 호출된다
* 내부적으로 확장함수는 수신 객체를 첫번째 인자로 받는 정적 메소드로 변환

## 3.5 문자열과 정규식 다루기
* 코틀린 문자열은 자바 문자열과 같음
### 3.5.1 문자열 나누기
```kotlin
"12.345-6.A".split(".") // result : 빈배열
```
> * 실제로 split 파라미터로 들어가는 타입은 regex의 String 타입인데, 파싱 구분값 String으로 헷갈리기 쉬움, 그래서 코틀린에서는 Regex타입을 따로 만들어 놓음

### 3.5.2 정규식과 3중 따옴표로 묶은 문자열
```kotlin
"""////""".toRegex()
val directory = path.substringBeforeLast("/") // result : 마지막 '/'의 앞부분 값
val fullName = path.substringAfterLast("/")  // result : 마지막 '/'의 뒷부분 값
```
> * 코틀린에서는 정규식을 사용하지 않고도 문자열 파싱을 할 수 있도록 다양한 라이브러리를 사용함
> * 3중 따옴표로 묶으면 문자를 이스케이프 할 필요가 없음

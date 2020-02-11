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
## 3.1 코틀린에서 컬렉션 만들기
> * javaClass는 자바 getClass()에 해당하는 코드
```kotlin
public infix fun <A, B> A.to(that: B): Pair<A, B> = Pair(this, that)
```
1) to : A타입에 대한 확장함수로 Pair를 만들어서 return 해주는 함수
```kotlin
>>> println(set.javaClass)
class java.util.HashSet
>>> println(list.javaClass)
class java.util.ArrayList
>>> println(map.javaClass)
```
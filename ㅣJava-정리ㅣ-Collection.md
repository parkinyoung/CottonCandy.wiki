![](http://cfile25.uf.tistory.com/image/175466144CC11C27552BBC)
## Collection
Q. Collection 프레임워크를 사용하는 이유?<br>
A. 자주 사용하는 자료구조를 Collection 에서 구현 및 다양한 API를 제공해줌

Q. List, Set, Map 인터페이스의 특징
1. List 
* 순서가 있음(저장순서대로)
* 중복 저장 가능
```
1) ArrayList
데이터를 순서대로 저장함
인덱스로 접근 가능하여 조회속도가 빠름
추가,삭제 시 전체 데이터 위치변경이 필요해서 비효율적

2) LinkedList 
데이터를 순서대로 저장함
더블 링크드리스트로 구현되있음
추가, 삭제 시 속도가 빠름
조회속도 느림

3) Vector
ArrayList의 과거버전임
API가 동기 함수로 구현되어있음
Thread-Safe하게 사용하고 싶으면 ConcurrentArrayList 를 사용

4) Stack, Queue, Dequeue
```
2. Set
* 순서가 있음(저장순서대로)
* 중복 저장 불가능
```
1) HashSet
데이터를 순서대로 저장함
중복을 허용하지 않음

2) TreeSet
데이터를 정렬해서 저장함(이진검색트리)
중복을 허용하지 않음
```
3. Map
* 순서가 없음(저장순서대로)
* 키 중복 저장 불가능
```
1) HashMap
해쉬값을 이용해서 순서없이 해쉬테이블에 저장함
Key,Value에 null 허용함

2) TreeMap
데이터를 키값으로 정렬해서 저장함(이진검색트리)

3) HashTable
해쉬값을 이용해서 순서없이 해쉬테이블에 저장함
API가 동기 함수로 구현되있음
Key,Value에 null 허용하지 않음
동기화가 필요하다면 ConcurrentHashMap 사용
```


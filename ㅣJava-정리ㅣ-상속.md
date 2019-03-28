Q. 다형성이란? <br>
A. 여러형태로 나타낼수 있는 능력, 자바에서는 상속과 인터페이스로 만들 수 있음

Q. 부모, 자식객체의 호환
```java
Child child = new Child()
Parent parent = child
```
=> 참조멤버가 더 적은 부모객체에 자식객체를 담으려고 하므로 가능

```java
Parent parent = new Parent();
Child child = parent
```
=> 참조멤버가 더 많은 자식객체에 부모객체를 담으려고 하므로 컴파일에러

```java
Parent parent = new Child();
Child child = (Child)parent;
```
=> 생성된 인스턴스가 Child를 구현하고 있으므로 가능<br>
=> 변수에 담을 때, 실제로 담기는 인스턴스 형이 어떤 클래스를 구현했는가가 중요함<br>
=> 그래서 실제 인스턴스의 형을 알수 있도록 나온것이 instanceof<br>
=> 참조변수 : 참조하는 인스턴스의 참조 값 + 참조범위로 구분

Q. super, this는 무엇인가?<br>
A. 부모에서 선언된 멤버 참조 변수, 자신의 멤버 참조 변수
 
Q. 추상메서드,추상클래스가 필요한 이유 그냥 멤버함수여도 상속은 가능한데?<br>
A. 추상메서드는 자식클래스의 구현을 강제할 수 있음. 추상클래스는 부모클래스 자체로는 인스턴스화 할수 없도록 강제

Q. 인터페이스란?<br>
A. 상속의 한 종류로, 추상메소드와 상수(static final)만 가질 수 있는 클래스
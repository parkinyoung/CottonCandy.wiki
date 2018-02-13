![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR4Q6udWgMLrcZFliuy-k42QRNqy8VMtvJ1N8HNyMF9mzZE0qth)
### 1. constructor(props) : 최초로 컴포넌트가 만들어질 때 실행
```
 1. 컴포넌트가 처음 만들어질 때 실행
 2. 기본 state를 설정할수 있음
```

### 2. componentWillMount() : 최초로 컴포넌트가 DOM으로 렌더링 되기전 실행
```
 1. 컴포넌트가 DOM 위에 만들어지기 전에 실행된다.
 2. DOM을 접근할수없다(렌더링 전에 실행되는 함수기 때문)
```

### 3. componentDidMount() : 최초로 컴포넌트가 DOM으로 렌더링 된 후 실행
```
 1. 첫 렌더링을 마치고 실행됨
 2. 다른 자바스크립트 프레임워크 연동 및 setTimeout, setInternal, Ajax 사용가능
 3. DOM에 접근할 수 있음
```

### 4. componentWillReceiveProps(nextProps) : props를 받을 때 실행
```
 1. props를 받을 때 실행
 2. props에 따라 state를 업데이트 할 때 사용하면 유용(EX.props.gender='male' state.gender='M')
 3. setState({}) 사용가능
```

### 5. shouldComponentUpdate(nextProps, nextState) : props/state 가 변경되었을 때 리렌더링 결정 함수(return true/false)
```
 1. 실제로 사용 할 때는 필요한 비교를 하고 값을 반환해야 한다
 2. JSON.stringify를 사용하면 Object를 쉽게 비교가능
```

### 6. conponentWillUpdate(nextProps, nextState) : 컴포넌트가 업데이트 전에 호출
```
 1. this.setState({}) 사용금지, 무한루프
```

### 7. conponentDidUpdate(nextProps, nextState) : 컴포넌트가 업데이트 후에 호출
```
 1. this.setState({}) 사용금지, 무한루프
```

### 8. conponentWillUnmount() : 컴포넌트가 DOM에서 사라진 후 실행
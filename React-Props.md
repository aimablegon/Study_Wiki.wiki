1. 리액트에서 데이터를 다룰 때 사용하는 개념
> 변화지 않는 데이터(Immutable Data)를 사용할 때 사용

2. 부모컴퍼넌트가 자식컴퍼넌트에게 값을 전달할 때 사용
`<child value="1234" />`
> child 라는 자식컴퍼넌트에  value라는 props를 넣어 랜더링 한다.
<br> value는 1234

3. 기본값 설정
<br>(1) 컴포넌트 선언이 끝난 후 클래스명.defaultProps ={값 선언}
```` 
class App extends Component {
  (1) static defaultProps = {
          value = 0
      }

   render() {
      return (
         <div>{this.props.value}</div>
      )
   }
}

(2) App.defualtProps = {
   value = 0 
};

(1) 또는 (2) 사용가능 하나 (1)이 최신 자바스크립트 문법 
````

4. type 검증
<br>(1) 필수는 아니다.
<br>(2) 컴포넌트을 잘 사용하기 위해, 유지보수를 위해 사용필요
<br>(3) prop-types 라는 라이브러리를 따로 추가

5. [[함수형 컴포넌트]]


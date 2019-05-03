1. 리액트에서 데이터를 다룰 때 사용하는 개념
<br>- 유동적인 데이터를 보여줄때 사용

2. 초기값/기본값 설정 필수
<br>- 생성자(constructor)에서 설정 
````
constructor(props) {
    super(props);  // parent의 props를 먼저 실행
    this.state = {
      number: 0
    }
  }

````

3. 값을 수정할 때
<br> - `this.setState({...})` ... 안에서 수정.
````

````

4. 랜더링 후 `this.state =`로 값을 사용하지 못하므로 절대 사용하지 말것
````

````

5. 바인딩은 construct안에서 하는게 더 좋다.

6. 리액트에서 사용되는 이벤트 시스템은 브라우저에서 사용하는 자바스크립트 네이티브 이벤트와 똑같은 인터페이스를 가지고 있다.
> onClick, onChange 등등


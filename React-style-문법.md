1. 객체형식으로 스타일 넣어준다
> 카멜[[표기법]]     // background-color => backgroundColor
<br> '16px' 문자 열로 입력해야 한다. (단위까지사용)
<br> 자바스크립트 문법 사용 가능
```` 
//기존 html 상에서의 inline-style
<div style="background: #F00"></div>     

//react 상에서의 inline-style
const style = {
      backgroundColor: 'black',
      padding: '16px',        // 문자열로 단위까지 입력
      color: 'white',
      fontSize: 5 + 10 + 'px' // 자바스크립트 문법 가능
    };
return <div style={style}>안녕하세요!</div>;   
````      
2. className을 html의 class대신 사용
> css 파일 import 시켜서 사용
> `npm i classnames` install 시키고 사용
```` 
import './App.css'

class App extends Component {
  return (
    <div className="App">
      리액트
    </div>
  );
}
```` 
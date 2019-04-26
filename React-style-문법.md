1. 객체형식으로 스타일 넣어준다
> [[카멜 표기법]]fh      
```` 
//기존 html 상에서의 inline-style
<div style="background: #F00"></div>     

//react 상에서의 inline-style
const style = {
      backgroundColor: 'black',
      padding: '16px',
      color: 'white',
      fontSize: '36px'
    };
return <div style={style}>안녕하세요!</div>;   
````      


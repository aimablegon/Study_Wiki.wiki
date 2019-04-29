````
import React, { Component } from "react";

class App extends Component {
   render() {
        return (
            <div>
                <h1>리액트</h1>
            </div>
        );
    }
}

export defualt App;
````

1. `import React, { Component } from "react";`
<br>    "react" 모듈을 사용하겠다.
<br>     react 사용시 _**import React**_, 꼭 필요.  

2. 컴포넌트를 만드는 방식
<br>    (1) class를 통해서 만든다.
<br>    (2) 함수를 이용해서 만든다.

3. render() 함수    

4. 한줄 표현 가능
> `return <div><h1>react</h1></div>`

5. JSX 문법형태로 하는것
> JSX를 사용하는 것은 필수 사항은 아니다.
````
// JSX 사용
const heading = <h1 className="site-heading">Hello, React</h1> 

// JSX 사용안함
const heading = React.createElement('h1', { className: 'site-heading' }, 'Hello, React!')
````




  
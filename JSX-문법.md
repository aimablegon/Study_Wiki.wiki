## JSX란?
1. 자바스크립트 형식에서 html형식을 작성 할 수 있다.
2. ""로 감싸지 않는다.
3. 가독성을 위해 ()를 사용해야 한다.
4. XML 같은 문법을 native JavaScript로 변경한다.
> JSX = Javascript + XML의 약자


### 1. 태그는 꼭 닫혀있어야 한다.
> input, br 태그와 같이 html상에서 닫지 않았던 태그들도 `<br></br>`이렇게 닫아 줘야 한다.
<br/> 셀프 클로징 태그 <input type="text" `/>`로 사용 가능

### 2. 2개이상의 엘리먼트는 무조건 하나의 엘리먼트로 감싸져야 한다.
````  
사용불가(에러발생)        |사용가능(but 불필요한 div)   |Fragment로 사용가능(불필요한 div없음) 
                      |                        |import {Fragment} from 'react'
                      |<div>                   |<Fragment>
<div>                 |  <div>                 |  <div>  
  Hello               |    Hello               |    Hello
</div>                |  </div>                |  </div>  
<div>                 |  <div>                 |  <div>  
  Bye                 |    Bye                 |    Bye   
</div>                |  </div>                |  </div>  
                      |</div>                  |</Fragment> 
````

### 3. JSX 내부에서 자바스크립트 값을 사용 = `{}를 사용`
````
render() {
    const name = 'react';
    return (
      <div>
        hello {name}!
      </div>
    );
  }
````

### 4. 조건부 렌더링
> render함수 안에서 if문 사용 할수 없다.
> 태그 안 {}를 넣어서 그 안에서 사용한다.
1. **삼항 연산자**
> true, false 값에 각각 내용을 다르게 보여주고 싶을 때 사용
````
return (
   <div>
     {
       1 + 1 === 2             // 조건이면
       ? (<div>맞아요!</div>)    // ? true일때 내용 
       : (<div>틀려요!</div>)    // : false일때 내용
      }
   </div>
);    
````
2. **AND 연산자 사용**
> true 또는  false의 내용 하나만 보여주고 싶을 때 사용
````
return (
   <div>
    {
      1 + 1 === 2 && (<div>맞아요!</div>) // ()는 빼도 된다.
     }
   </div>
);
````
3. **IIFE를 사용**
> 즉시 실행 함수 표현법
<br> 복잡한 조건을 작성해야 할때 사용
<br> 왠만한것은 JSX 밖에서(1번, 2번과 같이) 작성하는 것이 좋으나, 꼭 JSX 내부에서 작성해야 할경우 사용
<br> [[화살표 함수]]
````
render() {
    const value = 1;
    return (
      <div>
        {
          (function() {
            if (value === 1) return (<div>하나</div>);
            if (value === 2) return (<div>둘</div>);
            if (value === 3) return (<div>셋</div>);
          })()
          ============================================
           (() => {   // 화살표함수
            if (value === 1) return (<div>하나</div>);
            if (value === 2) return (<div>둘</div>);
            if (value === 3) return (<div>셋</div>);
          })()
        }
      </div>
    );
  }
````

### 5. 카멜[[표기법]]으로 표시한다.
> onclick -> onClick

### 6. 같은 js파일에서 여러개의 class를 사용가능

### 7. 
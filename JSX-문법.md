1. 태그는 꼭 닫혀있어야 한다.
> input, br 태그와 같이 html상에서 닫지 않았던 태그들도 `<br></br>`이렇게 닫아 줘야 한다.
<br/> 셀프 클로징 태그 <input type="text" `/>`로 사용 가능

2. 2개이상의 엘리먼트는 무조건 하나의 엘리먼트로 감싸져야 한다.
````  
사용불가                |사용가능(but 불필요한 div)   |Fragment로 사용가능(불필요한 div없음) 
                      |                        |import {Fragment} from 'react' 선언해야함 
                      |<div>                   |<Fragment>
<div>                 |  <div>                 |  <div>  
  Hello               |    Hello               |    Hello
</div>                |  </div>                |  </div>  
<div>                 |  <div>                 |  <div>  
  Bye                 |    Bye                 |    Bye   
</div>                |  </div>                |  </div>  
                      |</div>                  |</Fragment> 
````

3. 자바스크립트 값 사용
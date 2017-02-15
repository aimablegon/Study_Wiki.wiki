단일 적용 핵

IE6
<br>언더스코어 핵 (underscore hack) – 적용 범위 : property
> `div{_width:150px; _height:70px;}`

 

IE7
<br>*+html body 핵 – 적용 범위 : selector
>` *+html body div{width:100px; height:50px;}`

<br>*:first-child+html 핵 – 적용 범위 : selector
> `*:first-child+html div{width:100px; height:50px;}`

 

IE8
<br>괄호 핵 – 적용 범위 : property
> `div{width:100px; ()height:50px;}`

 

IE9
<br>:root ~ \0/IE9 핵 – 적용 범위 : selector + property
> `:root div{width:100px \0/IE9; height:50px \0/IE9;}`

 

공통 적용 CSS 핵

IE6, IE7
<br>스타 핵 (star hack) – 적용 범위 : selector
> `*div{width:150px; height:70px;}`

<br>닷 핵 (dot hack) – 적용 범위 : property
> `div{width:150px; .height:70px;}`

 

IE6, IE7, IE8
<br>\9 핵 – 적용 범위 : property
> `div{width:100px; height:50px\9;}`

 

IE7, IE8, IE9
<br>html>body 핵 – 적용 범위 : selector
> `html>body div{width:100px; height:50px;}`

 

IE8, IE9
<br>\0/IE8+9 핵 – 적용 범위 : property
>`div{width:100px \0/IE8+9; height:50px \0/IE8+9;}`
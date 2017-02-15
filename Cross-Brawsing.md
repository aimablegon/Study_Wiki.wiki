http://caniuse.com/#search=indexDB
***

1. [[조건주석문]]
<br>크로스 브라우징을 위해 사용.
<br>html에서 사용
<br>조건에 따라 링크나 css를 사용 할수 있다.
<br>잘 안되는 것들도 많다.

 `<!--[if !IE]> <![endif]-->` 
> ie브라우저가 아닐 경우

 `<!--[if IE]> <![endif]-->`
> ie브라우저일 경우

 `<!--[if IE 8]> <![endif]-->`
> ie8 브라우저

 `<!--[if IE 7]> <![endif]-->`
> ie7 브라우저

 `<!--[if IE 6]> <![endif]-->`
> ie6 브라우저

 `<!--[if lt IE 8]> <![endif]-->`
> ie8미만 브라우저

 `<!--[if lte IE 8]> <![endif]-->`
> ie8이하 브라우저  (e가 있으면 포함)

 `<!--[if gt IE 8]> <![endif]-->`
> ie8초과 브라우저 

 `<!--[if gte IE 8]> <![endif]-->`
> ie8이상 브라우저  (e가 있으면 포함)

 `<!--[if (gt ie 6)&(lt ie 9)]> <![endif]-->`
> ie 6 이후버전이고 ie 9 이전버전 이라면

 `<!--[if (ie 6)|(ie 8)]>  <![endif]-->`
> ie 6 이거나 ie 8 이라면

 `<!--[If !(ie 8)]>  <![endif]-->` 
> ie 8 이 아니라면


2. 핵
<br> css만 제어한다.
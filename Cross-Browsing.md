### 크로스 브라우징이란, 브라우저 간의 상호 호환성
웹표준 준수를 위
http://caniuse.com/#search=indexDB


***

1. [[조건주석문]]
<br>크로스 브라우징을 위해 사용.
<br>html에서 사용
<br>조건에 따라 링크나 css를 사용 할수 있다.
<br>잘 안되는 것들도 많다.
<br>condition에 사용되는 기호는 다음과 같습니다.
!(아니다), lt(작다), lte(작거나 같다), gt(크다), gte(크거나 같다), ()(우선처리), &(그리고), |(또는)



2. [[IE 핵(Hack)]]
<br> css만 제어한다.
<br> 속성 명 앞에 '*'를 넣을 경우, 이 속성은 IE7 이하(IE6,7) 브라우저들에서만 인식
<br> '_'를 넣을 경우는 IE6 이하의 브라우저에서 인식

3. [[Polyfill]] 
<br>HTML5 Cross Browser Polyfills
<br>Modernizr 측에서 정리하여 제공하고 있는 각종 폴리필 목록을 참고하면 원하는 기술을 선택하는데 도움이 될 것이다. 필자가 자주쓰는 것들을 아래와 같다.

<br>①html5shiv : HTML5의 섹셔닝 요소(예: <header>, <nav>)를 지원하지 않는 브라우저를 위한 라이브러리
<br>②mediaelement.js : HTML5의 <video>와 <audio> 요소들을 모든 브라우저에서 하나의 파일로 같은 UI를 제공하기 위한 라이브러리
<br>③Placeholder : HTML5의 플레이스홀더(placeholder)의 지원을 통일하기 위해서 제공하는 라이브러리
<br>④h5Validate : HTML5의 폼검증 기능을 구현하기 위해 제공하는 라이브러리
<br>⑤selectivizr : CSS3의 의사 클래스(pseudo-class)와 속성 선택자들을 IE6~8에서 지원하기 위한 라이브러리
<br>⑥css3pie : CSS3의 border-radius와 box-shadow, liner-gradient를 IE6~9 브라우저에서 지원하기 위한 라이브러리
<br>⑦Respond : 반응형 웹의 필수 속성중에 하나인 미디어쿼리를 IE6~8에서 지원하기 위한 라이브러리
<br>Mozilla 측에서도 폴리필을 손쉽게 사용하도록 방안을 모색하고 있는데 Polyfill을 사용하는 보다 쉬운 방법을 참고해보길 바란다.

<br>http://html5please.com/

4. 모던브라우저
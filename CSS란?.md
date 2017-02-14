# CSS = Cascading Style Sheet
- HTML문서에서 자주 사용되는 글꼴이나, 색상, 정렬, 각 요소들의 배치 방법 등 문서의 겉모습을 결정짓는 내용

***

### CSS가 필요한 이유
1. 웹문서의 디자인과 내용을 분리한다.
= 웹표준에 의해 웹분서는 디자인과 내용이 분리되어있다. (HTML=내용구성 / CSS=디자인구성)
> 분리됨으로 인하여, 내용은 건드리지 않고 디자인만 바꿀 수 있다.

2. 다양한 매체에 적합한 문서를 만들수 있다.
= 대상의 기기에 맞게 CSS만 바꿔 줄 수 있다.

***

### CSS 특징
* 공백을 무시한다.

* `/* 내용 */` (/**/)으로 주석 사용

* 모든 스타일 정보는 `<head>`와 `</head>사이에 정의

* 내부 스타일시트(internal style sheet)는 head안에 `<style>`과 `</style>` 사이에 적용

* 외부 스타일시트(external style sheet)는 head안에 파일 경로로 지정한다.
> `<link href ="외부스타일시트 파일경로" rel="stylesheet" type="text/css" ><link>`
>> 외부 스타일시트 파일 안에서는 style태그 없이 바로 입력한다.
 
* 인라인스타일(inline style)은 HTML태그 내에 지정한다.
> `<p style="color:#FFF;"></p>`


### CSS의 기본 형식
* 내부스타일 시트
````
<head>
   <meta charset="utf-8">
   <title>제목</title>
   <style>
        선택자 {
                속성: 속성값;
        }
   </style>
</head>
````

* 외부스타일 시트
````
<head>
   <meta charset="utf-8">
   <title>제목</title>
   <link href ="외부스타일시트 파일경로" rel="stylesheet" type="text/css" ><link>
</head>
````

* 인라인스타일
````
<head>
   <meta charset="utf-8">
   <title>제목</title>
</head>
<body>
   <p style="color:#FFF;></p>
</body>
````

***

### CSS3란?
1. 아직까지 표준이 정해져 있지 않지만 이미 많은 브라우저에서 지원하고 있는 중이다.

2. CSS2가 규약이 지나치고 덩치가 크고 복잡하여 한번에 업그레이드가 쉽지 않아 CSS3는 모듈로 쪼개서 개발되고 있다.
> 모듈이란? = 배경, 글꼴, 박스모델 등 수십개의 기능을 따로 쪼개 놓은것
>> 자세한 정보는 http://www.w3.org/Style/CSS/current-work

3. 브라우저를 식별하기 위해 접두사를 붙인다.
> ● 접두사 = 벤더 프리픽스(vendor prefix)
<br> ① `-webkit-` = 사파리 크롬 등에서 사용
<br> ② `-moz-` = 모질라, 파이어폭스 등에서 사용
<br> ③ `-o-` = 오페라에서 사용
<br> ④ `-ms-` = 마이크로소프트 인터넷 익스플로러에서 사용

***

### CSS reset =브라우저마다 각기 다른 기본값으로 적용되는 것을 막기 위해 사용
````
<style>
   body{
        margin:0;
        padding:0;
        font-family:"돋움";
        font-size:1em;
   }
   a:link{
          text-decoration:none;
   }
   a img{
        border:0;
   }
</style>
````
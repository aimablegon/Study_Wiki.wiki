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

* 내부 스타일시트는 head안에 `<style>`과 `</style>` 사이에 적용

* 외부 스타일시트는 head안에 파일 경로로 지정한다.
> `<link href ="외부스타일시트 파일경로" rel="stylesheet" type="text/css" ><link>`
>> 외부 스타일시트 파일 안에서는 style태그 없이 바로 입력한다.
 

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

### `<a>`태그
* 원하는 문서나 사이트로 연결한다.
* 기본적으로 밑줄이 있기때문에 text-decoration:none시켜준다.
> `<a>`는 inline태그 이다. 
>> html5에서 유일하게 a태그만 block태그를 감쌀수 있다.(잘 사용하진 않는다.)
>>> 하나의 태그 이상도 감쌀수 있다.

#### 속성
1. href = 연결하고자 하는 문서나 사이트 링크<br>
>href="#"은 연결되지 않는 가짜링크 (null link<널링크>)<br>
href에 값이 없으면 링크가 없다. 보라색으로 표현된다.<br>
href 에 값을 넣으면 링크가 걸려 있다. 파란색으로 표현된다.

2. target = 새창 또는 새 탭에서 링크 열때 사용<br>
>target 값= 
<br>① _blank(새로운 탭 또는 창) 
<br> ② _self(현재 탭 또는 창) 
<br> ③ _parent(현재 화면을 불러낸 부모 탭이나 창, 없으면 현재 탭 또는 창) 
<br> ④ _top(최상위 탭 또는 창, 없으면 현재 탭 또는 창)
> href 에 값을 넣으면 링크가 걸려 있다. 파란색으로 표현된다.

3. title = 링크를 미리 알려주는 툴팁<br>
>`<a href="경로" title="링크 내용에 대한 요약 설명"></a>`<br>
마우스 올렸을 때 title의 내용이 이미지를 설명해 준다.

####네임 앵커(책갈피 이동)
* 한 페이지 안에서 이동할 수 있는 앵커
* id를 사용하여 클릭시 원페이지(현페이지) 안에서 그 id로 이동한다.<br>

> `<a href="bottom">문서하단으로</a>`<br>
`<a name/id="bottom">여기가 문서하단</a>`

* 이런 앵커 기능은 jQurery Mobile을 이용해 모바일 웹사이트나 웹앱을 만들 때 자주 사용한다.


#### 이미지에 링크걸기
`<a href="http://www.google.co.kr">`<br>
   ` <img src="../images/img1.jpg" alt="" /> `<br>
    ` </a> `<br>
* 이미지 태그 안에 target="_blank" / title 도 같이 넣어도 된다.

***

1. a태그로 메일 보내기 
<br>`<a href ="mailto:메일주소?subject=제목"></a>`
<br> ex) `<a href ="mailto:aimablegon@gmail.com?subject=안녕하세요?">메일보내기</a>`

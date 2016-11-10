### 웹에서 사용 할 수 있는 이미지 파일 형식
1. gif(graphic interchange form)<br>
= jpg 또는 png 형식에 비해 파일 크기가 적음/ 투명한 배경이나 움직이는 이미지 만들 수 있음
<br>단색의 애니메이션, 사진이 아닌 색상으로 만들어진것을 사용할때, 사용, 압축이 작다(작은용량). 칼라수가 적어서, 투명사용가능, 익스플로어 6에서 투명이 안됨

2. jpg 또는 jpge(joint photographic experts group)<br>
= 다양한 색상과 명암으로 표현 가능, 대부분의 사진형식 /쇼핑몰같은곳, 많이 사용한다. 
<br>이미지를 쓸때, 저장시킬때, 퀄리티가 10정도, 웹용은 8-10정도면 충분함(hight)

3. png(portable network graphics)<br>
= 투명 배경을 만들수 있음 / 색상 최대한 유지 
<br>사진표현가능, 세이브포웹으로 해서 저장시켜야 용량이 적게 든다. jpg보다 기본적으로 더 많이 든다. 

4. svg(scalable vector graphics)<br>
= 백터 기반으로 만들어져서 확대 또는 축소시 깨지지 않음
<br>일러스트로 만들수 있다. 요새 아이콘을 이것으로 만든다. (핸드폰에서 다른것쓰면, 잔상생기기때문에)디피아이 이미지 방식이기에 확대를 해도 깨지지 않고, 줄여도 꺠지지 않는다. 이걸로 하면, 어느 브라우저든, 다 가능
<br>svg는 폰트로 만들수 있다. 폰트 코드만 넣어주면, 된다. 모바일이나, 확대나, 축소할만한 일이 있는 것에 써주면 좋다. 아이콘 형태일때, 사용


***

###`<img>`태그<br>
* inline(인라인)태그 - 이미지 바로 옆에 다른 요소가 나란히 배치된다.
* `<img src ="경로" 속성="속성 값">` = 닫는 태그 없음

#### 속성
1. src = 이미지와 파일 경로 지정<br>
*상대경로(`<img src="../images/img1.jpg" alt="민들레 홀씨" />`) = 현재 위치로부터 찾아가는 것 / 나간 만큼 "../"를 쓴다.<br>
*절대경로(`<img src="D://Gon/Study_Pub/images/img1.jpg" alt="민들레 홀씨" />`) = 저장된 장소 전체 입력한다.<br>
*같은 폴더 안에 있는 경우 이미지이름.jpg로 경로 주소를 쓴다.(`<img src="img1.jpg" alt="민들레 홀씨" />`)

2. width, height = 이미지의 가로와 세로 크기 조정<br>
>`<img src="이미지 주소" width="" height="" />`<br>
width나 heigth값 중에 하나를 선택하여 비율에 맞추어 줄여주고 늘려준다.

3. alt = 이미지를 설명해 주는 대체 텍스트 추가<br>
>`<img src="이미지 주소" alt="홈으로 가기" />`<br>
간혹 이미지가 확인되지 않을 때 내용물 확인이 가능하다.<br>
리딩기에서 사진에 대한 설명을 읽어주기 때문에 사용한다.<br>
내용이 없어도 이미지태그에서 alt를 꼭 넣어놔야 한다.<br>
최대 255자까지만 사용 가능 (255자를 넘기면 잘 안 읽힌다.)

4. title = 이미지 위에 마우스 포인터를 가져갔을때, 마우스 포인터 자리에 작은 설명 상자 표시하는 툴팁 표시<br>
>`<img src="이미지 주소" alt="홈으로 가기" title="메인으로 갈 수있는 홈" />`

5. usemap = 이미지 맵 지정<br>
>하나의 이미지에 여러개의 링크를 만들어 놓는 것
>`<img src="경로" alt="" usemap="#favorites" />`<br>
`<map name="favorites">`<br>
    `<area shape="rect" coords="0,0,128,116" href="http://www.facebook.com/">`<br>
    `<area shape="rect" coords="129,0,250,116" href="http://www.facebook.com/">`<br>
`</map>`<br>
coords는 영역을 의미한다(0.0~128.116= x:0,y:0부터 x:128,y:116까지)

6. 접근성으로의 이미지
> `<img src="../images/img1.jpg" alt="민들레 홀씨" longdesc="사진에 대한내용설명된 html파일 위치" />`<br>
 longdesc가 있어도 alt는 있어야 한다.<br>
 longdesc를 쓰는 이유는 사진 안에 많은 글들은 리딩기가 읽지 못하기 때문에 이미지를 코딩하고 longdesc에 파일 명을 넣어준다.

***

### 이미지에 캡션 붙이기
1. `<figure>`태그 = 캡션 대상 지정하기<br>
>`<figure>`<br>
`<img src="경로1" alt="" width="300" height="168" />`<br>
`<img src="경로1" alt="" width="300" height="168" />`<br>
`</figure>`<br>
>>미디어파일(이미지, 오디오, 비디오)와 텍스트 단락, 여러개의 미디어를 하나로 묶을 때 사용<br>
img는 인라인 태그여서 한줄로 연결되지만, figure태그는 블락태그여서 한줄에 한요소만 표현된다.
>>> 단순히 이미지를 묶어서 표시할땐, div를 이용한다.

2. `<figcation>`태그 = 캡션 설명 붙이기<br>
>`<figure>`<br>
`<img src="경로1" alt="" width="300" height="168" />`<br>
`<img src="경로2" alt="" width="300" height="168" />`<br>
`<figcation> 경로 1과 경로2를 설명하는 내용</figcation>`
`</figure>`<br>
### 웹에서 사용 할 수 있는 이미지 파일 형식
1. gif(graphic interchange form)<br>
= jpg 또는 png 형식에 비해 파일 크기가 적음/ 투명한 배경이나 움직이는 이미지 만들 수 있음

2. jpg 또는 jpge(joint photographic experts group)<br>
= 다양한 색상과 명암으로 표현 가능, 대부분의 사진형식

3. png(portable network graphics)<br>
= 투명 배경을 만들수 있음 / 색상 최대한 유지 

4. svg(scalable vector graphics)<br>
= 백터 기반으로 만들어져서 확대 또는 축소시 깨지지 않음


***
###`<img>`태그<br>
* inline(인라인)태그 - 이미지 바로 옆에 다른 요소가 나란히 배치된다.
* `<img src ="경로" 속성="속성 값">` = 닫는 태그 없음

#### 속성
1. src = 이미지와 파일 경로 지정<br>
>절대경로()<br>
상대경로()

2. width, height = 이미지의 가로와 세로 크기 조정<br>
>`<img src="이미지 주소" width="" height="" >`

3. alt = 이미지를 설명해 주는 대체 텍스트 추가<br>
>`<img src="이미지 주소" alt="홈으로 가기" >`

4. title = 이미지 위에 마우스 포인터를 가져갔을때, 마우스 포인터 자리에 작은 설명 상자 표시하는 툴팁 표시<br>
>`<img src="이미지 주소" alt="홈으로 가기" title="메인으로 갈 수있는 홈">`

5. usemap = 이미지 맵 지정<br>
>하나의 이미지에 여러개의 링크를 만들어 놓는 것
>`<img src="경로" alt="" usemap="#favorites">`<br>
`<map name="favorites">`<br>
    `<area shape="rect" coords="0,0,128,116" href="http://www.facebook.com/">`<br>
    `<area shape="rect" coords="129,0,250,116" href="http://www.facebook.com/">`<br>
`</map>`<br>
coords는 영역을 의미한다(0.0~128.116= x:0,y:0부터 x:128,y:116까지)



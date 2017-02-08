###  margin은 테두리 밖의 여백을 말한다.
> 위치를 잡는 목적이 아니다. 

***

### margin의 종류
1.margin-top = 윗쪽 테두리 밖의 여백
<br>
2.margin-right = 오른쪽 테두리 밖의 여백
<br>
3.margin-bottom = 아랫쪽 테두리 밖의 여백
<br>
4.margin-left = 왼쪽 테두리 밖의 여백
<br>
5.margin = `{margin : top right bottom left}`


* `{margin: 속성값;}` 으로 적는다.
<br> ① 크기 : px(픽셀)이나 cm(센티미터)같은 단위와 함께 수치 지정
<br> ② 백분율(%) : 부모요소를 기중으로 너비의 값을 %로 지정
<br> ③ auto : 너비와 높이 값에 따라 자동으로 결정된다.

***

###_*margin:0 auto;*_
가운데 정렬을 위해 사용한다.
> 실제로 margin 값은 top=0, right=auto, bottom=0, left=auto 이다. (이진법계산)
<br> 단, width 값이 없으면 마진의 :0 auto; 가 먹히지 않는다.
>> 결국 width 값이 있고, 나머지 왼쪽과 오른쪽은 margin으로 채운다고 생각하면 된다.
<br>고정값을 지키기 위한 방법이다.

***

**마진겹침현상**
<br> 상하로만 발생이 가능하며, 좌우로는 안된다.
> ex) 두 컨텐츠가 각각 마진을 10px이면 첫번째 컨텐츠의 margin-bottom과 두번째 컨텐츠의 margin-top을 합치면 20px이 나와야 하지만 두 컨텐츠의 마진을 겹쳐서 10px로 인식하는 현상을 이야기한다. 
>> 두 컨텐츠가 겹쳐질 때, 두 컨텐츠 중 큰쪽의 마진 값을 가져간다.


_body의 기본 margin은 8px이다._
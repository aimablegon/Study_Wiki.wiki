### 텍스트의 단락, 그림, 표, 양식 등 사각 형태을 가진 어떤 요소에 다양하게 적용
<br> 시계방향으로 사용

1. border-width = 선의 두께 지정  
<br>`{border-width: 속성값(키워드, 크기값;)}`
<br>`{border-width: 5px}` (위아래왼쪽오른쪽 모두 같은 5픽셀)
<br>`{border-width: top right bottom left px}`
> ● 속성값=  
① 키워드 = 두께를 선택할수 있다. (두께는 thin > medium > thick)
<br>&nbsp;&nbsp;&nbsp;&nbsp;ⓐ thin =  얇은 선을 그린다.
<br>&nbsp;&nbsp;&nbsp;&nbsp;ⓑ medium = 보통선을 그린다. default값
<br>&nbsp;&nbsp;&nbsp;&nbsp;ⓒ thick = 굵은 선을 그린다.
<br>② 크기 = 테두리의 굵기를 직접 지정

2. border-color = 선의 색 지정
<br>`{border-color : 속성값}`
<br> border-width 속성과 border-style 속성을 이용해서 미리 테두리 두께와 스타일이 결정되어야 사용가능 하다.
> ● 속성값=  
① 색상값 = 색상 이름, 16진수 값, rgb값 등으로 색상을 지정한다.
<br>② transparent = 투명하게 나타난다. default값

3. border-style = 선 스타일(선의 종류)
<br>`{border-style : 속성값}`
> ● 속성값=  
① none = 테두리 없음. default
<br>② hidden = 테두리 없음. border-collapse(테이블의 선지정):collapse일 경우 다른 테두리도 표시되지 않는다
<br>③ dotted = 테두리를 점선으로 표시
<br>④ dashed = 테두리를 짧은 선으로 표시(dotted보다 더 긴 직선형 점선)
<br>⑤ solid = 테두리를 실선으로 표시
<br>⑥ double = 테두리를 이중선(겹선)으로 표시. 두선 사이의 간격이 border-width값이 된다.
<br>⑦ groove = 테두리를 홈판것처럼 입체적으로 표시
<br>⑧ ridge = 테두리를 튀어나온것처럼 입체적으로 표시
<br>⑨ inset = 
<br>&nbsp;&nbsp;&nbsp;&nbsp;ⓐ border-collapse : seperate 일 경우 전체 박스 테두리가 창에 박혀 있는 것처럼 표시
<br>&nbsp;&nbsp;&nbsp;&nbsp;ⓑ border-collapse : collapse 일경우 groove와 같이 표시
<br>⑩ outset =
<br>&nbsp;&nbsp;&nbsp;&nbsp;ⓐ border-collapse : seperate 일 경우 전체 박스 테두리가 창에서 튀어나와 있는 것처럼 표시
<br>&nbsp;&nbsp;&nbsp;&nbsp;ⓑ border-collapse : collapse 일경우 ridge와 같이 표시

4. border = 테두리 스타일 묶어서 지정
<br>`{border: 속성값(두께 값 | 색상 값 | 스타일)}`

5. border-radius = 박스의 모서리 둥글게 처리 할때 사용 (CSS3)
<br>`{border-radius : 속성값}`
> ● 속성값=  
① 크기= 둥글게 처리할 반지름의 크기. px,em같은 단위와 함께 수치로 표시
② 백분율(%) = 현재 요소의 크기를 기중으로 둥글게 처리할 반지름 크기를 %로 지정
>> 각 모서리마다 반지름 다르게 지정
<br> `{border-top-left-radius : 속성값(크기 또는 백분율)}` = 왼쪽 위 모서리
<br> `{border-top-right-radius : 속성값(크기 또는 백분율)}` = 오른쪽 위 모서리
<br> `{border-bottom-left-radius : 속성값(크기 또는 백분율)}` = 왼쪽 아래 모서리
<br> `{border-bottom-right-radius : 속성값(크기 또는 백분율)}` = 오른쪽 아래 모서리
>>> 가로와 세로의 반지름 값을 다르게 하고 싶을 때
<br>`{border-radius: 가로 값 / 세로 값;}`
<br>`{border-radius:50px / 20px;}` = 테두리 모서리에 가로가 50px, 세로 20px의 박스
>>>>css3에서만 사용이 가능하며 호환성이 떨어진다.(익스플로어 9이하는 구동되지 않는다.)

5. box-shadow = 선택한 요소에 그림자 효과 내기 (CSS3)
<br>`{box-shadow : 속성값 (수평거리 값 | 수직거리 값 | blur 값 | 확장거리 값 | 색상 값 | inset;}`
<br> 둘 이상의 그림자 이용시 쉼표로 그림자 속성값을 구분해서 나열한다.
> ● 속성값 =
<br>① 수평거리 = 그림자가 수평으로 얼마나 떨어져 있는지 지정. 양수값은 요소의 오른쪽, 음수값은 요소의 왼쪽 (필수)
<br>② 수직거리 = 그림자가 수직으로 얼마나 떨어져 있는지 지정. 양수값은 요소의 위쪽, 음수값은 요소의 아래쪽 (필수)
<br>③ blur = 그림자의 흐림 정도. 값 생략시 0(default). 값이 커질수록 부드러운 그림자 표시. 음수 사용못함 
<br>④ 확장거리 = 그림자의 번짐 정도. 양수값은 모든 방향으로 퍼져나가 박스보다 그림자가 크게 표시. 음수값은 모든 방향으로 그림자가 축소되어 보인다. default(0)
<br>⑤ 그림자 색상 = 그림자 색상지정. 16진수, 색상이름, rgb값 모두 사용 가능. default 검정색
<br>⑥ inset = 박스 안쪽에 그림자 표시. 사용하지 않으면 박스 바깥쪽에 그림자 표시

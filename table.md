* table > caption [>.>col] > (thead [>tr>th]) > tbody [>tr>td] > (tfoot [>tr>td])

 >`<table border="" width="" summary="">`

### `<table>`태그 (표만들때 사용)
1. `<caption>`태그<br>
= 표에 대한 간단한 제목<br>
> caption 또는 summary둘 중 하나는 사용해야 한다.

2. summary = 세부설명. 필수아님.<br>
> 현재 `<talbe border="1" width=100% summary="세부설명">`
>> html 5가 활성화 되면 ``<table border="1" width="100%">
            <summary>세부설명</summary>``
2. `<tr>`태그 <br>
= 행(가로/row)하나 추가

3. `<th>`태그 <br>
= 제목에 들어갈 셀 추가
> ● 속성(scope) =
<br> ① row(태그가 있는 행의 나머지 셀 적용) 
<br> ② col(태그가 있는 열의 나머지 셀에 적용) 
<br> ③ rowgroup(태그가 있는 행 집함의 나머지 모든 셀 적용) 
<br> ④ colgroup(태그가 있는 열 지합의 나머지 모든 셀 적용)
<br> ⑤ auto( 소스를 기본으로 th셀에 적용)

4. `<td>`태그 <br>
= 셀 하나 추가

5. `<col>`태그 <br>
= 여러줄에 걸쳐 있는 열(세로)를 지정

6. `<colgroup>`태그 <br>
= 여러개의 col요소를 하나의 그룹으로 묶음<br>
`<colgroup span="2></colgroup>`이렇게 사용한다.<br>
셀에 대한 width 값이나 디자인적 요소를 사용할때 이용<br>
> rowgroup 없음 => scpoe에 나오는 colgroup과 다름

7. `<thead>`태그 <br>
= 여러 열을 하나의 그룹으로 묶어 표의 헤더로 지정

8. `<tbody>`태그 <br>
= 여러 열을 묶어 표의 본문으로 지정

9. `<tfoot>`태그 <br>
= 여러 열을 묶어 표의 푸터로 지정<br>
thead 다음 그리고 tbody태그 전에 사용한다.

● thead(테이블 안의 제목) / tbody(테이블 안의 내용) / tfoot(표의 합계)<br>
> **읽히는 순서 : thead > tfoot > tbody**
>> 웹표준의 접근성이 높이기 위해 중요한 타이틀(thead) 다음에 테이블에 대한 일관적인 것들(tfoot)을 먼저 읽어준다.
>>> thead / tfoot 은 필수요소는 아니지만 tbody는 필수요소이다.

### `<table>` 속성 (셀 합치기)
1. colspan(가로로 합치기)<br>
= 합칠 행의 개수 `<th|td colspan = "3">내용</th|td>`

2. rowspan(세로로 합치기)<br>
= 합칠 열의 개수 `<th|td rowspan= "3">내용</th|td>`

> `<table>`의 테두리가 안보일 때는 border 값을 준다.
> 티풋은 티풋끼리 함친다.(티풋과 티바디는 합쳐지지 않는다)

#### 테이블 읽는 방향 설정

* scope="row" = 가로로 읽는다.
> 그룹으로 묶인것을 가로로 읽을 땐 scope="rowgroup" 으로 입력한다.

* scope="col" = 세로로 읽는다.
> 그룹으로 묶인것을 세로로 읽을 땐 scope="colgroup" 으로 입력한다.

* 표가 많아서 순서대로 읽어 주고 싶을 때 (ex=금융권)
> `<td headers="고유id(읽어주고 싶은 순서대로 쓴다">text</td>`
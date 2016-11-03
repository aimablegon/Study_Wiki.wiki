### `<table>`태그 (표만들때 사용)
1. `<caption>`태그<br>
= 표에 대한 간단한 제목<br>
> caption 또는 summary둘 중 하나는 사용해야 한다.

2. `<tr>`태그 <br>
= 행(가로/row)하나 추가

3. `<th>`태그 <br>
= 제목에 들어갈 셀 추가
> 속성(scope) = ① row(태그가 있는 행의 나머지 셀 적용) / ② col(태그가 있는 열의 나머지 셀에 적용) / ③ rowgroup(태그가 있는 행 집함의 나머지 모든 셀 적용) ④ colgroup(태그가 있는 열 지합의 나머지 모든 셀 적용) ⑤ auto( 소스를 기본으로 th셀에 적용)

4. `<td>`태그 <br>
= 셀 하나 추가

5. `<col>`태그 <br>
= 여러줄에 걸쳐 있는 열(세로)를 지정

6. `<colgroup>`태그 <br>
= 여러개의 col요소를 하나의 그룹으로 묶음<br>
`<colgroup span="2></colgroup>`이렇게 사용한다.

7. `<thead>`태그 <br>
= 여러 열을 하나의 그룹으로 묶어 표의 헤더로 지정

8. `<tbody>`태그 <br>
= 여러 열을 묶어 표의 본문으로 지정

9. `<tfoot>`태그 <br>
= 여러 열을 묶어 표의 푸터로 지정<br>
thead 다음 그리고 tbody태그 전에 사용한다.

### `<table>` 속성
1. colspan<br>
= 합칠 행의 개수 `<th|td colspan = "3">내용</th|td>`

2. rowspan<br>
= 합칠 열의 개수 `<th|td rowspan= "3">내용</th|td>`


>> `<table>의 테두리가 안보일 때는 border 값을 준다.
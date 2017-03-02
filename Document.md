### 웹페이지를 만들기 위해 이 문서 객체로 사용
1. 여러개의 메서드를 가지고 있다.
<br>① document.getElementById("아이디이름")
<br> 아이디 이름을 인자로 받아서 해당 아이디를 갖고 있는 객체를 반환한다.
<br> 존재하지 않는 아이디를 호출하면 null값이 나온다.
<br> 클래스에 속한 요소를 가지고 올수 없다.
<br>
<br>② document.getElementByClassName("클래스이름")
<br>  이 메서드를 이용하면 클래스에 속하는 요소 집합을 가져올수 있다.
<br>
<br> ③ document.getElementByTagName("")
<br> 지정한 태그명을 가진 요소를 모두 반환한다.
<br>

### 1. font-family
= 웹 문서에서 사용할 글꼴 지정
<br> `{font-family:"글꼴이름"}`

1. 글꼴 설정시 텍스트에 표시
<br> 단, 글꼴 설치가 안되있으면, 각 브라우저의 기본 글꼴로 표시
> 지정한 글꼴이 없을시를 대비해 두번째, 세번째 글꼴까지 지정한다.
>> 두번째 이상의 글꼴 지정시 ,(쉼표)로 구분해서 작성한다.
<br>`{font-family:"맑은고딕","돋움","굴림"}`

2. 기본 글꼴(web-safe font)
<br> ① 영어 기본 글꼴 = ⓐ Sans-serif ⓑ Serif ⓒ Monospanced (자간이 일정한 글꼴) ⓓ Cursive(손글씨 같은 장식용 글꼴) ⓔ Fantasy(주로 제목용으로 사용하는 굵고 특이한 글꼴)
<br> ② 한글 기본 글꼴 =ⓐ 굴림 ⓑ 궁서 ⓒ 돋움 ⓓ 바탕(체)

3. 상속된다.

***

### 2. @font-face (웹폰트)
=  웹문서를 작성할 때 웹문서 안에 글꼴 정보도 함께 저장해서 사용자가 웹문서에 접속하면 글꼴을 사용자 시스템으로 다운로드하게 하는 방식
<br>
 ```
@font-face{
    font-family : 글꼴이름;
    srs:url(글꼴 파일 경로) format(파일유형);
}
````

1. CSS3에서 웹폰트(web font)를 표준으로 채택함.

2. 사용자 시스템에 폰트가 없어도 사용가능

3. 컴퓨터에서 사용하는 글꼴은 트루타입(true type)유형, *.ttf 확장자를 갖는다.
> 트루타입은 파일크기가 크다.

4. 웹에 적합한 유형
> ① *.eot = 익스플로러 8이하 버전 지원
<br>● http://eotfast.com (ttf→eot변환)
<br>② *.woff = 익스플로러 9이상, 파이어폭스, 크롬 지원
<br>● http://people.mozilla.com/~jkew/woff (ttf→woff변환)

5. font-family 지정시 원하는 이름을 지정

6. format 속성 (글꼴종류/ 글꼴파일유형/ 글꼴 파일 확장자)
<br>① web open font format / "woff" / .woff
<br>② truetype / "truetype" / .ttf
<br>③ opentype / "opentype" / .ttf, .otf
<br>④ embedded opentype / "embeddedopentype" / .eot
<br>⑤ SVG 폰트 / "svg" / .svg, .svgz
> ttf파일을 제일 마지막에 써준다. (브라우저에서 사용할수 있는 확장자면, 굳이 ttf파일 다운 하지 않는다)
````
@font-face{
   font-family:'trana';
   src:url('trana.eot'), url('trana.woff) format('woff'), 
   url('trana.ttf') format('truetype');
}
````
● 구굴 웹폰트 
<br> https://www.google.com/fonts/earlyaccess 또는 https://www.google.com/fonts 
<br> (대체적으로 영문으로 되어있고, 유로폰트도 있다)
> 사용할 폰트를 검색 후 링크를 복사해 와서 스타일에 넣는다. (● @import를 쓰고 주소(url)를 쓴다.)
<br> 또는 파이어 폭스에서 웹페이지를 화면에 보이고 나서 shift+F5를 눌러서 스타일 편집기를 누른 후 .css파일을 선택후 font-face내용을 복사해서 붙인다.

***

### 3. font-size
= 글자의 크기 조절
<br> `{font-size:속성값;}`

1. 상대 크기값
<br> =기본 값은 medium (12pt / 16px / 1em)
> xx-small < x-small < small < medium(기본값) < large < x-large < xx-large
<br> 각 글꼴 사이의 크키는 1.2배씩 커지거나 작아진다.

2. 크기값
<br> 직접 글꼴 크기 지정 (음수값 사용안됨)

3. 단위
<br>① px = 모니터에 따라 상대적인 크기 (글자의 높이)
<br>② pt = 보통 문서에서 많이 사용하는 단위
<br>③ em = 퍼센트로 사용해서 한다.
<br>&nbsp;&nbsp;&nbsp; 1em은 100% 이다. 
<br>&nbsp;&nbsp;&nbsp; ex) 16px을 기준으로 12px로 사용하고 싶을때,
<br>&nbsp;&nbsp;&nbsp; 12/16으로 계산한 값을 쓴다.(사용할 폰트 사이즈/16)
<br>&nbsp;&nbsp;&nbsp; 브라우저마다 폰트 사이즈가 다르기 때문에 px보다 em을 사용하는 것이 더 좋다.(em 단위 잘 사용해보장!!)
<br>&nbsp;&nbsp;&nbsp; 반응형, 모바일 사이트에서 많이 보게 된다.
<br>&nbsp;&nbsp;&nbsp; 부모의 아들의 아들의 아들에게 다단계처럼 퍼센트를 줄수 있다.
<br>④ rem =  `{font-size:1em;}`
<br>&nbsp;&nbsp;&nbsp;변경된 em사이즈를 기본 폰트 사이즈로 돌릴 때 사용한다.
<br>⑤ vw = 화면 가로의 길이의 1%가 기본값이다.(화면사이즈의 가로값이 기준이 된다.)
<br>&nbsp;&nbsp;&nbsp;화면의 가로의 값이 1600px 이라면 1vw는 16px이다.
<br>&nbsp;&nbsp;&nbsp;반응형으로 만들때 사용하지만 잘못썻다가 낭패를 볼수 있다. (화면의 크기에 1%이기 때문에)
<br>⑥ vh = 화면 세로의 이의 1%가 기본 값이다.(화면사이즈의 세로값이 기준이 된다.)
<br>&nbsp;&nbsp;&nbsp;화면의 세로의 값이 600px 이라면 1vh는 9px이다.
<br>⑦ vmin = 창을 줄이거나 늘릴떄 가로나 세로의 길이중 짧은 쪽에 맞추어 맞춘다.
<br>⑧ vmax = 창을 줄이거나 늘릴떄 가로나 세로의 길이중 넓은 쪽에 맞추어 맞춘다.

***

### 4. font-style
= 글자를 이탤릭체로 표시할지 말지 결정한다.
<br> `{font-style:속성값};

1. 속성값
<br>① normal = 일반적인 형태
<br>② italic = 이탤릭체로 표시 (이미 디자인되있음 - 웹에서 주로 사용)
<br>③ oblique = 이탤릭체로 표시 (원래 글꼴을 기울이게함)

2. i로 표시하면, 변경할때 i를 다 찾아서 바꿔줘야 한다.

### 5. font-variant
= 작은 대문자로 표시할때 사용
<br> `{font-variant:속성값;}`

1. 속성값
<br>① normal = 일반적인 형태
<br>② small-caps = 작은 대문자로 표시

### 6. font-weight
= 글자의 굵기 지정
<br>`{font-weight:속성값;}`

1. 속성값
<br>① normal :일반적인 형태
<br>② bold :진하게 표시
<br>③ lighter : 원래 굵기보다 연하게 표시
<br>④ bolder : 원래 굵기보다 진하게 표시
<br>⑤ 100~900 사이 : 400이 보통, 700은 진하게.라는 기준으로 숫자를 지정 (100단위)

***
글꼴 속성을 한꺼번에 묶어서 표현하기<br>
`{font:font-style font-variant font-weight font-size/line-height font-family}`
### 설치
1. http://atom.io 로 들어간다
2. Download Windows 또는 Mac Installer 한다.
3. 다운로드 받은 아톰파일을 설치한다.
4. Install 시킨다. 

***

### emmet 설치
1. 아톰을 켠다.
2. File → Settings → Install 를 누른다.
3. Install Packages의 Search packages에서 emmet 을 검색한다.
4. emmet를 다운 받는다.
5. File → Settings → Installed Packages 에서 emmet를 확인 할 수 있다.

***

### emmet사용방법
1. 아톰을 켠다.
2. 새창을 연다.
3. 확장가가 원하는 확장자로 되어 있는지 확인한다.
> HTML, CSS, Java, JavaScript 등등

4. 하단 오른쪽에서 사용하고자 하는 언어를 확인한다.
> HTML, CSS, Java, JavaScript 등등

5. 명령어 문법 또는 태그를 쓴다.

***

### theme변경방법
1. 아톰은 켠다.
2. File → Settings → Theme을 클릭한다.
3. Choose a Theme의 UI Theme에서 색상을 변경한다.

***

## git 사용하기
###git plus설치하기
1. atom 프로그램을 킨다.
2. file → settings → install → install packages 에서 'git plus'를 검색한다.
3. git plus를 설치한다.


### 사용 방법
* ctrl+shift+h 를 누르면 git bash처럼 명령어를 칠수 있다.
* 명령어 pull을 치면 다른컴퓨터에서 원격저장소로 저장시킨 파일을 가져올 수 있다.
* 명령어 add를 누른다.
> github에서 add시키는 것과 같다.

* 명령어 commit를 누르면 오른쪽에 새로운 창이 뜨면서 add시킨 파일에 관해 summary할 수 있는 부분이 나온다.
> summary 작성 후 ctrl+s(저장되어 커밋된다) 시킨다.
>> github에서 commit시키는 것과 같다.(초록색 =잘됨 / 빨강=실패)

* 명령어 push를 누른다.
> push가 성공적으로 이루어지면 페이지 하단에 어디에 저장이 되었는지 확인 된다.


### remote ftp
1. install packages에 들어간다.
2. remote ftp를 설치
3. 설치후 메뉴바에 packages -> remote ftp -> toggle로 들어간다.
4. Edit configuration클릭하여 접속할 ftp 정보 입력
5. 아래 정보 입력
 ````
{
    "protocol": "ftp",
    "host": "호스트주소",
    "port": 21,
    "user": "유저이름",
    "pass": "유저패스워드",
    "promptForPass": false,
    "remote": "파일경로",
    "secure": false,
    "secureOptions": null,
    "connTimeout": 10000,
    "pasvTimeout": 10000,
    "keepalive": 10000,
    "watch": []
}
````

6. connect를 눌러 연결

***

필수 패키지
1. emmet
2. remote-FTP
3. atom-beautify
4. minimap
5. color-picker
6. highlight-selecterd
7. linter(?)
8. tortoise-svn

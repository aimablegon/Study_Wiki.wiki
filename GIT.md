### 설치
1. https://git-scm.com/ 로 들어간다.
2. downloads for windows 또는 mac을 다운 받는다.
3. 다운받은 git 파일을 설치한다.
4. Install 한다.

***

### 명령어
#### git bash

* git 명령어 넣기 위해 사용하는 프로그램

#### 명령어 정리

* git init
> 사용 할 폴더에 git 저장소를 생성한다.

* git status
> 현재 상황과 변경 사항을 조회한다.

* git add 파일명
> 장바구니에 물건을 담듯 stage에 파일들을 올려 놓는다.

* git add *
> 모든 파일을 stage에 모두 올려 놓는다.

* git commit -m "커밋메시지"
> 담아둔 장바구니를 결제하듯 git add한 파일들을 커밋한 메시지와 함께 내 컴퓨터에 저장시킨다.

* git push
>  내 컴퓨터 상에 저장 시킨 파일(commit된 파일)을 github(원격저장소)로 보낸다.

* git config
> 기본 설정을 볼 수 있다.

* git config --global --list
> user list 확인 가능하다.

* git config --global --unset user.name"유저이름"
> user name을 지울수 있다.
>> user name 대신 user email"유저이메일"를 넣으면 유저 이메일도 지울 수 있다.

* clear
> 화면상의 모든 글자를 지워준다.

* ls
> 올린 파일 리스트를 볼 수 있다.

***

### ignore
* 보완상 유지에 좋다.

* 쓰레기 같은 파일들 commit안시킨다.

* https://www.gitignore.io/ 에 들어가서 프로그램 Search 후 download file을 받는다.

* 다운받은 파일을 git하고 있는 폴더에 붙여넣는다.

* 아톰을 켜서 파일을 켜서 제외 시키고 싶은 파일명을 넣는다.
> ex) __.html
>> user라는 단어가 들어간 모든 파일을 제외 시키고 싶을 땐 *을 붙인다.
>>> ex) user*.html


***
### git과 github 연동
* git remote add origin https://주소
> ex) git remote add origin https://github.com/aimablegon/publishing.git
>> 최초의 한번만 지정한다.

* git push -u origin master 
> 최초의 한번만 지정한다.
>> 지정 후 아이디와 비번을 저장한다.
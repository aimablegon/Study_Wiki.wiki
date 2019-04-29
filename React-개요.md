1. UI(User Interfaces)를 만들기 위한 라이브러리이다.
2. controller 기능, ajax 기능, router 기능 없다.
> 이 기능들을 사용하고 싶다면 서드파티 라이브러리를 사용하면 된다.
3. 가볍다.
4. angular를 대체 할수는 없다.(프레임워크이기 때문에)
5. react native app = angular와 react를 같이 사용 할 수 있음.
> 모바일 네이티브앱을 리액트로 만드는 방법

***

### Virtual DOM
1. DOM에 직접 데이터를 넣거나 하는건 비효율적이여서 나온 방식
2. 직접 DOM에 넣는것을 추상화 시킨 개념
3. Virtual DOM은 자바스크립트 객체에 불과하다.
4. 이미 [[렌더링]]된 html을 실제 api dom을 이용해서 처리하는 것보다 빠르다.

***

### 장점
1. Virtual DOM을 사용한다.
2. 배우기가 간단하다.
> controller / directive / template 등과 같이 코드를 분리시키지 않고 component 하나만 사용한다.
3. 뛰어난 메모리 관리, garbage collection, 성능 관리
>garbage collection = 사용자가 신경 쓸 필요없이 자동으로 파일이 삭제되고 남은 찌꺼기를 정리해서 SSD의 빠른 속도를 유지한다.
4. 서버 사이드 [[렌더링]] & 클라이언트 사이드 [[렌더링]] 지원
5. 매우 간편한 UI 수정 및 재사용 가능 (컴포넌트로 만들어서 재사용이 용이하다.)
6. 다른 프레임워크, 라이브러리와 혼용 가능 (특정부분에서만 사용도 가능)
7. 

### 단점
1. 보여지는 view만 사용가능 (ajax, controller 등등 기능 없음)
2. view외의 기능은 다른 라이브러리를 사용하거나, 직접 구현해야 한다.
3. IE8 이하 버전 지원 안함 (react버전 14이하, polyfil 사용으로 IE8 가능)
### 객체에서의 this
1. 자신이 속한 객체라는 것을 자바스크립트에게 명시적으로 알려준다.
<br>하나의 객체안의 함수가 있을때 그 함수 안에서의 변수의 이름앞에 this를 넣는다.
 ````
var song ={
       name : "행진",
       artist : "들국화",
       minutes : 4,
       seconds : 3,
       playing : false,

       play : function(){
             if (!this.playing){
                     this.playing == true;
                     console.log(this.artist + "의" + this.name + "을 재생 중입니다.")
             }
       }
}
````
2. 호출된 메서드안에서 자기 자신이 속한 객체를 가리킬때 사용.

3. 메서드 안에서 파라미터로 사용될 경우 앞에 this를 붙이지 않는다.




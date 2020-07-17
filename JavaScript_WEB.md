목차
==================
1. [자바스크립트 소개](#N1)
2. [HTML에서 JavaScript 로드](#N2)
3. [Browser Object Mode](#N3)



자바스크립트 소개<a id="N1"></a>
------------------
+ html: 정보
+ css: 디자인
+ JavaScript: 웹브라우저, html 제어<a id="move1"></a>
[ ![window객체](https://media.vlpt.us/images/bungouk6829/post/a2cd5b77-f294-4e37-a3bb-f969c14a9e41/window%E1%84%80%E1%85%A2%E1%86%A8%E1%84%8E%E1%85%A6.png) ](#move2)
윈도우 객체: https://velog.io/@bungouk6829/Javascript


HTML에서 JavaScript 로드<a id="N2"></a>
----------------------------------
### 1. inline 방식
+ 태그에 자바스크립트를 직접 기술
+ `<input type="button" onclick="alert('Hello world')" value="Hello world" />`
+ onclick을 소지하고 있는 버튼을 클릭했을 때 onclick의 ""안에 들어있는 js코드 실행(이벤트)
+ 장점: 태그에 연관된 스크립트가 분명하게 드러난다.
+ 단점: 정보와 제어가 섞여있기 때문에 정보로서의 가치가 떨어짐, 유지보수가 쉽지 않다


### 2. script 태그의 이용
+ `<script>js 코드로 해석</script>`: script 태그까지가 html 문법
+ 유지보수를 하기에 좋고 정보와 제어를 구분한다는 점에서 바람직함


### 3. 외부파일 로드
+ `<script src="./script.js"></script>`
+ 보통 body 태그의 마지막에 넣는다
+ 불러와서 사용한다는 점에서 중복을 제거할 수 있고 유지보수의 편의성을 가지고 있다



### 4. onload
+ 스크립트 파일의 위치를 헤드 태그 안으로 옮기면 오류가 날 수 있다
    + ID를 불러왔을 때 아직 body의 엘리먼트가 생성 되지 않았기 때문에 NULL값이 들어감
    + window.onload = function(){ script 태그 안의 코드 }로 해결
    + 웹페이지의 모든 코드가 다읽히고 완성이되면 웹브라우저는 window객체의 onload 메소드를 호출하기 때문에 안의 함수가 실행됨




Browser Object Model<a id="N3"></a>
-----------------------------
+ 웹브라우저를 제어하기 위해서 브라우저가 제공해주는 객체들
+ js를 통해서 새창 열기, 현재창의 URL알아내기 등

### 1. [ 전역객체 window<a id="move2"></a> ](#move1)
+ window 객체는 모든 객체가 소속된 객체
+ 전역객체이면서 창이나 프레임을 의미
+ 전역변수와 함수는 window 객체의 프로퍼티와 메소드


### 2. 사용자와 커뮤니케이션
+ alert: 경고창 onclick="alert('hello world');"
+ confirm: 확인(true), 취소(false)
```html
<input type="button" value="confirm" onclick="func_confirm()" />
<script>
    function func_confirm(){
        if(confirm('ok?')){
            alert('ok');
        } else {
            alert('cancel');
        }
    }
</script>
```
+ prompt: 사용자로부터 입력
```html
<input type="button" value="prompt" onclick="func_prompt()" />
        <script>
            function func_prompt(){
                if(prompt('id?') === 'egoing'){
                    alert('welcome');
                } else {
                    alert('fail');
                }
            }
```
        </script>

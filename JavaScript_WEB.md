목차
==================
1. [자바스크립트 소개](#N1)
2. [HTML에서 JavaScript 로드](#N2)
3. [Browser Object Model](#N3)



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
</script>
```


### 3. Location 객체
+ 현재 브라우저의 창에 열려있는 문서의 URL을 알려주는 객체
    + console.log(location.toString(), location.href);    
    + 두개의 결과 출력, location.href가 좀 더 선호됨
    + console.log(location) = 객체가 가지고 있는 property들을 분석하여 정보 출력
    + alert(location) = alert는 문자열을 출력하기 때문에 location을 문자화 시켜서 출력
+ URL Parsing
    + console.log(location.protocol, location.host, location.port, location.pathname, location.search, location.hash)
    + location.protocol = 웹브라우저와 웹서버가 통신하기 위한 통신 규약 / http:
    + location.host = 컴퓨터를 식별하는 주소 /opentutorials.org
    + location.port = 그 컴퓨터에서 사용하고자는 서비스 식별번호
    + location.pathname = 웹 서버에 접속했을 때 그 웹서버가 가지고있는 어떤 구체적인 정보를 요청 / /course/1375/6634 이런식
    + location.search / ?id=10
    + location.hash / #hash 등
+ URL 변경
    + location.href = "도메인" //이동, 현재 문서를 리로드 하는 것도 가능
    + location = "도메인" //이동22
    + location.reload() //새로고침



### 4. Navigator 객체
+ 자바스크립트를 이용해서 브라우저의 정보를 가져올 수 있다.
+ 크로스 브라우징
    + 표준화 기구에서 만든 기준을 따르지만 그 외의 부분은 자신의 기능에 맞게 꾸린다.
    + 이에 대해 다르게 반응할 수 있도록 도움을 주는 객체가 Navigator
    + 브라우저마저 다르게 동작하는 이슈를 크로스 브라우징이라고한다.
```javascript
console.dir(navigator); //navigator의 속성을 알 수 있다.
console.dir(navigator.appName); //크게 변별력이있지는 않다
console.dir(navigator.appVersion); //브라우저의 버전
console.dir(navigator.userAgent); //브라우저가 서버측으로 전송하는 USER-AGENT HTTP 헤더의 내용
console.dir(navigator.platform); //브라우저가 동작하고 있는 운영체제에 대한 정보
```
+ 기능테스트 


### 5. 창 제어
+ window.open('이름.html') 메소드 = 새 창 생성
    + 인자 생략: 이름이 붙지 않은 새 창 생성
    + '_self': 스크립트가 실행되는 창을 의미
    + '_blank': 새 창을 의미
    + 'ot': 창에 이름을 붙일 수 있음. open을 재실행했을 때 동일한 이름의 창이 있다면 그곳으로 문서로드
    + 세 번쩨 인자(ex>'width=200, height=200, resizable=yes'): 새 창의 모양과 관련된 속성
        + resizable=yes: 창 크기 변경 가능
+ 상호작용
    + window.open은 해당 html 파일을 담고있는 window객체를 리턴값으로 받아온다

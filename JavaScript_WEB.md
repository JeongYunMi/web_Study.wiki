목차
==================
1. [자바스크립트 소개](#N1)
2. [HTML에서 JavaScript 로드](#N2)
3. [Browser Object Model](#N3)
4. [Document Object Model](#N4)
5. [Text](#N5)
6. [문서의 기하학적 특성](#N6)
7. [이벤트](#N7)
8. [jQuery 이벤트](#N8)
9. [네트워크 통신](#N9)


자바스크립트 소개<a id="N1"></a>
------------------
+ html: 정보
+ css: 디자인
+ JavaScript: 웹브라우저, html 제어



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
+ [BOM](https://github.com/JeongYunMi/web_Study/wiki/JS_WEB_BOM)
 


Document Object Model<a id="N4"></a>
-----------------------------
+ [DOM](https://github.com/JeongYunMi/web_Study/wiki/JS_WEB_DOM)


Text 객체<a id="N5"></a>
------------------
![텍스트객체](https://s3.ap-northeast-2.amazonaws.com/opentutorials-user-file/module/904/2257.png)
생활코딩-택스트객체
+ 텍스트 객체는 텍스트 노드에 대한 DOM 객체로 CharcterData를 상속 받는다.
+ DOM에서는 공백이나 줄바꿈도 텍스트 노드 
```html
<p id="target1"><span>Hello world</span></p>
<p id="target2">
    <span>Hello world</span>
</p>
<script>
var t1 = document.getElementById('target1').firstChild; //결과는 <span>
var t2 = document.getElementById('target2').firstChild; //결과는 공백
 
console.log(t1.firstChild.nodeValue); //Hello world출력
try{
    console.log(t2.firstChild.nodeValue);   //없어서 에러
} catch(e){
    console.log(e);
}
console.log(t2.nextSibling.firstChild.nodeValue); //Hello world출력
 
</script>
### 1. 값 API
    + nodeValue
    + data
```html
<ul>
    <li id="target">html</li> 
    <li>css</li>
    <li>JavaScript</li>
</ul>
<script>// document.getElementById('target') = <li id="target">
    var t = document.getElementById('target').firstChild;  //.firstChild = html 이라는 텍스트노드
    console.log(t.nodeValue);
    console.log(t.data);
</script>
```
### 2. 조작 API
    + appendData(textnode.value(추가해줄 값)): 교체해줄 값을 뒤에 추가
    + deleteData(시작, 끝): 시작 위치의 다음부터 끝 숫자까지 위치의 값 삭제 (공백도 카운트)
    + insertData(시작, textnode.value(추가해줄 값)): 기존 데이터에 시작위치부터 추가해줄 값을 사이에 삽입  
    + replaceData(시작, 끝, textnode.value(추가해줄 값)): 시작에서 끝까지를 카운팅하여 그부분을 추가해줄 값으로 대체
        + 기존 문장: Cording everybody!
        + replaceData(5,5,JavaScript);
        + 바뀐 문장: Cordi(JavaScript)erbody!
    + substringData(시작, 끝): 정보 중에 일부의 정보 가공할 때 사용
        + `alert(target.substringData(start.value, end.value));`: target의 시작에서 끝 부분까지를 리턴

    + 형식> textNode.조작API(~~);



문서의 기하학적 특성<a id="N6"></a>
------------------
### 1. 엘리먼트의 위치와 크기
![엘리먼트의 크기나 위치 알아내기](https://s3.ap-northeast-2.amazonaws.com/opentutorials-user-file/module/904/2402.png)
+ `console.log(t.getBoundingClientRect());`: t는 coding이라는 텍스트 노드를 가진 div태그
![결과](https://s3.ap-northeast-2.amazonaws.com/opentutorials-user-file/module/904/2403.png)
+ viewport의 좌표를 사용한다
+ 위 결과에서 coding에서 파란선까지는 패딩, 파란선은 테두리, 파란선부터 끝부분까지는 마진이다
+ width는 마진값은 포함이 안된다
+ IE에서는 width와 height값을 제공하지 않는다
+ 중첩된 엘리먼트(해당 엘리먼트와 body 사이에 어떤 엘리먼트가 있던간에 body를 기준으로 하여 계산한다)
    + t.offsetParent를 사용하여 측정의 기준이되는 엘리먼트를 찾을 수 있다.
    + 만약 부모 중 CSS position의 값이 static인 td, th, table 엘리먼트가 있다면 이 엘리먼트가 offsetParent가 된다
![중첩 엘리먼트](https://s3.ap-northeast-2.amazonaws.com/opentutorials-user-file/module/904/2404.png)
![중첩 엘리먼트 결과](https://s3.ap-northeast-2.amazonaws.com/opentutorials-user-file/module/904/2406.png)


### 2. 뷰포트
+ 스크롤이 존재하는 페이지에서 사용자가 한 번에 볼 수 있는 영역
```html
 <style>
    body{
        padding:0;
        margin:0;
    }
    div{
        border:50px solid #1065e6;
        padding:50px;
        margin:50px;
    }
    #target{
        width:100px;
        height:2000px;
    }
</style>
    <div>
        <div id="target">
            Coding
        </div>
    </div>
 
<script> //setInterval(함수, 숫자(1000이 1초)): 1초마다 함수를 반복호출
var t = document.getElementById('target');
setInterval(function(){
    console.log('getBoundingClientRect : ', t.getBoundingClientRect().top, 'pageYOffset:', window.pageYOffset);
}, 1000) //window.pageYOffset: 스크롤한 크기 40으로 나올경우 40픽셀만큼 스크롤했음을 의미
</script>
```


### 3. 스크롤제어
+ window.scrollTo(0, 1000);
+ 0 = x, 1000= y 1000만큼의 스크롤 이동


### 4. 스크린의 크기
```javascript
console.log('window.innerWidth:', window.innerWidth, 'window.innerHeight:', window.innerHeight);
console.log('screen.width:', screen.width, 'screen.height:', screen.height);
```
+ window.innerWidth, window.innerHeight : inner로 시작하는 API는 뷰포트상의 크기
+ screen.width, screen.height: 사용하고 있는 모니터 해상도의 크기


이벤트 <a id="N7"></a>
----------------
+ [이벤트](https://github.com/JeongYunMi/web_Study/wiki/JS_Event)


jQuery 이벤트<a id="N8"></a>
------------------
+ 크로스 브라우징을 알아서 해결
+ 보다 적은 코드로 이벤트 구현 가능
```html
<input type="button" id="pure" value="pure" />
<input type="button" id="jquery" value="jQuery" />
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
    // 순수하게 구현했을 때
    var target = document.getElementById('pure');
    if(target.addEventListener){
        target.addEventListener('click', function(event){
            alert('pure');
        });
    } else { //기능테스트 조건문
        target.attachEvent('onclick', function(event){
            alert('pure');
        });
    }
 
    // jQuery를 사용했을 때
    $('#jquery').on('click', function(event){//on API
        alert('jQuery');
    })
</script>
```
+ on API
    + .on( events [, selector ] [, data ], handler(eventObject) )
    + event : 등록하고자 하는 이벤트 타입을 지정한다. (예: "click")
    + selector : 이벤트가 설치된 엘리먼트의 하위 엘리먼트를 이벤트 대상으로 필터링함
    + data : 이벤트가 실행될 때 핸들러로 전달될 데이터를 설정함
    + handler : 이벤트 핸들러 함수

+ on API- 필터링
```html
<ul>
    <li><a href="#">HTML</a></li>
    <li><a href="#">CSS</a></li>
    <li><a href="#">JavaScript</a></li>
</ul>
<script  src="http://code.jquery.com/jquery-latest.min.js"></script>
<script>                                         //selector 
    $('ul').on('click','a, li', function(event){ //ul태그 하위의 a태그와 li태그가 선택되었을 때로 필터링
        console.log(this.tagName); //a와 li중 클릭된 태그 출력
    })
</script>
```
    + late binding
```html
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
    $('body').on('click','a, li', function(event){
        console.log(this.tagName);
    })
</script>
<ul>
    <li><a href="#">HTML</a></li>
    <li><a href="#">CSS</a></li>
    <li><a href="#">JavaScript</a></li>
</ul>
```
+ `$('ul').on('click','a, li', function(event)`과 같이 존재하지 않는 태그에 대해서는 이벤트를 달 수 없으나 $('body').on('click','a, li', function(event)라고 하면 존재하지 않는 태그에 대해서도 이벤트를 달 수 있다.


    + 다중 바인딩
        + 하나의 엘리먼트에 여러개의 이벤트 타입을 동시에 등록 가능
```javascript
$('#target').on('focus blur', function(e){ //focus와 blur과 같이 같은 이벤트에 동일한 이벤트 설치
    $('#status').html(e.type);
})
/*
var handler = function(e){
   $(#status).html(e.type);
}
$('#target').on('focus', handler).on('blur',handler);
로도 사용가능*/
```


    + 이벤트 제거
```javascript
<input type="text" id="target"></textarea>
<input id="remove"  type="button" value="remove" />
<p id="status"></p>
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
  var handler = function(e){
    $('#status').text(e.type+Math.random());
  };
  $('#target').on('focus blur', handler)
  $('#remove').on('click' , function(e){
    $('#target').off('focus blur', handler); //몇개의 이벤트가 등록되어있던 한 방에 정리
    console.log(32);
  })
</script>
```



네트워크 통신 <a id="N9"></a>
------------------
+ 자바 스크립트를 이용해서 내부적으로 통신을 할 수 있는 방법

### 1. Ajax(Asynchronous JavaScript and XML)
+ 비동기적 자바스크립트와 XML
+ 자바 스크립트를 이용해서 비동기적으로 서버와 브라우저가 데이터를 주고받는 방식
+ 사용하는 API: XMLHttpRequest
```javascript
<p>time : <span id="time"></span></p>
<input type="button" id="execute" value="execute" />
<script>
document.querySelector('input').addEventListener('click', function(event){
    var xhr = new XMLHttpRequest();
    xhr.open('GET', './time.php'); //get방식으로 time.php와 통신하겠다
    xhr.onreadystatechange = function(){ //통신하며 상태가 변할 때마다 onreadystatechange호출
        if(xhr.readyState === 4 && xhr.status === 200){ //통신이 완료했고 성공했을 경우
            document.querySelector('#time').innerHTML = xhr.responseText; //서버에서 받아온 값을 넣어주겠다.
        }
    }
    xhr.send(); //send가 호출될 때 xhr.open('GET', './time.php');로 통신을 시작
}); 
</script> 
```
+ post방식
```html
<p>time : <span id="time"></span></p>
<select id="timezone">
    <option value="Asia/Seoul">asia/seoul</option>
    <option value="America/New_York">America/New_York</option>
</select>
<select id="format">
    <option value="Y-m-d H:i:s">Y-m-d H:i:s</option>
    <option value="Y-m-d">Y-m-d</option>
</select>
<input type="button" id="execute" value="execute" />
<script>
document.querySelector('input').addEventListener('click', function(event){
    var xhr = new XMLHttpRequest();
    xhr.open('POST', './time2.php');
    xhr.onreadystatechange = function(){
        document.querySelector('#time').innerHTML = xhr.responseText;
    }
    xhr.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
    var data = '';
    data += 'timezone='+document.getElementById('timezone').value;
    data += '&format='+document.getElementById('format').value;
    xhr.send(data); 
});
</script> 
```
    + timezone=Asia/Seoul&format=Y=m-d
    + 값과 값 구분 &
    + 값의 이름과 값의 내용 =


### 2. JSON(JavaScript Object Notation)
+ 자바 스크립트에서 객체를 만들 때 사용하는 표현식
    + `var person = {"height":174, "job":"programmer"}` - 객체
    + `var member = ["height", "job","programmer"]` - 배열
    + 배열이나 객체 상태 그대로 보낼 수 있는 방식이 없다
    + 이러한 불편을 해소하기 위해 만든 규칙 json
    + 줄바꿈시 \처리
+ API
    + JSON.parse(): 인자로 전달된 문사열을 자바스크립트의 데이터로 변환한다.
```
> var info = '{\
   "font_face" : "iconsolata",\
   "font_size": 30,\
   "ignored_packages":\
   [\
   ],\
   "line_numbers": false\
}'

> info
"{ "font_face" : "iconsolata", "font_size": 30, "ignored_packages": [  ], "line_numbers": false}"

> var infoobj = JSON.parse(info);
{font_face: "iconsolata", font_size: 30, ignored_packages: Array(0), line_numbers: false}
```

    + JSON.stringify(): 인자로 전달된 자바스크립트의 데이터를 문자열로 변환한다.


### 3. JSON 포맷을 이용한 Ajax 통신
```
<?php
$timezones = ["Asia/Seoul", "America/New_York"];
header('Content-Type: application/json');
echo json_encode($timezones);//php데이터를 json 형식으로 전환
?> //결과: ["Asia\/Seoul","America\/New_York"]
```
```html
<p id="timezones"></p>
<input type="button" id="execute" value="execute" />
<script>
document.querySelector('input').addEventListener('click', function(event){
var xhr = new XMLHttpRequest();
xhr.open('GET', './time2.php');
xhr.onreadystatechange = function(){
if(xhr.readyState === 4 && xhr.status === 200){
var _tzs = xhr.responseText;
var tzs = JSON.parse(_tzs); // 서버에서 전송한 json 데이터를 자바스크립트 배열로 전환
var _str = '';
for(var i = 0; i< tzs.length; i++){
_str += '<li>'+tzs[i]+'</li>';
}
_str = '<ul>'+_str+'</ul>';
 
  document.querySelector('#timezones').innerHTML = _str;
      }
   }
xhr.send(); 
}); 
</script> 
```


### 4. jQuery Ajax 통신
+ jOuery를 이용하여 Ajax를 사용하게 되면 크로스 브라우징 이슈가 제이쿼리에 의해 해결된다
+ 여러가지 편리한 가능 제공
+ [jQuery Ajax API](https://api.jquery.com/category/ajax/)
+ jQuery.ajax( url [, settings ] )
    + $.ajax(url, settings)
    + data: 서버로 데이터를 전송할 때 이 옵션을 사용한다.
    + dataType: 서버측에서 전송한 데이터를 어떤 형식의 데이터로 해석할 것인가를 지정한다. 값으로 올 수 있는 것은 xml, json, script, html이다. 형식을 지정하지 않으면 jQuery가 알아서 판단한다.
    + success: 성공했을 때 호출할 콜백을 지정한다. Function( PlainObject data, String textStatus, jqXHR jqXHR )
    + type: 데이터를 전송하는 방법을 지정한다. get, post를 사용할 수 있다.

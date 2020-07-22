이벤트(Event)
-------------
+ 어떤 사건을 의미
+ 브라우저에서의 사건
    + 사용자가 클릭을 했을 '때'
    + 스크롤을 했을 '때'
    + 필드의 내용을 바꾸었을 했을 '때'
+ event target: 이벤트가 발생하는 대상
    + 버튼 태그가 눌려 이벤트가 일어난다면, 버튼이 타겟이 된다
+ event type: 이벤트의 종류
    + onclick, onchange, scroll, mousemove등
    + [브라우저에서 지원하는 이벤트의 종류](https://developer.mozilla.org/en-US/docs/Web/Reference/Events)
+ event handler: 이벤트가 발생했을 때 동작하는 코드를 의미
    + alert(window.location)이 해당


이벤트 등록방법
--------------------
### 1. inline
+ 이벤트를 이벤트 대상의 태그 속성으로 지정
+ 이벤트가 발생한 대상을 필요로 하는 경우 this를 통해서 참조할 수 있다.
```html
<!--자기 자신을 참조하는 불편한 방법-->
<input type="button" id="target" onclick="alert('Hello world, '+document.getElementById('target').value);" value="button" />
<!--this를 통해서 간편하게 참조할 수 있다-->
<input type="button" onclick="alert('Hello world, '+this.value);" value="button" />
```
+ 태그에 이벤트가 속해 있어 이벤트의 소재를 파악하는 것이 편리하지만 정보(html)와 제어(javascript)가 혼재 된 형태이기 때문에 바람직하지 않다


### 2. 프로퍼티 리스너
+ 이벤트 대상에 해당하는 객체의 프로퍼티로 이벤트를 등록하는 방식
+ 인라인 방식에 비하여 정보와 제어를 분리할 수 있음
```html
<input type="button" id="target" value="button" />
<script>
    var t = document.getElementById('target');
    t.onclick = function(event){ //function(){} 이벤트 핸들러의 첫번째 인자로 이벤트 객체를 보내줌
        alert('Hello world'+event.target.value); //현재발생한 이벤트에 대한 다양한 정보를 얻을 수 있다.
    }  //event가 가지고 있는 프로퍼티 중 target은 이벤트가 호출된 시점에서 이벤트가 어디서 발생했는지 알려주는 프로퍼티
</script>
//console.dir(event)를 하면 event가 가지고 있는 프로퍼티 조회 가능
//ie8이하 버전
<input type="button" id="target" value="button" />
<script>
    var t = document.getElementById('target');
    t.onclick = function(event){
        var event = event || window.event;
        var target = event.target || event.srcElement;
        alert('Hello world, '+target.value) 
    }
</script>
```



### 3. addEventListener() (권장)
```html
<input type="button" id="target" value="button" />
<script>
    var t = document.getElementById('target');
    t.addEventListener('click', function(event){ //'Click'이라는 행동을 했을 때
        alert('Hello world, '+event.target.value); //함수호출(프로퍼티 방식과 같이 첫번째 인자로 event객체를 받음)
    });
</script>


//ie8이하 버전에서 맞지 호환이 되지 않는 크로스 브라우징 이슈 해결
var t = document.getElementById('target');
if(t.addEventListener){
    t.addEventListener('click', function(event){
        alert('Hello world, '+event.target.value);
    }); 
} else if(t.attachEvent){
    t.attachEvent('onclick', function(event){
        alert('Hello world, '+event.target.value);
    })
}


<input type="button" id="target" value="button" />
<script>   //하나의 이벤트 대상에 복수의 동일 이벤트 타입리스너 등록가능
    var t = document.getElementById('target');
    t.addEventListener('click', function(event){
        alert(1);
    });  //순차적으로 실행
    t.addEventListener('click', function(event){ 
        alert(2);
    });
</script>
//프로퍼티 방식의 경우 마지막에 등록된 부분만 출력


<input type="button" id="target1" value="button1" />
<input type="button" id="target2" value="button2" />
<script>
    var t1 = document.getElementById('target1');
    var t2 = document.getElementById('target2');
    function btn_listener(event){
        switch(event.target.id){  //넘어온 이벤트 객체의 id값을 받아옴
            case 'target1': 
                alert(1);
                break;
            case 'target2':
                alert(2);
                break;
        }
    }  // 이벤트 객체를 이용하면 복수의 엘리먼트에 하나의 리스너를 등록해서 재사용할 수 있다. 
    t1.addEventListener('click', btn_listener);
    t2.addEventListener('click', btn_listener);
</script>
```



이벤트 전파
--------------------
```html
<html>
   <body>
      <fieldset>
         <input type="button" id="target" value="target">
      </fieldset>
   </body>
</html>
```
+ 위와 같은 상황에서 버튼의 이벤트와 fieldset의 이벤트, body의 이벤트가 중첩이 될 수 있음

1. 캡처링: 버튼을 클릭했을 때 부모의 이벤트부터 자식 이벤트까지 순차적으로 실행됨
```html
<html>
    <head>
        <style>
            html{border:5px solid red;padding:30px;}
            body{border:5px solid green;padding:30px;}
            fieldset{border:5px solid blue;padding:30px;}
            input{border:5px solid black;padding:30px;}
        </style>
    </head>
    <body>
        <fieldset>
            <legend>event propagation</legend>
            <input type="button" id="target" value="target">          
        </fieldset>
        <script>
        function handler(event){
            var phases = ['capturing', 'target', 'bubbling']
            console.log(event.target.nodeName, this.nodeName, phases[event.eventPhase-1]);
        }

        //event.target.nodeName = 클릭한 지점에 가까운 곳의 이름
        //this.nodeName = 클릭이 일어나서 이벤트 핸들러가 호출된 타겟, 버튼을 눌렀을 때는 input
        //event.eventPhase 현재 이벤트 핸들러가 호출될 때 그 호출된 곳이 캡쳐링이었다면 event.eventPhase = 1
        //                                                            버블링이었다면 event.eventPhase = 3
        //                        가장 깊숙한 곳(말단 자식 엘리먼트)에 있는 엘리먼트라면 event.eventPhase = 1

        document.getElementById('target').addEventListener('click', handler, true);
        document.querySelector('fieldset').addEventListener('click', handler, true);
        document.querySelector('body').addEventListener('click', handler, true);
        document.querySelector('html').addEventListener('click', handler, true);
        </script>
    </body>
</html>
```
```
INPUT HTML capturing
INPUT BODY capturing
INPUT FIELDSET capturing
INPUT INPUT target
```

2. 버블링: 버튼을 클릭했을 때 자식 이벤트부터 부모이벤트까지 순차적으로 실행됨
```javascript
document.getElementById('target').addEventListener('click', handler, false);
document.querySelector('fieldset').addEventListener('click', handler, false);
document.querySelector('body').addEventListener('click', handler, false);
document.querySelector('html').addEventListener('click', handler, false);
```
```
INPUT INPUT target
INPUT FIELDSET bubbling
INPUT BODY bubbling
INPUT HTML bubbling
```

+ 3. 중간에 가로막는법
```javascript
// 바디에서 끝내겠다!
function handler(event){
    var phases = ['capturing', 'target', 'bubbling']
    console.log(event.target.nodeName, this.nodeName, phases[event.eventPhase-1]);
}
function stophandler(event){
    var phases = ['capturing', 'target', 'bubbling']
    console.log(event.target.nodeName, this.nodeName, phases[event.eventPhase-1]);
    event.stopPropagation();
}
document.getElementById('target').addEventListener('click', handler, false);
document.querySelector('fieldset').addEventListener('click', handler, false);
document.querySelector('body').addEventListener('click', stophandler, false);
document.querySelector('html').addEventListener('click', handler, false);
```
```
INPUT INPUT target
INPUT FIELDSET bubbling
INPUT BODY bubbling
```


기본동작의 취소
--------------------
+ 기본 이벤트
    + 텍스트 필드에 포커스를 준 상태에서 키보드를 입력하면 텍스트가 입력된다.
    + 폼에서 submit 버튼을 누르면 데이터가 전송된다.
    + a 태그를 클릭하면 href 속성의 URL로 이동한다.
+ 1. inline
```html
<p>
    <label>prevent event on</label><input id="prevent" type="checkbox" name="eventprevent" value="on" />
</p>
<p>
    <a href="http://opentutorials.org" onclick="if(document.getElementById('prevent').checked) return false;">opentutorials</a>
</p>
<p>
    <form action="http://opentutorials.org" onsubmit="if(document.getElementById('prevent').checked) return false;">
            <input type="submit" />
    </form>
</p>
```

+ 2. 프로퍼티
```html
<p>
    <label>prevent event on</label><input id="prevent" type="checkbox" name="eventprevent" value="on" />
</p>
<p>
    <a href="http://opentutorials.org">opentutorials</a>
</p>
<p>
    <form action="http://opentutorials.org">
            <input type="submit" />
    </form>
</p>
<script>
    document.querySelector('a').onclick = function(event){
        if(document.getElementById('prevent').checked)
            return false;
    };
     
    document.querySelector('form').onclick = function(event){
        if(document.getElementById('prevent').checked)
            return false;
    };
 
</script>
```

+ 3. addEventListener
```html
<p>
            <label>prevent event on</label><input id="prevent" type="checkbox" name="eventprevent" value="on" />
        </p>
        <p>
            <a href="http://opentutorials.org">opentutorials</a>
        </p>
        <p>
            <form action="http://opentutorials.org">
                    <input type="submit" />
            </form>
        </p>
        <script>
            document.querySelector('a').addEventListener('click', function(event){
                if(document.getElementById('prevent').checked)
                    event.preventDefault();
            });
             
            document.querySelector('form').addEventListener('submit', function(event){
                if(document.getElementById('prevent').checked)
                    event.preventDefault();
            });
 
        </script>
```


이벤트 타입
--------------------
### 폼
+ 1. submit
    + 전송 전에 텍스트 필드에 값이 입력 되었는지를 확인하고 만약 값이 입력되지 않았다면 전송을 중단한다
```html
<form id="target" action="result.html">
    <label for="name">name</label> <input id="name" type="name" />
    <input type="submit" />
</form>
<script>
var t = document.getElementById('target');
t.addEventListener('submit', function(event){
    if(document.getElementById('name').value.length === 0){
        alert('Name 필드의 값이 누락 되었습니다');
        event.preventDefault();
    }
});
</script>
```

+ 2. change
    + 폼 컨트롤의 값이 변경 되었을 때 발생하는 이벤트
    + input(text,radio,checkbox), textarea, select 태그에 적용
```html
<p id="result"></p>
<input id="target" type="name" />
<script>
var t = document.getElementById('target');
t.addEventListener('change', function(event){
    document.getElementById('result').innerHTML=event.target.value;
});    // innerHTML = <p id="result">[event.target.value]</p>
</script>
```

+ 3. blur, focus
    + focus는 엘리먼트에 포커스가 생겼을 때, blur은 포커스가 사라졌을 때 발생하는 이벤트
    + <base>, <bdo>, <br>, <head>, <html>, <iframe>, <meta>, <param>, <script>, <style>, <title>를 제외한 모든 태그에 발생
```html
<input id="target" type="name" />
<script>
var t = document.getElementById('target');
t.addEventListener('blur', function(event){
    alert('blur');  
});
t.addEventListener('focus', function(event){
    alert('focus'); 
});
</script>
```

### 문서로딩
+ 웹페이지를 프로그래밍적으로 제어하기 위해서는 웹페이지의 모든 요소에 대한 처리가 끝나야 한다
+ 이것을 알려주는 이벤트 load, DOMContentLoaded
    + 제어를 위한 스크립트 태그를 바디태그의 맨 아래쪽에 위치시키기도 한다.
+ load 
```javascript
window.addEventListener('load', function(){
    var t = document.getElementById('target');
    console.log(t);
})
```
    + 문서 내의 모든 리소스의 다운로드가 끝난 후에 실행되기 때문에 구동이 너무 지연되는 부작용 초래
+ DOMContentLoaded
```javascript
window.addEventListener('load', function(){
        console.log('load');
})
window.addEventListener('DOMContentLoaded', function(){
        console.log('DOMContentLoaded');
})
```
+ 문서에서 스크립트 작업을 할 수 있을 때 실행되기 때문에 이미지 다운로드를 기다릴 필요가 없다


### 마우스
+ 1. 이벤트 타입
    + click: 클릭했을 때 발생하는 이벤트. 
    + dblclick: 더블클릭을 했을 때 발생하는 이벤트
    + mousedown: 마우스를 누를 때 발생
    + mouseup: 마우스버튼을 땔 때 발생
    + mousemove: 마우스를 움직일 때
    + mouseover: 마우스가 엘리먼트에 진입할 때 발생
    + mouseout: 마우스가 엘리먼트에서 빠져나갈 때 발생
    + contextmenu: 컨텍스트 메뉴가 실행될 때 발생
+ 2. 키보드 조합: 마우스 이벤트가 호출될 때 특수키의 눌려짐 상태 감지
    + event.shiftKey
    + event.altKey
    + event.ctrlKey
+ 3. 마우스 포인터의 위치는 이벤트 객체의 clientX와 clientY 사용
+ [예제확인](https://opentutorials.org/course/1375/6766)
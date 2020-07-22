제어대상 찾기
------------------------
### 1. document.getElementsByTagName
+ 문서 전체에서 해당 태그를 가지고 있는 엘리먼트들을 가지고와서 유사배열을 리턴
```javascript
var ul = document.getElementsByTagName('ul')[0]; //ul태그 중에 0번째 엘리먼트
var lis = ul.getElementsByTagName('li');//ul의 자식 중 li태그인 엘리먼트
```

### 2. document.getElementsByClassName
+ 문서 전체에서 해당 클래스인  엘리먼트들을 가지고와서 유사배열을 리턴

### 3. document.getElementById
+ 문서 전체에서 해당 id인 엘리먼트 하나만을 리턴


### 4. document.querySelector 
+ css 선택자를 이용하여 객체를 조회하는 방법
+ 기본적으로 첫 객체만이 조회됨
```javascript
var li = document.querySelector('li'); //css 선택자를 이용하여 태그 조회
var li = document.querySelector('.active'); //css 선택자를 이용하여 클래스 조회
```
+ document.querySelectorAll
    + 모든 객체를 조회


jQuery
------------------------------
+ 자주 사용하는 로직을 재사용할 수 있도록 고안된 소프트웨어 라이브러리

### 1. 사용법
```javascript
<script  src="http://code.jquery.com/jquery-latest.min.js"></script>
<script>
jQuery( document ).ready(function( $ ) {
      $('body').prepend('<h1>Hello world</h1>'); //태그의 이름이 body인 엘리먼트 앞쪽에
                                                //<h1>Hello world</h1>를 추가
    });
</script>
```


### 2. 기본문법
+ $('li').css('color', 'red');
+ $: jQuery function
+ li: css 선택자
+ .: jQuery 함수가 리턴한 어떤 객체(들)
+ css: 리턴한 객체들에 대해 css 메소드를 호출하겠다
+ `$('$active').css('color', 'red').css('textDecoration', 'underline');`


HTMLElement
------------------------------
+ getElement*의 리턴값을 보여준다
```javascript
var li = document.getElementById('active');
console.log(li.constructor.name); //document.getElementById : 리턴 데이터 타입은 HTMLLIELement
var lis = document.getElementsByTagName('li');
console.log(lis.constructor.name); //document.getElementsByTagName : 리턴 데이터 타입은 HTMLCollection

```
+[HTMLElement - 생활코딩](https://opentutorials.org/course/1375/6665)



HTMLCollection
-------------------
+ 목록이 실시간으로 갱신된다
```html
<!DOCTYPE html>
<html>
<body>
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li id="active">JavaScript</li>
</ul>
<script>
console.group('before');
var lis = document.getElementsByTagName('li');
for(var i = 0; i < lis.length; i++){
    console.log(lis[i]);
}
console.groupEnd();
console.group('after');
lis[1].parentNode.removeChild(lis[1]); /lis의 두번째 엘리먼트를 삭제
for(var i = 0; i < lis.length; i++){
    console.log(lis[i]); //갱신되어 나타난다
}
console.groupEnd();
</script>
</body>
</html>
```


jQuery 객체
------------------
+ jQuery 함수의 리턴값으로 jQuery 함수를 이용해서 선택한 엘리먼트들에 대해서 처리할 작업을 프로퍼티로 가지고 있는 객체
+ li.css('text-decoration', 'underline'); = 설정
+ li.css('text-decoration'); = 값을 가져오기,
+ 설정할 때는 암시적 반복이라고 하여 모든 값을 고쳐주지만 가져오기를 할 때에는 첫 번째로 등장하는 엘리먼트의 속성만을 가져옴
+ jQuery 객체.length를 통해 몇개의 엘리먼트가 있는지 알 수 있음
+ jQuery 객체.map(함수(index(엘리먼트의 순서), elem(각각의 엘리먼트)){}): 제이쿼리 객체의 엘리먼트들을 하나하나 순회할 때마다 함수를 호출
    + elem는 dom 객체(잘 구분안가)
+ jQuery 객체 API
    + [api](https://api.jquery.com/)



Element 객체
--------------------------
![객체 이미지](https://s3.ap-northeast-2.amazonaws.com/opentutorials-user-file/module/904/2240.png)
생활코딩 이미지
+ var t = doucument.getElementById('active');
    + t는 active라는 id를 가진 엘리먼트
    + t는 HTMLLIElement이고, HTMLLIElement는 HTMLElement를 상속받는다.
+ Element(DOM)는 HTML만을 제어하기 위한 모델이 아니기 때문에 일반적인 규격만을 정의하고 각각의 구체적인 언어를 위한 기능은 HTMLElement나 다른 객체를 통해서 추가하여 사용하고 있다
+ [주요기능](https://opentutorials.org/course/1375/6681)
+ 식별자 API
    + Element.tagName = 해당 엘리먼트의 태그이름을 알아낸다. 변경은 X
    + console.log(document.getElementById('active').tagName)
        + document.getElementById('active')는 HTMLLIElement이고 이는 Element의 상속이기 때문에 사용가능
    + Element.id = 단 하나만 등장할 수 있는 식별자
        + 변경 가능
    + Element.className = 여러개의 엘리먼트를 그룹핑
    + Element.classList = className보다 편리
+ 조회 API
    + 조회의 범위를 줄일 수 있음
+ 속성 API
    + 속성은 HTML에서 태그명만으로는 부족한 정보를 보충한다.
    + 앵커 태그 t에서 t.getAttribute('href') 등으로 정보를 빼올 수 있다. ''는 id, title 등을 지원
    + t.setAttribute('href', 'naver.com'), t.remove('title'), t.hasAttribute('href', 'naver.com')식의 방식으로도 사용가능
+ 속성과 프로퍼티
    + 모든 엘리먼트의 HTML 속성은 자바스크립트 객체의 속성과 프로퍼티로 제어 가능하다
```javascript
var target = document.getElementById('target');
// attribute 방식(속성)
target.setAttribute('class', 'important');
// property 방식
target.className = 'important';
```
```javascript
//현재 웹페이지가 http://localhost/webjs/Element/attribute_api/demo3.html 일 때 
var target = document.getElementById('target');
// http://localhost/webjs/Element/attribute_api/demo1.html 
console.log('target.href', target.href);
// ./demo1.html 
console.log('target.getAttribute("href")', target.getAttribute("href"));
```

+ jQuery 속성 제어 API
    + DOM의 setAttribute, getAttribute에 대응 되는 메소드는 attr이고 removeAttribute에 대응되는 메소드는 removeAttr이 있다
```html
<a id="target" href="http://opentutorials.org">opentutorials</a>
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
var t = $('#target');
console.log(t.attr('href')); //http://opentutorials.org
t.attr('title', 'opentutorials.org'); // title 속성의 값을 설정한다.
t.removeAttr('title'); // title 속성을 제거한다.
</script>
```
    + 속성과 프로퍼티의 구분
```html
<a id="t1" href="./demo.html">opentutorials</a>
<input id="t2" type="checkbox" checked="checked" />
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
// 현재 문서의 URL이 아래와 같다고 했을 때
// http://localhost/jQuery_attribute_api/demo2.html
var t1 = $('#t1');
console.log(t1.attr('href')); // ./demo.html 
console.log(t1.prop('href')); // http://localhost/jQuery_attribute_api/demo.html 
 
var t2 = $('#t2');
console.log(t2.attr('checked')); // checked
console.log(t2.prop('checked')); // true
</script>
```
    + 프로퍼티를 어떤 이름으로 사용하던 올바르게 보정
```html
<div id="t1">opentutorials</div>
<div id="t2">opentutorials</div>
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
$('#t1').prop('className', 'important'); 
$('#t2').prop('class', 'current');  
</script>
```

+ jQuery 조회 범위 제한
    + 조회의 범위를 어떤 객체의 하위 엘리먼트로 줄이고 싶을 때 쓰는 2가지 방법
```html
<ul>
    <li class="marked">html</li>
    <li>css</li>
    <li id="active">JavaScript
        <ul>
            <li>JavaScript Core</li>
            <li class="marked">DOM</li>
            <li class="marked">BOM</li>
        </ul>
    </li>
</ul>
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
    $( ".marked", "#active").css( "background-color", "red" );
    $( "#active .marked").css( "background-color", "red" );
</script>
```
    + find()
        + $('#active').find('.marked').css("background-color", "red" ); 
        + id가 active인 엘리먼트의 하위객체 중 클래스 이름이 marked인 객체를 반환
        + id가 active인 엘리먼트의 폰트컬러를 파란색으로 한 다음에 그중에서 클래스 이름이 marked인 엘리먼트만 백그라운드 색을 붉은 색으로 주고싶을 때
        + $('#active').css('color', 'blue').find('.marked').css("background-color", "red" )




node 객체
--------------------------
[주요기능 - 생활코딩](https://opentutorials.org/course/1375/6698)
+ node 관계 API
    + Node.childNodes: 자식노드들을 유사배열에 담아서 리턴한다.
    + Node.firstChild: 첫번째 자식노드
    + Node.lastChild: 마지막 자식노드
    + Node.nextSibling: 다음 형제 노드
    + Node.previousSibling: 이전 형제 노드
+ node 종류 API
    + Node.nodeType: node의 타입을 의미
```javascript
for(var name in Node){
   console.log(name, Node[name]);
}
```
```
ELEMENT_NODE 1 
ATTRIBUTE_NODE 2 
TEXT_NODE 3 
CDATA_SECTION_NODE 4 
ENTITY_REFERENCE_NODE 5 
ENTITY_NODE 6 
PROCESSING_INSTRUCTION_NODE 7 
COMMENT_NODE 8 
DOCUMENT_NODE 9 
DOCUMENT_TYPE_NODE 10 
DOCUMENT_FRAGMENT_NODE 11 
NOTATION_NODE 12 
DOCUMENT_POSITION_DISCONNECTED 1 
DOCUMENT_POSITION_PRECEDING 2 
DOCUMENT_POSITION_FOLLOWING 4 
DOCUMENT_POSITION_CONTAINS 8 
DOCUMENT_POSITION_CONTAINED_BY 16 
DOCUMENT_POSITION_IMPLEMENTATION_SPECIFIC 32
```
    + Node.nodeName: node의 이름(태그명)을 의미
+ [Node 변경 API - 추가](https://opentutorials.org/course/1375/6701)
```html
<ul id="target">
    <li>HTML</li>
    <li>CSS</li>
</ul>
<input type="button" onclick="callAppendChild();" value="appendChild()" />  //버튼 입력시 callAppendChild() 호출
<input type="button" onclick="callInsertBefore();" value="insertBefore()" /> //버튼 입력시 callInsertBefore() 호출
<script>
    function callAppendChild(){
        var target = document.getElementById('target'); 
        var li = document.createElement('li');     //li태그의 엘리먼트 생성
        var text = document.createTextNode('JavaScript'); //textnode 만듦
        li.appendChild(text);  //만든 엘리먼트와 텍스트 연결
        target.appendChild(li); //ul태그의 마지막 자식으로 추가
    }
 
    function callInsertBefore(){
        var target = document.getElementById('target');
        var li = document.createElement('li');
        var text = document.createTextNode('jQuery');
        li.appendChild(text);
        target.insertBefore(li, target.firstChild); //만들어진 엘리먼트를 ul태그의 첫번째 자식 이전에 등록 
    }
</script>
```

+ node의 변경 API - 삭제
```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li id="target">JavaScript</li> 
</ul>
<input type="button" onclick="callRemoveChild();" value="removeChild()" />
<script>
    function callRemoveChild(){
        var target = document.getElementById('target'); 
        target.parentNode.removeChild(target); //id가 target인 노드를 지우기 위해서 그 부모 노드를 가져와야한다.
    }
</script>
```

+ node의 변경 API - 변경
```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li id="target">JavaScript</li>
</ul>
<input type="button" onclick="callReplaceChild();" value="replaceChild()" />
<script>
    function callReplaceChild(){
        var a = document.createElement('a'); //앵커태그를 가진 엘리먼트 생성
        a.setAttribute('href', 'http://opentutorials.org/module/904/6701'); //만들어진 앵커태그에 URL연결
        a.appendChild(document.createTextNode('Web browser JavaScript')); //텍스트와 연결
 
        var target = document.getElementById('target'); //바꿀 id 지정
        target.replaceChild(a,target.firstChild); //넣을 엘리먼트와 교체하려고 하는 내용을 교체
    }
</script>
```

+ jQuery 노드 변경 API
    + jQuery에서 노드를 제어하는 기능은 주로 [Manipulation](http://api.jquery.com/category/manipulation/) 카테고리에 속해 있다. 
    + 추가
![추가 관련 메소드 4가지](https://s3.ap-northeast-2.amazonaws.com/opentutorials-user-file/module/904/2278.png)
        + before: 해당 태그 전에 추가
        + after: 해당 태그 이후에 추가
        + prepend: 해당 태그 컨텐츠 전에 추가
        + append: 해당 태그 컨텐츠 후에 추가
        + ex> $('.target').before('`<div>before</div>`');
    + 삭제
        + remove: 선택된 엘리먼트를 제거
        + empty: 선택된 엘리먼트의 텍스트 노드 제거
```html
<div class="target" id="target1">
    target 1
</div>
 
<div class="target" id="target2">
    target 2
</div>
 
<input type="button" value="remove target 1" id="btn1" />
<input type="button" value="empty target 2" id="btn2" />
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
    $('#btn1').click(function(){
        $('#target1').remove();
    })
    $('#btn2').click(function(){
        $('#target2').empty();
    })
</script>
```

    + 바꾸기
        + replaceWith: 제어대상 먼저 지정
        + replaceAll: 제어대상을 인자로 전달
```html
<div class="target" id="target1">
    target 1
</div>
 
<div class="target" id="target2">
    target 2
</div>
 
<input type="button" value="replaceAll target 1" id="btn1" />
<input type="button" value="replaceWith target 2" id="btn2" />
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
    $('#btn1').click(function(){
        $('<div>replaceAll</div>').replaceAll('#target1');
    })
    $('#btn2').click(function(){
        $('#target2').replaceWith('<div>replaceWith</div>');
    })
</script>
```

    + 복제
```html
<div class="target" id="target1">
    target 1
</div>
 
<div class="target" id="target2">
    target 2
</div>
 
<div id="source">source</div>
 
<input type="button" value="clone replaceAll target 1" id="btn1" />
<input type="button" value="clone replaceWith target 2" id="btn2" />
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
    $('#btn1').click(function(){
        $('#source').clone().replaceAll('#target1');
    })
    $('#btn2').click(function(){
        $('#target2').replaceWith($('#source').clone());
    })
</script>
```


    + 이동
```html
<div class="target" id="target1">
    target 1
</div>
 
<div id="source">source</div>
 
<input type="button" value="append source to target 1" id="btn1" />
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
<script>
    $('#btn1').click(function(){
        $('#target1').append($('#source'));
    })
</script>
```

Document 객체
------------------------
+ 문서 전체를 대표하는 객체
```javascript
//document 객체는 window 객체의 소속이다.
console.log(window.document);
//document 객체의 자식으로는 Doctype과 html이 있다. 
console.log(window.document.childNodes[0]);
console.log(window.document.childNodes[1]);
```
+ 주요 API
    + 노드 생성 API
       + createElement()
       + createTextNode()
    + 문서 정보 API
       + title
       + URL
       + referrer
       + lastModified
 
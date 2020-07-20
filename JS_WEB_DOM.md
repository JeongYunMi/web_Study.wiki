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
<script>
    var li = document.getElementById('active');
    console.log(li.constructor.name); //document.getElementById : 리턴 데이터 타입은 HTMLLIELement
    var lis = document.getElementsByTagName('li');
    console.log(lis.constructor.name); //document.getElementsByTagName : 리턴 데이터 타입은 HTMLCollection
</script>
```
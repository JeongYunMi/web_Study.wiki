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
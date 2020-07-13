 목록
=========
1. [하이퍼 텍스트와 속성](#N1)
2. [태그의 중첩과 목록](#N2)
3. [문서의 구조](#N3)
4. [변천사와 통계](#N4)
5. [주요태그](#N5)
6. [정보로서의 HTML](#N6)
7. [의미론적인 태그](#N7)
8. [검색엔진 최적화](#N8)
9. [웹 개발자 도구](#N9)
10. [모바일 지원](#N10)
11. [HTML5](#N11)

   

하이퍼 텍스트와 속성 <a id="N1"></a>
-----------------
속성 : 태크명만으로는 정보가 불충분할 때 이를 채워주기 위해 고안됨
    + <a>태그만으로는 부족한 URL정보를 href로 표시

   
   
태그의 중첩과 목록 <a id="N2"></a>
-----------------
#### 목록 작성태그
+ `<li></li>`: 목록을 작성
+ `<ul></ul>`: `<li>`태그로 목록작성된 부분을 그룹핑, 순서O
+ `<ol></ol>`: `<li>`태그로 목록작성된 부분을 그룹핑, 순서X

   
   
문서의 구조 <a id="N3"></a>
-----------------
```html
<!DOCTYPE html><!--html5 표준을 따르겠다-->
  <head>
    <title></title>
    <meta charset="">
      <!--문서 자체를 꾸며주는 역할-->
  </head>
  <body>
      <!--웹브라우저의 본문에 해당-->
  </body>
</html>
```


변천사와 통계 <a id="N4"></a>
----------------------
+ [HTML 태그 연대기](http://www.martinrinehart.com/frontend-engineering/engineers/html/html-tag-history.html)
+ [HTML 통계](https://www.advancedwebranking.com/html/)


   
주요태그 <a id="N5"></a>
--------------------
+ `<p></p>`: 단락처리, css를 통해 디자인 변경 가능
+ `<br>`: 줄바꿈, 닫을 필요 없음 
+ `<img>`: 이미지 태그
    + src="이미지경로jpg"
    + height="" width="" 길이 지정
+ [`<table>`](https://github.com/JeongYunMi/web_Study/wiki/HTML_Table)
+ [`<form>`](https://github.com/JeongYunMi/web_Study/wiki/HTML_Form)


정보로서의 HTML <a id="N6"></a>
---------------------
+`<meta>`: 웹페이지의 내용은 아니지만, 웹페이지를 소개하는 내용을 담은 태그


의미론적인 태그 <a id="N7"></a>
-------------------
+ 아무런 기능이 없으나 의미론적인 역할을 하는 태그
+ [Semantic tag](https://opentutorials.org/course/2039/10954)
    + `<header></header>`: 화면의 상단(문서의 전체적인 정보 정의)
    + `<footer></footer>`: 화면의 하단(문서의 전체적인 정보 정의)
    + `<nav></nav>`: 문서를 탐색하는 네비게이션 항목 정의
    + `<article></article>`: 문서의 본문
    + `<section></section>`: 문서의 구획들을 정의


검색엔진 최적화 <a id="N8"></a>
------------------------
+ 검색엔진: 사용자가 검색한 것에 가장 적합한 컨텐츠를 제공하는 것
+ 검색엔진 최적화: 검색엔진이 해당 컨텐츠를 잘 해석할 수 있도록, 사용자들이 검색했을 때 상위에 노출될 수 있도록 하는 노력들
+ html을 의미론적으로 타당한 코드로 잘 설명해야함
+ [구글 검색엔진 최적화 기본 가이드](http://static.googleusercontent.com/media/www.google.com/ko//intl/ko/webmasters/docs/search-engine-optimization-starter-guide-ko.pdf)
+ [검색엔진 최적화](https://github.com/JeongYunMi/web_Study/wiki/HTML_SEO)


웹 개발자 도구 <a id="N9"></a>
------------------------
+ 웹 개발을 할 때 필요한 여러가지 분석작업과 실시간 수정, 테스팅 작업을 도와주는 도구들
+ 필요한 부분을 마우스 오른쪽 클릭하여 검사를 누르면 그 영역에 해당하는 html코드가 선택된다

 
모바일 지원 <a id="N10"></a>
------------------------
+ `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
+ width=device-width = 화면의 폭을 디바이스의 폭만큼 지정해라
+ initial-scale=1.0 = 화면을 확대하지도 않고 축소하지도 않은 상태로 보겠다


HTML5 <a id="N11"></a>
------------------------
+ 새로운 제출 양식
    + [input types](https://opentutorials.org/course/2039/11038)
    + type에 따라 추가 속성을 정의할 수 있다(number - min, max)
+ 새로운 속성들
    + `<form action="URL" autocomplete="on">`: 자동완성 기능을 키겠다
        +input 태그 안에서 작성하면 해당부분만 키고 끌 수 있음
    + placeholder="id를 입력해주세요.": 안에 뜨는 문구
    + autofocus: 페이지에 접근 시 기본적으로 마우스 포인터가 가 있다
+ 입력 값 체크(유효성 검사)
    + required: 꼭 입력해주어야 하는 데이터 
    + pattern="정규표현식(ex>[a-zA-Z].+[0-9])": 패턴 안에는 정규표현식이 들어간다.
        + 정규 표현식: 어떠한 문자에서 어떠한 패턴을 찾아내서 그 문자가 있는지 없는지 확인
        + [a-zA-Z]: 대소문자 관계없이 a부터 z까지 한글자
        + .: 어떤 문자든 상관없이 딱 하나
        + .+: 어떤 문자든 하나 이상
        + [0-9]: 끝 한 글자는 숫자여야 한다.
        + [정규표현식](https://opentutorials.org/course/909/5142)
    + 유효성 검사를 하더라도 데이터가 넘어가게 할 수는 있다 너무 신뢰X
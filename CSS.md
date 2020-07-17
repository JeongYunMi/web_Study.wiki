목록
=====================
1. [CSS 소개](#N1)
2. [HTML과 CSS 결합](#N2)
3. [선택자](#N3)
    + [선택자와 선언](#N3_1)
    + [ID 선택자](#N3_2)
    + [클래스 선택자](#N3_3)
    + [부모 자식 선택자](#N3_4)
    + [가상 클래스 선택자](#N3_5)
4. [속성](#N4)
5. [타이포그래피](#N5)
6. [상속](#N6)
7. [캐스케이딩](#N7)
8. [레이아웃](#N8)


CSS 소개 <a id="N1"></a>
-----------
+ html이 정보를 나타낸다면 css는 디자인적인 부분을 담당
    + html이 정보에만 전념할 수 있도록 함
    + css가 디자인에 훨씬 효율적인 체계를 가지고 있음
+ `<style></style>` 태그 안의 코드는 css문법으로 해석


HTML과 CSS 결합 <a id="N2"></a>
-----------------
+ `<style> h2{color:blue} </style>`: h2{color:blue}만을 css문법으로 해석
+ `<h1 style="color:red">hello world</h1>`: color:red만을 css문법으로 해석


선택자 <a id="N3"></a>
----------------
+ [선택자 연습](http://flukeout.github.io/)
+ [CSS Cheat Sheet](https://creativenauts.files.wordpress.com/2014/02/css-cheatsheet-portrait1.png)


1. 선택자와 선언 <a id="N3_1"></a>
> + h1{ color: red; font-size:12px; }
> + Selector(선택자): h1(태그 선택자)
> + Declaration(선언): color:red; / font-size: 12px
> + property(속성): color / font-size
> + value(속성값): red / 12px
> + 속성과 속성값 사이의 구분자 :
> + 선언과 선언과의 구분자 ;
> + 태그를 선택자로 사용할 시 ,로 구분하여 여러개의 태그에 같은 스타일 가능
> + *은 모든 태그를 의미


2. ID 선택자 <a id="N3_2"></a>
> + 딱 첫 번째로 등장하는 하나만을 선택하기로 약속
> + style태그 안에 #id{ 속성: 속성값; }의 형식으로 사용
> + `<li id="select">css</li>`: id값 부여


3. 클래스 선택자<a id="N3_3"></a>
> + 같은 클래스에 속해있는 모든 것들
> + style태그 안에 .id{ 속성: 속성값; }의 형식으로 사용
> + `<li class="deactive">html</li>`: class값 부여


4. 부모 자식 선택자<a id="N3_4"></a>
> + 같은 목록이라도 `<ul>`태그 안에 있는 `<li>`태그만 선택하고 싶을 때 사용
> + style태그 안에 부모태그 자식태그{ 속성: 속성값; }의 형식으로 사용
> + 같은 부모자식 태그가 반복되는데 첫 부모자식 태그에게만 효과를 주고싶은 경우
>    + 원하는 부모태그에 id를 줌
>    + #부모태그의 ID>자식태그{ 속성: 속성값; } //>는 직계자손을 선택
>    + 이 경우 상속이 되는 태그를 주의


5. 가상클래스 선택자<a id="N3_5"></a>
> + 태그:active{} 선택 되었을 때 적용
> + 태그:hover{} 마우스를 올렸을 때 적용
> + 태그:visited{} 방문된 링크에 적용
> + 태그:link{} 링크일 때 적용
> + 태그:focus{} 선택되었을 때 적용//가장 뒤에 넣어야 함
> + 겹쳤을 때에는 좀 더 뒤 쪽에 있는 선언을 사용


속성<a id="N4"></a>
-------------------------
+ [중요 속성](https://developer.microsoft.com/en-us/microsoft-edge/platform/usage/)
+ 타이포그래피, 박스모델, 컬러 순으로 사용 빈도가 높다


타이포그래피<a id="N5"></a>
---------------------------
1. font-size
> + 단위: px, em, rem
> + px는 고정된 단위 em, rem은 사용자에 의해 변할 수 있는 단위
> + rem을 가장 많이 씀

2. color
> + 이름지정 방식 3가지
> + color name(red), hex(#FF0000), rgb(rgb(255,0.0))

3. text-align
> + 텍스트의 위치 설정
> + left center right justify(텍스트 양옆 비율 맞춤)

4. font
> + font-family: arial, verdana; 글꼴설정 없으면 넘어감
> + font-weight: bold
> + line-height: 2 // 상대적인 수치의 사용
> + 이에 대한 축약형
>    + font: font-style font-variant font-weight font-size/line-height font-family|caption|icon|menu|message-box|small-caption|status-bar|initial|inherit; 
>    + size와 family는 필수 지정
> + `font:bold 5rem/2 arial, verdana, "Helvetica Neue", serif;`




상속<a id="N6"></a>
-------------------------------
style태그 안의 html{ color:red; } 코드를 주면 자식코드들이 css를 물려받는다. 이때 따로 다른 효과를 주고싶은 태그만 따로 처리하면 된다. 그런데 border는 상속되지 않는다. 이는 따로 확인해야함. 
+ [상속을 하는 속성과 하지 않는 속성](https://www.w3.org/TR/CSS21/propidx.html)


캐스케이딩<a id="N7"></a>
-----------------------
+ 웹브라우저와 사용자, 컨텐츠를 생산하는 저자 모두가 자신이 원하는 디자인의 반영을 요구한다면 우선순위가 필요해짐
+ 웹브라우저 < 사용자 < 저자
+ 하나의 태그에 여러 css가 중첩됐을 때의 규칙
    + `<li id="idsel" class="classsel" style="color:red">css</li>`
    + 스타일 속성 > id 선택자 > class 선택자 > 태그 선택자 순으로 먹힌다
    + 포괄적인 규칙일수록 우선순위가 밀림
    + `li{color:red; !important}` 명령어를 주면 우선순위가 제일 위로 올라감
 

레이아웃<a id="N8"></a>
---------------------
[레이아웃](https://github.com/JeongYunMi/web_Study/wiki/CSS_Layout)

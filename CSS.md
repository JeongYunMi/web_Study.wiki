목록
=====================
1. [CSS 소개](#N1)
2. [HTML과 CSS 결합](#N2)
3. [선택자](#N3)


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
+ [선택자 연습](http://flukeout.github.io/)
+ [CSS Cheat Sheet](https://s18955.pcdn.co/wp-content/uploads/2020/02/Screen-Shot-2020-02-06-at-8.01.00-PM-min.jpg)


---------------
1. 선택자와 선언 
> + h1{ color: red; font-size:12px; }
> + Selector(선택자): h1(태그 선택자)
> + Declaration(선언): color:red; / font-size: 12px
> + property(속성): color / font-size
> + value(속성값): red / 12px
> + 속성과 속성값 사이의 구분자 :
> + 선언과 선언과의 구분자 ;
> + 태그를 선택자로 사용할 시 ,로 구분하여 여러개의 태그에 같은 스타일 가능
> + *은 모든 태그를 의미


2. ID 선택자
> + 딱 첫 번째로 등장하는 하나만을 선택하기로 약속
> + style태그 안에 #id{ 속성: 속성값; }의 형식으로 사용
> + `<li id="select">css</li>`: id값 부여


3. 클래스 선택자
> + 같은 클래스에 속해있는 모든 것들
> + style태그 안에 .id{ 속성: 속성값; }의 형식으로 사용
> + `<li class="deactive">html</li>`: class값 부여


4. 부모 자식 선택자
> + 같은 목록이라도 `<ul>`태그 안에 있는 `<li>`태그만 선택하고 싶을 때 사용
> + style태그 안에 부모태그 자식태그{ 속성: 속성값; }의 형식으로 사용
> + 같은 부모자식 태그가 반복되는데 첫 부모자식 태그에게만 효과를 주고싶은 경우
>    + 원하는 부모태그에 id를 줌
>    + #부모태그의 ID>자식태그{ 속성: 속성값; } 
>    + 이 경우 상속이 되는 태그를 주의


5.











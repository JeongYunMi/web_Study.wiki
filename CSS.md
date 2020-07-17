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
---------------
1. 선택자와 선언 
> + h1{ color: red; font-size:12px; }
> + Selector(선택자): h1(태그 선택자)
> + Declaration(선언): color:red; / font-size: 12px
> + property(속성): color / font-size
> + value(속성값): red / 12px
> + 속성과 속성값 사이의 구분자 :
> + 선언과 선언과의 구분자 ;


2. ID 선택자
> + 딱 첫 번째로 등장하는 하나만을 선택하기로 약속
> + style태그 안에 #id{ 속성: 속성값; }의 형식으로 사용
> + `<li id="select">css</li>`: id값 부여


3. 클래스 선택자
> + 같은 클래스에 속해있는 모든 것들
> + style태그 안에 .id{ 속성: 속성값; }의 형식으로 사용
> + `<li class="deactive">html</li>`: class값 부여


4. 부모 자식 선택자
> 같은 
>
>











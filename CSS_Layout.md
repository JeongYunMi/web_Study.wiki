목록
==============
1. [inline VS block level](#N1)
2. [Box_model](#N2)
3. [Box-sizing](#N3)
4. [마진겹침](#N4)
5. [포지션](#N5)
6. [flex](#N6)


inline VS block level <a id="N1"></a>
--------------------------
+ 인라인 엘리먼트는 자신의 크기만큼의 자리를 차지
+ 블록 아린 엘리먼트는 화면 전체를 사용
+ 이 둘은 바꿀 수 있음
    + `h1{display: inline;}`


Box_model<a id="N2"></a>
-----------------------------------
+ 태그가 웹페이지에 표시될 때 부피감을 결정함
+ 여백, 위치, 크기등
1. border=테두리
    + ```html
<style>
    p{
        border-width:10px;     <!-- 테두리 두께-->
        border-style:solid;    <!-- 선의 스타일-->
        border-color:red;      <!-- 테두리 색상-->
        border:10px solid red; <!-- 줄여서 표현-->
    }
</style>
```

2. padding = 태그와 내부 컨텐츠 사이의 여백
3. margin = 태그와 태그 사이의 여백
4. width, height 지정 가능
5. box-model과 inline level element
+ 인라인 방식에서는 width, height가 무시됨


Box-sizing<a id="N3"></a>
-----------------------------------
+ 태그의 width값은 패딩이 빠지고 보더도 빠져있는 내부 컨텐트 영역으로 지정되어 있기 때문에 크기를 예측하기 어려워졌고, box-sizing을 사용하게 됨
+ 기본 값 = box-sizing: content-box;
+ border-box로 보더의 경계 크기를 맞춰줄 수 있음


마진겹침<a id="N4"></a>
------------------------------
+ 붙어있는 태그간에 margin-bottom과 margin-top이 겹쳐서 표시됨
    + 둘 중에 더 큰 쪽으로 선택된다
+ 부모 엘리먼트 아래에 자식 엘리먼트가 있고 양 쪽 다 margin이 있을 때
    + 부모 태그에 시각적으로 효과가 있는 상태면 문제 없음
    + 부모 태그에 시각적인 효과가 아무것도 없는 투명한 상태가 되면 margin이 겹쳐짐
    + 둘 중에 더 큰 쪽으로 선택된다
+ 붙어있는 두 태그 중 하나가 시각적인 요소가 없다면 해당 태그는 위아래 margin값중에 더 큰 값을 가진다



포지션<a id="N5"></a>
--------------------
+ relative VS static
```html
<style>
     html{border:1px solid gray;}
     div{
        border:5px solid tomato;
        margin:10px;
     }
     #me{
        position: relative; <!--자신이 있어야 되는 곳(부모의 위치)을 기준으로 움직임 가능-->
        left:100px;         <!--기본은 스태틱 이 경우 left등은 무시됨-->
        top:100px;
     }
</style>
```
+ absolute(절대 포지션)
    + 자신의 위치가 기준이되는게 아니라 절대적인 위치를 기준으로 함
    + 부모자식 연결이 끊김
    + 부모가 static이 아니면 부모를 기준으로 offset 값을 지정

+ fixed
    +스크롤과는 무관하게 화면상의 자신의 위치 고정


flex <a id="N6"></a>
--------------
+ 레이아웃을 잡기 위힘
```
<container> //컨테이너의 역할을 하는 태그와
   <item></item> //그 자식 역할을 하는 태그가 있음
   <item></item>
</container>
```
+ container(바깥쪽 태그) 속성 : display, flex-direction, flex-wrap, flex-flow, justify-content, align-items, align-content
+ item(정렬의 대상이 되는 아이템)속성 : order, flex-grow, flex-shrink, flex-basis, flex, align-self 

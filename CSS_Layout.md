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
```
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
    + 스크롤과는 무관하게 화면상의 자신의 위치 고정


flex <a id="N6"></a>
--------------
+ 레이아웃을 잡기 위함
```
<container> //컨테이너의 역할을 하는 태그와
   <item></item> //그 자식 역할을 하는 태그가 있음
   <item></item> //결국 자식태그와 부모 태그가 있기만 하면 됨
</container>
```
+ container(바깥쪽 태그) 속성 : display, flex-direction, flex-wrap, flex-flow, justify-content, align-items, align-content
+ item(정렬의 대상이 되는 아이템)속성 : order, flex-grow, flex-shrink, flex-basis, flex, align-self 

### 1. basic
```html
<!doctype>
<html>
<head>
    <style>
        .container{
            background-color: powderblue;
            height:200px;
            display:flex;      <!--자식 태그들 각각의 정렬방법 row가 기본-->
            flex-direction:row; <!-- row(가로로 길게)가 기본, 블록레벨 태그도 인라인 처리되어 표시 -->
        }
        .item{
            background-color: tomato;
            color:white;
            border:1px solid white;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="item">1</div> <!--<div>는 block level 태그지만 부모태그가-->
        <div class="item">2</div> <!--display:flex 속성을 갖게되어 flex기본 -->
        <div class="item">3</div>
        <div class="item">4</div>
        <div class="item">5</div>
    </div>
</body>
</html>
```
+ flex-direction:column = 세로로 길게 따로 부모에 height값을 설정하지 않으면 기존 div와 같게 나타남
+ flex-direction:정렬-revers= 정렬 순서가 바뀜

### 2. 아이템 중요속성 3가지(basis, grow, shrink)
+ flex-basis:200px; flex의 방향에 해당하는 엘리먼트의 크기 지정
+ flex-grow: 1; 파우더블루 색상에 해당하는 부모 태그의 영역을 1/N 함
    + 아이템 태그 중 하나에 더 큰 값을 주면 비율에 맞게 나눔
+ flex-shrink: 값; flex-grow의 반대개념 
    + flex-shrink: 0; 원래 컨테이너의 크기보다 작아졌을 때의 고통분담 하지 않음, 1로 주면 한다. 
    + 둘 다 숫자가 있을 경우 숫자만큼의 고통 분담


### 3. holy grail layout


![holy grail layout](https://img1.daumcdn.net/thumb/R800x0/?scode=mtistory2&fname=https%3A%2F%2Ft1.daumcdn.net%2Fcfile%2Ftistory%2F996B7D395AC9675936)


```html
<!doctype>
<html>
<head>
    <meta charset="utf-8">
    <style>
        .container{
            display: flex;
            flex-direction: column; <!-- 전체 세로 정렬 header-(nav, main, AD)-Footer -->
        }
        header{
            border-bottom:1px solid gray;
            padding-left:20px;
        }
        footer{
            border-top:1px solid gray;
            padding:20px;
            text-align: center;
        }
        .content{
            display:flex; <!-- nav, main, AD를 가로정렬 -->
        }
        .content nav{
            border-right:1px solid gray;
        }
        .content aside{
            border-left:1px solid gray;    
        }
        nav, aside{
            flex-basis: 150px;
            flex-shrink: 0; <!-- 성배 레이아웃은 전체 크기가 작아졌을 때 고통을 분담하지 않음-->
        }
        main{
            padding:10px;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>생활코딩</h1>
        </header>
        <section class="content">
            <nav>
                <ul>
                    <li>html</li>
                    <li>css</li>
                    <li>javascript</li>
                </ul>
            </nav>
            <main>
                Lorem ipsum dolor sit amet, consectetur adipisicing elit. Reiciendis veniam totam labore ipsum, nesciunt temporibus repudiandae facilis earum, sunt autem illum quam dolore, quae optio nemo vero quidem animi tempore aliquam voluptas assumenda ipsa voluptates. Illum facere dolor eos, corporis nobis, accusamus velit, similique cum iste unde vero harum voluptatem molestias excepturi. Laborum beatae, aliquid aliquam excepturi pariatur soluta asperiores laudantium iste, architecto ducimus fugiat sed, saepe quaerat recusandae exercitationem sapiente, impedit nostrum error. Doloremque impedit, eos in quos assumenda illo eum dicta. Voluptatum quaerat excepturi consectetur, doloremque esse deleniti commodi natus, maxime sit? Officia rerum quibusdam porro dolorum numquam harum soluta ex quo! Vero, nam? Necessitatibus rem hic perferendis maiores obcaecati voluptate sunt autem id doloribus, similique repudiandae nesciunt vel facere ex accusantium ipsum provident iste itaque? Perferendis culpa nostrum repellendus dolores repudiandae assumenda, tempora laudantium in quibusdam placeat facilis ex voluptatem provident velit iusto fuga eum nobis deserunt enim minus. Explicabo vel labore, eum doloremque, impedit recusandae aut illum corporis quis atque sit vero quasi tempore placeat ipsam similique quo delectus provident animi distinctio debitis eligendi voluptatum! Dolorem perspiciatis similique non fugit eaque? Commodi suscipit earum aliquam rem, neque ad. Obcaecati nisi beatae officia inventore laborum nostrum natus perspiciatis iste, aperiam vero quisquam saepe labore facilis veritatis illo excepturi vitae autem quis! Voluptatibus atque doloribus perferendis, eligendi ex aliquid debitis laudantium omnis accusamus similique cum mollitia quos adipisci reprehenderit assumenda sequi, dolore tenetur ipsam, odio, vero reiciendis iure. Dolore itaque nesciunt ipsam, id maxime saepe officiis dolorum molestias earum temporibus? Possimus ipsum accusamus quasi minima, quod magnam iusto non cupiditate facilis pariatur aliquam omnis, blanditiis assumenda magni ad voluptas dicta est optio reprehenderit rem ratione earum ipsa, dolor vero! Totam, adipisci eos nihil repellendus. Maiores, blanditiis. Officiis aspernatur iure culpa illo sint ex id perferendis, explicabo architecto ipsa voluptatibus nesciunt pariatur commodi cum quam. Obcaecati ut quidem quam error nemo. Pariatur aliquid autem inventore laboriosam, velit totam, temporibus ad magnam minus, quis nesciunt aperiam veritatis. Vitae porro provident magni eos sit sed dignissimos iure natus odio nostrum molestiae atque mollitia saepe adipisci ut velit quo hic fuga ex, voluptates vel eum ipsum amet, sunt corporis. Maxime odit alias, ratione tenetur, asperiores consequuntur deserunt modi velit ab maiores pariatur voluptates beatae aut nesciunt perspiciatis sed veritatis doloremque quibusdam amet vero. Qui, labore. Atque ratione quae ducimus reprehenderit perferendis nisi earum, debitis commodi maxime sequi facere optio doloribus, repudiandae ex quidem amet iusto inventore quaerat at praesentium sint. Omnis mollitia esse illum suscipit, quis dolorem maxime sunt eaque, autem nisi corrupti perferendis provident tempore quas, unde! Doloribus, at, accusamus, maiores enim amet quod provident temporibus atque, ipsam fugiat incidunt. Quasi iusto ea quibusdam eveniet porro officiis dicta fugiat fugit laudantium ipsum esse quisquam quo laboriosam odit voluptates alias veritatis expedita quidem consectetur eos, impedit, incidunt dolorum? Laborum, facere nulla ullam, aliquid rerum nihil non adipisci, architecto obcaecati iure quam, fuga minus alias eligendi provident ex odio sit. Ducimus, facilis veritatis numquam, maxime quos natus animi, a magnam itaque veniam pariatur sed alias eos quas? Voluptatum fugit doloribus fugiat iste adipisci quidem odit consectetur, sapiente culpa magnam laborum, laboriosam exercitationem cupiditate dignissimos, nisi doloremque hic itaque aspernatur. Ab labore dolorum cumque rem vitae repellat quo quae porro cupiditate minus. Perspiciatis cumque sequi provident fugit. Nulla reiciendis voluptates molestiae corporis voluptate, quidem consequuntur, dolor vero necessitatibus deleniti tempora ab facilis similique, ea error deserunt fuga quia atque omnis nam earum non, illo. Minima quos optio nostrum eos aperiam? Quam, obcaecati velit deserunt tempore, iure vitae repudiandae quos illum quasi esse quas quaerat at consectetur necessitatibus. Cum, quod, dolore voluptatibus quibusdam accusamus aliquam consequatur dolorum illo! Sequi commodi adipisci explicabo soluta necessitatibus magni expedita cumque, officiis voluptas, vel amet recusandae sunt, quidem eum aliquid deleniti unde, impedit non magnam consectetur est minima facere architecto. Molestias cum vero nostrum saepe, dignissimos eius beatae natus fugiat deserunt esse, nesciunt eos ducimus id amet magnam possimus? Optio adipisci quisquam earum totam nemo sunt provident iure ab consectetur et deleniti molestiae blanditiis laudantium, autem consequatur rerum labore ipsa ipsam deserunt nisi, expedita doloremque quibusdam! Illo nemo laborum a sequi in, ad ipsum blanditiis alias! Eaque eos eligendi hic dolorum sint, tempore voluptatum ut numquam. Corporis similique itaque accusantium, esse porro ea dolor, quae consequuntur ullam necessitatibus magni rem optio officiis totam in dicta quas, odio quam blanditiis dolores pariatur? Dolorem, fuga? Harum ratione nemo perspiciatis culpa eum repudiandae esse, atque impedit nihil debitis, assumenda est. Sapiente rerum alias ipsa tempore obcaecati deserunt maiores distinctio officiis itaque fugit optio, eveniet facere amet ipsum, harum laboriosam eius, enim magni blanditiis temporibus nobis consequuntur ut. Quia magnam vero atque modi aspernatur in perferendis voluptas reprehenderit, rerum dolore unde iusto ab non eius molestiae quasi tenetur beatae ipsam quidem, quos at architecto voluptate alias eos. Deserunt velit beatae, ullam, accusantium sit asperiores! A vero perferendis, harum praesentium dolorem deserunt. Numquam voluptas necessitatibus, aliquam ullam saepe harum amet consequatur minima neque officia maxime quo beatae ab aliquid ex placeat rerum unde, reiciendis aspernatur similique, doloremque ad laboriosam modi. Minus quam aperiam, sed aliquid. Fugiat amet harum consequuntur reprehenderit id eum ratione quos temporibus, quae. Ab ut omnis tempora voluptates, sed ea animi voluptatem pariatur quod mollitia corrupti voluptas repellendus consequatur quae adipisci, enim vitae harum nulla natus iusto hic totam officia architecto quam. Debitis dignissimos praesentium, hic. Ad assumenda, aliquid consequuntur dolore eum repudiandae ab explicabo ipsa sed blanditiis. Quidem unde necessitatibus facilis, quis commodi. Dignissimos perferendis, nihil labore corrupti autem cumque ipsum vel voluptatum? Nostrum labore, omnis provident ullam repellendus culpa amet rem consequatur animi, necessitatibus porro. In consequatur optio recusandae, quisquam accusantium at deserunt voluptatem fugit quibusdam neque libero assumenda consectetur numquam ratione quaerat. Quos omnis neque atque, id perferendis possimus, alias, dignissimos doloribus ducimus similique ratione vitae eos laudantium, tempore cupiditate quod consectetur! Voluptas enim laboriosam nesciunt rem. Recusandae beatae numquam asperiores adipisci neque, vel pariatur suscipit provident, a est magni. Laborum dolore incidunt saepe ipsam? Eveniet doloremque animi maxime aliquid rem fugit dolor dignissimos! Quo, ut quod ab.
            </main>
            <aside>
                AD
            </aside>
        </section>
        <footer>
            <a href="https://opentutorials.org/course/1">홈페이지</a>
        </footer>
    </div>
</body>
</html>
```
![예시자료](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile24.uf.tistory.com%2Fimage%2F99AEC33B5AC4C4A508EA13)
예시자료 :https://victorydntmd.tistory.com/187

### 4. 기타 속성들
[기타 속성 확인 ](https://opentutorials.org/course/2418/13526)
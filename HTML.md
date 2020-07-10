> 하이퍼 텍스트와 속성
-----------------
속성 : 태크명만으로는 정보가 불충분할 때 이를 채워주기 위해 고안됨
    + <a>태그만으로는 부족한 URL정보를 href로 표시

   
   
> 태그의 중첩과 목록
-----------------
### 목록 작성태그
+ `<li></li>`: 목록을 작성
+ `<ul></ul>`: `<li>`태그로 목록작성된 부분을 그룹핑, 순서O
+ `<ol></ol>`: `<li>`태그로 목록작성된 부분을 그룹핑, 순서X

   
   
> 문서의 구조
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


> 변천사와 통계
----------------------
+ [HTML 태그 연대기](http://www.martinrinehart.com/frontend-engineering/engineers/html/html-tag-history.html)
+ [HTML 통계](https://www.advancedwebranking.com/html/)


   
> 주요태그
--------------------
+ `<p></p>`: 단락처리, css를 통해 디자인 변경 가능
+ `<br>`: 줄바꿈, 닫을 필요 없음 
+ `<img>`: 이미지 태그
    + src="이미지경로jpg"
    + height="" width="" 길이 지정
### table
+ `<table>` : 표를 만드는 태그
```html

<html>
<head><meta charset="utf-8"></head>
<body>
<table border="2"><!-- 속성 값 -->
    <thead> <!--표 머리-->
        <tr> <!--줄-->
            <th>이름</th>     <th>학년</th>   <th>과</th> <th>지각비</th> <!-- 칸-->
        </tr>
    </thead>
    <tbody> <!--표 몸체-->
        <tr>
            <td>정윤미</td>  <td rowspan="2">1학년</td>    <td>전소</td> <td>5000</td>
        </tr>
        <tr>
            <td>홍길동</td>  <!--위의 셀에서 rowspan된 칸--> <td>ICT</td> <td>1500</td>
        </tr>
    </tbody>
    <tfoot><!--표 끝-->
        <tr>
            <td colspan="3">합계</td>   <!-- 옆의 셀에서 colspan된 칸-->  <td>1500</td>
        </tr>
    </tfoot>

</table>
</body>
</html>
```

### form
+ `<form>`: 서버로 정보를 전송할 때 사용함
    + `<input type="text">`: 사용자로부터 텍스트 정보를 입력받겠다. 
        + type에는 password, submit 등이 있음
    + name으로 각각의 컨트롤에 이름을 붙여줄 수 있음(서버로 넘어갈 때 이름이 붙어서 넘어감)
    + `<form action="URL">`: submit을 눌렀을 때 전송된 정보가 도착할 서버  지정

```html
<form action="http://localhost/login.php">
    <p>아이디 : <input type="text" name="id"></p>
    <p>비밀번호 : <input type="password" name="pwd"></p>
    <p>주소 : <input type="text" name="address"></p>
    <input type="submit">
</form>
```
######
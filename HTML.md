 하이퍼 텍스트와 속성
-----------------
속성 : 태크명만으로는 정보가 불충분할 때 이를 채워주기 위해 고안됨
    + <a>태그만으로는 부족한 URL정보를 href로 표시

   
   
 태그의 중첩과 목록
-----------------
### 목록 작성태그
+ `<li></li>`: 목록을 작성
+ `<ul></ul>`: `<li>`태그로 목록작성된 부분을 그룹핑, 순서O
+ `<ol></ol>`: `<li>`태그로 목록작성된 부분을 그룹핑, 순서X

   
   
 문서의 구조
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


 변천사와 통계
----------------------
+ [HTML 태그 연대기](http://www.martinrinehart.com/frontend-engineering/engineers/html/html-tag-history.html)
+ [HTML 통계](https://www.advancedwebranking.com/html/)


   
 주요태그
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
    + `<input type="text" name="id" value="default">`
        + text: text 데이터를 입력 받겠다. type에는 password, submit 등이 있음
        + name: 각각의 컨트롤에 이름을 붙여줄 수 있음(서버로 넘어갈 때 이름이 붙어서 넘어감)
        + value로 default값 지정 가능
    + `<form action="URL">`: submit을 눌렀을 때 전송된 정보가 도착할 서버  지정

```html
<form action="http://localhost/login.php">
    <p>아이디 : <input type="text" name="id"></p>
    <p>비밀번호 : <input type="password" name="pwd"></p>
    <p>주소 : <input type="text" name="address"></p>
    <input type="submit">
</form>
```
+ #### 선택- dropdown list
```html
<form action="URL">
            <h1>색상2 (다중선택)</h1>
    <select name="color2" multiple> <!--name: 선택지의 이름 / multiple : 다중선택 유무 -->
        <option value="red">붉은색</option> <!-- value: 각 선택지의 이름 -->
        <option value="black">검은색</option>
        <option value="blue">파란색</option>
    </select>
    <input type="submit">
</form>
```

+ #### 선택- radio(단일)
```html
<form action="server URL">
    <p> <!-- name: 같은 이름의 항목끼리 중복 선택 불가 -->
        <h1>색상(단일선택)</h1>
        붉은색 : <input type="radio" name="color" value="red">
        검은색 : <input type="radio" name="color" value="black" checked>
        파란색 : <input type="radio" name="color" value="blue">
    </p>
    <input type="submit">
</form>
```

+ #### 선택- checkbox
```html
<p> <!-- checked: 페이지가 열렸을 때 기본적으로 선택되어있을 항목 -->
    <h1>사이즈(다중선택)</h1>
    95 : <input type="checkbox" name="size" value="95">
    100 : <input type="checkbox" name="size" value="100" checked>
    105 : <input type="checkbox" name="size" value="105" checked>
</p>
```

+ #### 버튼
    + submit: 서버로의 제출
    + reset: 입력된 값의 초기화
    + button: 그냥 버튼

+ #### hidden field: 눈에 보이지 않지만 서버쪽으로 어떤 데이터를 전송할 때 사용


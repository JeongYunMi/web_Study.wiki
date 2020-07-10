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
    + `<input type="hidden" name="hide" value="egoing">'
    + UI가 없지만 서버로 어떤 값을 전송하고 싶을 때 input의 type을 hidden으로 설정

   

+ #### label
    +form태그의 이름 지정
```html
<p>
    <label for="id_txt">text :</label>  <!-- ID 지정 하는 법 -->
    <input id="id_txt" type="text" name="id" value="default value">
</p>
<p>
    <label> <!-- <label 태그로 감싸는 법> -->
    <input type="checkbox" name="color" value="red">붉은색
    </label>
    
    <label for="color_blue"> 
    <input id="color_blue" type="checkbox" name="color" value="blue">파란색
    </label>
</p>
```
   
+ #### 메소드: 데이터를 서버로 보내는 방식의 유형
    + 속성에 method 지정
    + get(기본): URL에 전달하는 정보가 드러남
    + post: URL이 아닌 정보를 숨겨서 전송 

   
+ #### UPLOAD
    +`<input type="file" name="file">`로 사용
    + method 속성을 post로 지정
    + enctype="multipart/form-data"로 사용
    + 서브밋등의 제출 버튼을 이용하여 form의 actuion속성에 정의해둔 서버로 전송

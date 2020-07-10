+ `<table>` : 표를 만드는 태그
    + `<tr></tr>`: 줄 
    + `<td></td>`: 칸, th는 첫 줄의 칸을 의미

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

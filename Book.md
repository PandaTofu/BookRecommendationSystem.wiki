### 获取所有图书列表
* 请求地址: http://ip:port/book/list/
* 请求方法: GET
* 请求参数: 无
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>user_id</td>
    <td>是</td>
    <td>用户的ID</td>
  </tr>
</table>  
* 返回数据:
数据结构为列表，列表中的每一项为数据库中的图书对象

### 获取某本书的详细信息
* 请求地址: http://ip:port/book/detail/
* 请求方法: GET
* 请求参数: 
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>book_id</td>
    <td>是</td>
    <td>图书的ID</td>
  </tr>
</table>  
* 返回数据:
数据结构为字典，为图书对象的所有字段

### 搜索图书
* 请求地址: http://ip:port/book/search/
* 请求方法: GET
* 请求参数: 
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>name</td>
    <td>是</td>
    <td>图书的名字，或书名的关键字</td>
  </tr>
  <tr>
    <td>author</td>
    <td>否</td>
    <td>书的作者</td>
  </tr>
  <tr>
    <td>genre</td>
    <td>否</td>
    <td>书的类型</td>
  </tr>
</table>  
* 返回数据:
数据结构为列表，列表中为搜索到的所有符合条件的书本
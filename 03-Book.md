### 获取所有图书列表
* 请求地址: http://ip:port/book/list/
* 请求方法: GET
* 请求参数: 无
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
    <td>否</td>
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

【注】虽然三个参数均为可选参数，但使用时至少提供一个搜索参数

【注】该接口返回包含name的书本，不进行相似性判断

### 搜索相关图书
* 请求地址: http://ip:port/book/search_related_book/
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
    <td>图书的ID，搜索结果为与此书相关的书籍</td>
  </tr>
</table>  
* 返回数据:
数据结构为列表，列表中为搜索到的所有相关的书本
注明：该接口会搜索与请求的图书，书名相似、作者相同，类型相同的所有书籍

### 随机获取一本书的详情
* 请求地址: http://ip:port/book/random/
* 请求方法: GET
* 请求参数: 无
* 返回数据:
数据结构为字典，为图书对象的所有字段

### 给书本打分
* 请求地址: http://ip:port/book/mark/
* 请求方法: POST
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
  <tr>
    <td>mark</td>
    <td>是</td>
    <td>打分，为0-10之间，支持一位小数</td>
  </tr>
</table>  
* 返回数据:
数据结构为字典，为书本在数据库中的所有字段，其中mark为更新后的评分

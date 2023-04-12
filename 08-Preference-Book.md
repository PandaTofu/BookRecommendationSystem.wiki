### 添加书本到最爱列表中
* 请求地址: http://ip:port/preference_book/add/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>user</td>
    <td>是</td>
    <td>用户的ID</td>
  </tr>
  <tr>
    <td>book</td>
    <td>是</td>
    <td>书本的ID</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是书本与最爱列表（用户ID来标识）的关系对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 7,
        "user": 40,
        "book": 2
    }
}
```

### 从最爱列表中删除书本
* 请求地址: http://ip:port/preference_book/remove/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>user</td>
    <td>是</td>
    <td>用户的ID</td>
  </tr>
  <tr>
    <td>book</td>
    <td>是</td>
    <td>书本的ID</td>
  </tr>
</table> 

* 返回数据: 无
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {}
}
```

### 获取所有的最爱书籍
* 请求地址: http://ip:port/preference_book/list/
* 请求方法: GET
* 请求参数:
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

* 返回数据: 列表形式，列表中的每一项为书本的ID和书名
<table>
  <tr>
    <th>参数</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>book_id</td>
    <td>书本的ID</td>
  </tr>
<tr>
    <td>book_name</td>
    <td>书名</td>
  </tr>
</table> 
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": [
        {
            "book_id": 2,
            "book_name": "Python1"
        },
        {
            "book_id": 3,
            "book_name": "Python2"
        }
    ]
}
```
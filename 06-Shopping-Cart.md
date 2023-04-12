### 添加书本到购物车
* 请求地址: http://ip:port/shopping_cart/add_book/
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

* 返回数据: 字典格式，返回的是书本与购物车（用户ID来标识）的关系对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 6,
        "user": 40,
        "book": 3
    }
}
```

### 从购物车移除书本
* 请求地址: http://ip:port/shopping_cart/remove_book/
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

### 获取购物车中的所有书本
* 请求地址: http://ip:port/shopping_cart/get_books/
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
            "book_id": 1,
            "book_name": "Python"
        },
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
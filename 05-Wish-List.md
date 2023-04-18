### 创建愿望清单
* 请求地址: http://ip:port/wish_list/create/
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
    <td>title</td>
    <td>是</td>
    <td>清单的标题</td>
  </tr>
  <tr>
    <td>desc</td>
    <td>是</td>
    <td>对清单的描述</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是清单对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 4,
        "title": "test wish list",
        "desc": "This wish list is just for testing",
        "user": 40
    }
}
```

### 添加书本到愿望清单
* 请求地址: http://ip:port/wish_list/add_book/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>wish_list</td>
    <td>是</td>
    <td>愿望清单的ID</td>
  </tr>
  <tr>
    <td>book</td>
    <td>是</td>
    <td>待添加书本的ID</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是清单与书本的关系对象，此关系对象用以表示书本被添加到清单中
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 3,
        "wish_list": 4,
        "book": 2
    }
}
```

### 从愿望清单里删除某本书
* 请求地址: http://ip:port/wish_list/remove_book/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>wish_list</td>
    <td>是</td>
    <td>愿望清单的ID</td>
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

### 获取愿望清单的信息
* 请求地址: http://ip:port/wish_list/get_wishlist/
* 请求方法: GET
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>wish_list_id</td>
    <td>是</td>
    <td>愿望清单的ID</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是清单对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 4,
        "title": "test wish list",
        "desc": "This wish list is just for testing",
        "user": 40
    }
}
```

### 获取某用户的所有愿望清单
* 请求地址: http://ip:port/wish_list/get_all_wishlist/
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

* 返回数据: 列表格式，列表中的每一项为清单对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": [
        {
            "id": 1,
            "title": "test wish list",
            "desc": "This wish list is just for testing",
            "user_id": 40
        },
        {
            "id": 4,
            "title": "test wish list",
            "desc": "This wish list is just for testing",
            "user_id": 40
        },
        {
            "id": 5,
            "title": "wish-list-2",
            "desc": "whish list just for test",
            "user_id": 40
        }
    ]
}
```

### 获取清单中的所有书本
* 请求地址: http://ip:port/wish_list/get_books/
* 请求方法: GET
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>wish_list_id</td>
    <td>是</td>
    <td>清单的ID</td>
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

### 删除愿望清单
* 请求地址: http://ip:port/wish_list/delete/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>wish_list_id</td>
    <td>是</td>
    <td>愿望清单的ID</td>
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
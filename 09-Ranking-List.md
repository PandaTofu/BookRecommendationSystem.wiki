### 创建榜单
* 请求地址: http://ip:port/ranking_list/create/
* 请求方法: POST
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
    <td>榜单的名字</td>
  </tr>
  <tr>
    <td>desc</td>
    <td>是</td>
    <td>对清单的描述</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是榜单对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 3,
        "name": "Test ranking list2",
        "desc": "no description"
    }
}
```

### 添加书本到榜单上
* 请求地址: http://ip:port/ranking_list/add_book/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>ranking_list</td>
    <td>是</td>
    <td>榜单的ID</td>
  </tr>
  <tr>
    <td>book</td>
    <td>是</td>
    <td>待添加书本的ID</td>
  </tr>
  <tr>
    <td>heat</td>
    <td>是</td>
    <td>热度（值越高越靠前）</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是清单与榜单的关系对象，此关系对象用以表示书本被添加到榜单中
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 7,
        "book": 1,
        "ranking_list": 3,
        "heat": 10
    }
}
```

### 从榜单上删除某本书
* 请求地址: http://ip:port/ranking_list/remove_book/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>ranking_list</td>
    <td>是</td>
    <td>榜单的ID</td>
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

### 获取所有榜单
* 请求地址: http://ip:port/ranking_list/get_all/
* 请求方法: GET
* 请求参数: 无
* 返回数据: 列表格式，列表中的每一项为榜单对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": [
        {
            "id": 1,
            "name": "Test ranking list",
            "desc": "no description"
        },
        {
            "id": 3,
            "name": "Test ranking list2",
            "desc": "no description"
        }
    ]
}
```

### 获取榜单中的所有书本
* 请求地址: http://ip:port/ranking_list/get_books/
* 请求方法: GET
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>ranking_list_id</td>
    <td>是</td>
    <td>榜单的ID</td>
  </tr>
</table> 

* 返回数据: 列表形式，列表中的每一项为书本的ID、书名和热度（结果按热度排序）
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
  <tr>
    <td>heat</td>
    <td>热度</td>
  </tr>
</table> 
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": [
        {
            "book_id": 3,
            "book_name": "Python2",
            "heat": 20
        },
        {
            "book_id": 2,
            "book_name": "Python1",
            "heat": 20
        },
        {
            "book_id": 1,
            "book_name": "Python",
            "heat": 10
        }
    ]
}
```

### 删除榜单
* 请求地址: http://ip:port/ranking_list/delete/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>ranking_list_id</td>
    <td>是</td>
    <td>榜单的ID</td>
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
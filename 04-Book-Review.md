### 添加评论
* 请求地址: http://ip:port/book_review/create/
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
    <td>待评论书籍的ID</td>
  </tr>
  <tr>
    <td>text</td>
    <td>是</td>
    <td>评论的内容</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是创建的评论对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 4,
        "text": "updated comments",
        "user": 40,
        "book": 2,
        "N_useful": 0,
        "N_not_useful": 0
    }
}
```

### 更新评论
* 请求地址: http://ip:port/book_review/update/
* 请求方法: POST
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
  <tr>
    <td>review_id</td>
    <td>是</td>
    <td>待更新的评论的ID</td>
  </tr>
  <tr>
    <td>text</td>
    <td>是</td>
    <td>更新的评论内容</td>
  </tr>
</table>  

* 返回数据: 字典格式，返回的是更新后的评论对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 4,
        "text": "updated comments",
        "user": 40,
        "book": 2,
        "N_useful": 0,
        "N_not_useful": 0
    }
}
```

* 注明: 用户只能修改自己的评论

### 删除评论
* 请求地址: http://ip:port/book_review/delete/
* 请求方法: POST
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
  <tr>
    <td>review_id</td>
    <td>是</td>
    <td>待删除的评论的ID</td>
  </tr>
  <tr>
    <td>text</td>
    <td>是</td>
    <td>更新的评论内容</td>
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

* 注明: 用户只能删除自己的评论，管理员可以删除任意评论

### 标记评论有用与否
* 请求地址: http://ip:port/book_review/mark/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>review_id</td>
    <td>是</td>
    <td>待删除的评论的ID</td>
  </tr>
  <tr>
    <td>useful</td>
    <td>是</td>
    <td>标明有用与否:useful(1), not-useful(0)</td>
  </tr>
</table>  

* 返回数据: 字典格式，返回更新的评论对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 3,
        "text": "test comments (updated2)",
        "user": 40,
        "book": 2,
        "N_useful": 5,
        "N_not_useful": 3
    }
}
```

### 获取一本书的所有评论
* 请求地址: http://ip:port/book_review/list/by_book/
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
    <td>书的ID</td>
  </tr>
</table>  

* 返回数据: 列表格式，列表中的每一项为评论对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": [
        {
            "id": 3,
            "text": "test comments (updated2)",
            "date_publish": "2023-04-12T12:24:08.580Z",
            "user_id": 40,
            "book_id": 2,
            "N_useful": 5,
            "N_not_useful": 3
        },
        {
            "id": 1,
            "text": "test comments",
            "date_publish": "2023-04-09T15:02:44.537Z",
            "user_id": 40,
            "book_id": 2,
            "N_useful": 0,
            "N_not_useful": 0
        }
    ]
}
```

### 获取一个用户创建的所有评论
* 请求地址: http://ip:port/book_review/list/by_user/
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

* 返回数据: 列表格式，列表中的每一项为评论对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": [
        {
            "id": 3,
            "text": "test comments (updated2)",
            "date_publish": "2023-04-12T12:24:08.580Z",
            "user_id": 40,
            "book_id": 2,
            "N_useful": 5,
            "N_not_useful": 3
        },
        {
            "id": 1,
            "text": "test comments",
            "date_publish": "2023-04-09T15:02:44.537Z",
            "user_id": 40,
            "book_id": 2,
            "N_useful": 0,
            "N_not_useful": 0
        }
    ]
}
```
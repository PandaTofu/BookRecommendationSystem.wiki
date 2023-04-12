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
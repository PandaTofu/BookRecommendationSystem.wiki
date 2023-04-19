### 创建Quote
* 请求地址: http://ip:port/quote/create/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>text</td>
    <td>是</td>
    <td>Quote的内容</td>
  </tr>
  <tr>
    <td>book</td>
    <td>是</td>
    <td>书本的ID，表示quote引用自此书</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是quote对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 4,
        "text": "test quote3",
        "book": 3
    }
}
```

### 删除Quote
* 请求地址: http://ip:port/quote/delete/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>quote_id</td>
    <td>是</td>
    <td>Quote的ID</td>
  </tr>
</table> 

* 返回数据: 列表格式，列表中每一项为Quote对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": [
        {
            "id": 1,
            "text": "test quote",
            "book_id": 2
        },
        {
            "id": 3,
            "text": "test quote2",
            "book_id": 2
        },
        {
            "id": 4,
            "text": "test quote3",
            "book_id": 3
        }
    ]
}
```


Welcome to the BookRecommendationSystem wiki!

* 系统使用http，不支持https
* 系统只支持POST和GET两种请求方式，如果选择不支持的请求方式，则返回[405 Method Not Allowed]
* 所有请求的格式均为form data，HTTP消息头里需设置为"application/x-www-form-urlencoded"
* POST请求，参数均放在body里
* GET请求，参数均放在url里，如"http://127.0.0.1:8000/book/detail/?book_id=2"
* 所有的返回数据均遵守下面的字典数据结构

```json
   {

    "result": true,

    "err_msg": [],

    "data": {
        "username": "test101",
        "email": "",
        "gender": 0
    }

   }
```
其中个字段含义为：
<table>
  <tr>
    <th>参数</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>result</td>
    <td>操作结果：true表示成功；false表示失败或错误</td>
  </tr>
  <tr>
    <td>err_msg</td>
    <td>错误信息，如果成功则为空列表</td>
  </tr>
  <tr>
    <td>data</td>
    <td>返回的数据结果，详细信息参阅后续的API文档</td>
  </tr>
</table>
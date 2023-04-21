### 创建读书计划
* 请求地址: http://ip:port/reading_plan/create/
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
    <td>book_name</td>
    <td>是</td>
    <td>书名</td>
  </tr>
  <tr>
    <td>period_days</td>
    <td>是</td>
    <td>计划会持续几天</td>
  </tr>
  <tr>
    <td>pages_per_day</td>
    <td>是</td>
    <td>每天都多少页书</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是读书计划的对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 4,
        "book_name": "Python4",
        "period_days": 1,
        "pages_per_day": 5,
        "clock_days": 0,
        "last_clock_date": "2023-04-18",
        "is_completed": false,
        "user": 40
    }
}
```
### 删除读书计划
* 请求地址: http://ip:port//reading_plan/delete/
* 请求方法: GET
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>plan_id</td>
    <td>是</td>
    <td>读书计划的ID</td>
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

### 获取某用户所有的读书计划
* 请求地址: http://ip:port/reading_plan/list/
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
</table> 

* 返回数据: 列表格式，列表中的每一项是读书计划的对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": [
        {
            "id": 1,
            "book_name": "Python1",
            "period_days": 60,
            "pages_per_day": 5,
            "clock_days": 0,
            "last_clock_date": "2023-04-10",
            "is_completed": false,
            "user_id": 40
        },
        {
            "id": 2,
            "book_name": "Python2",
            "period_days": 60,
            "pages_per_day": 5,
            "clock_days": 1,
            "last_clock_date": "2023-04-11",
            "is_completed": false,
            "user_id": 40
        },
        {
            "id": 3,
            "book_name": "Python3",
            "period_days": 1,
            "pages_per_day": 5,
            "clock_days": 1,
            "last_clock_date": "2023-04-16",
            "is_completed": true,
            "user_id": 40
        }
    ]
}
```

### 读书计划打卡
* 请求地址: http://ip:port/reading_plan/clock/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>plan_id</td>
    <td>是</td>
    <td>读书计划的ID</td>
  </tr>
</table> 

* 返回数据: 字典格式，返回的是打卡成功后的读书计划对象
* 返回结果示例：

```json
{
    "result": true,
    "err_msg": [],
    "data": {
        "id": 2,
        "book_name": "Python2",
        "period_days": 60,
        "pages_per_day": 5,
        "clock_days": 2,
        "last_clock_date": "2023-04-19",
        "is_completed": false,
        "user": 40
    }
}
```
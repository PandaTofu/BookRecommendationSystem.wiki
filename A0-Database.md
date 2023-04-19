### User
* 说明：用户模型
* 参数:
<table>
  <tr>
    <th>参数</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
        
  <tr>
    <td>id</td>
    <td>int</td>
    <td>键值</td>
  </tr>
  <tr>
    <td>password</td>
    <td>char</td>
    <td>加密后的密码</td>
  </tr>
  <tr>
    <td>last_login</td>
    <td>date</td>
    <td>最后一次登录时间</td>
  </tr>
  <tr>
    <td>is_superuser</td>
    <td>bool</td>
    <td>是否为管理员</td>
  </tr>
  <tr>
    <td>username</td>
    <td>char</td>
    <td>用户名</td>
  </tr>
  <tr>
    <td>first_name</td>
    <td>char</td>
    <td>名</td>
  </tr>
  <tr>
    <td>last_name</td>
    <td>char</td>
    <td>姓</td>
  </tr>
  <tr>
    <td>is_staff</td>
    <td>bool</td>
    <td>是否为员工（一般不用）</td>
  </tr>
  <tr>
    <td>is_active</td>
    <td>bool</td>
    <td>是否激活</td>
  </tr>
  <tr>
    <td>date_joined</td>
    <td>date</td>
    <td>注册时间</td>
  </tr>
  <tr>
    <td>email</td>
    <td>char</td>
    <td>邮件地址</td>
  </tr>
  <tr>
    <td>avatar</td>
    <td>image</td>
    <td>头像（不是非常确定）</td>
  </tr>
  <tr>
    <td>gender</td>
    <td>choice</td>
    <td>性别：0 unkonw, 1 male, 2 female</td>
  </tr>
  <tr>
    <td>N_medals</td>
    <td>int</td>
    <td>勋章数量（读书计划打卡获得）</td>
  </tr>
  <tr>
    <td>groups</td>
    <td>list</td>
    <td>所属用户组</td>
  </tr>
  <tr>
    <td>user_permissions</td>
    <td>list</td>
    <td>用户权限</td>
  </tr>
</table> 

### BookType
* 说明：图书类型的模型
* 参数:
<table>
  <tr>
    <th>参数</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
        
  <tr>
    <td>book_type</td>
    <td>char</td>
    <td>书的类型（最长20个字）</td>
  </tr>
</table> 

### Book
* 说明：图书模型
* 参数:
<table>
  <tr>
    <th>参数</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
        
  <tr>
    <td>name</td>
    <td>char</td>
    <td>书名（最长60个字）</td>
  </tr>
  <tr>
    <td>author</td>
    <td>char</td>
    <td>作者（最长20个字）</td>
  </tr>
  <tr>
    <td>cover</td>
    <td>image</td>
    <td>封面</td>
  </tr>
  <tr>
    <td>pages</td>
    <td>int</td>
    <td>书的总页数</td>
  </tr>
  <tr>
    <td>price</td>
    <td>decimal</td>
    <td>书的价格（整数位最多3位，小数位最多2位）</td>
  </tr>
  <tr>
    <td>desc</td>
    <td>char</td>
    <td>书内容的简介（最长200个字符）</td>
  </tr>
  <tr>
    <td>genre</td>
    <td>BookType</td>
    <td>书的类型（关联到的另一个数据类型BookType）</td>
  </tr>
  <tr>
    <td>mark</td>
    <td>decimal</td>
    <td>书的评分（整数位最多2位，小数位最多1位）</td>
  </tr>
  <tr>
    <td>N_mark</td>
    <td>int</td>
    <td>打分人数</td>
  </tr>
</table> 

### BookReview
* 说明：评论模型
* 参数:
<table>
  <tr>
    <th>参数</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
        
  <tr>
    <td>text</td>
    <td>Text(类似char，只是对于html有显示方面的帮助)</td>
    <td>评论的内容（最长60个字）</td>
  </tr>
  <tr>
    <td>date_publish</td>
    <td>DateTime</td>
    <td>发布或更新的时间</td>
  </tr>
  <tr>
    <td>user</td>
    <td>User（关联的数据模型）</td>
    <td>用户（API返回的时候是对象的id）</td>
  </tr>
  <tr>
    <td>book</td>
    <td>Book（关联的数据模型）</td>
    <td>图书（API返回的时候是对象的id）</td>
  </tr>
  <tr>
    <td>N_useful</td>
    <td>int</td>
    <td>多少人标注该评论有用</td>
  </tr>
  <tr>
    <td>N_not_useful</td>
    <td>int</td>
    <td>多少人标注该评论无用</td>
  </tr>
</table> 

### PreferenceBook
* 说明：最喜爱书本的模型
* 参数:
<table>
  <tr>
    <th>参数</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
        
  <tr>
    <td>user</td>
    <td>User</td>
    <td>用户</td>
  </tr>
  <tr>
    <td>book</td>
    <td>Book</td>
    <td>喜爱的书本</td>
  </tr>
  <tr>
    <td>created</td>
    <td>DateTime</td>
    <td>创建的时间</td>
  </tr>
</table> 

### ReadingPlan
* 说明：读书计划的模型
* 参数:
<table>
  <tr>
    <th>参数</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
        
  <tr>
    <td>book_name</td>
    <td>char</td>
    <td>书名</td>
  </tr>
  <tr>
    <td>period_days</td>
    <td>int</td>
    <td>读书计划持续几天</td>
  </tr>
  <tr>
    <td>pages_per_day</td>
    <td>int</td>
    <td>每天读多少页</td>
  </tr>
  <tr>
    <td>clock_days</td>
    <td>int</td>
    <td>打卡多少天（）</td>
  </tr>
  <tr>
    <td>last_clock_date</td>
    <td>Date</td>
    <td>最后一次打卡的日期（内部代码实现所需，同一天内不能重复打卡）</td>
  </tr>
  <tr>
    <td>is_completed</td>
    <td>bool</td>
    <td>该计划是否完成（当打卡天数等于读书计划持续的天数便完成，并获得一枚勋章）</td>
  </tr>
</table> 
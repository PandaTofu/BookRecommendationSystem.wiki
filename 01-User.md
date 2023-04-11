### 注册用户
* 请求地址: http://ip:port/accounts/signup/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>username</td>
    <td>是</td>
    <td>用户名</td>
  </tr>
  <tr>
    <td>password1</td>
    <td>是</td>
    <td>密码</td>
  </tr>
  <tr>
    <td>password2</td>
    <td>是</td>
    <td>确认密码</td>
  </tr>
</table>  
* 返回数据:无

### 登录用户
* 请求地址: http://ip:port/accounts/login/
* 请求方法: POST
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>username</td>
    <td>是</td>
    <td>用户名</td>
  </tr>
  <tr>
    <td>password</td>
    <td>是</td>
    <td>密码</td>
  </tr>
</table>  
* 返回数据:
数据结构为字典
<table>
  <tr>
    <th>参数</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>user_id</td>
    <td>登录用户的ID</td>
  </tr>
</table>

### 获取用户信息
* 请求地址: http://ip:port/accounts/profile/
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
* 返回数据:
数据结构为字典
<table>
  <tr>
    <th>参数</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>username</td>
    <td>用户名</td>
  </tr>
  <tr>
    <td>email</td>
    <td>邮件地址</td>
  </tr>
  <tr>
    <td>gender</td>
    <td>性别</td>
  </tr>
</table>

### 更新用户信息
* 请求地址: http://ip:port/accounts/update_profile/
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
    <td>email</td>
    <td>否</td>
    <td>更新的邮件地址</td>
  </tr>
  <tr>
    <td>gender</td>
    <td>否</td>
    <td>更新的性别</td>
  </tr>
</table>  
* 返回数据:
数据结构为字典，返回更新后的用户信息
<table>
  <tr>
    <th>参数</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>username</td>
    <td>用户名</td>
  </tr>
  <tr>
    <td>email</td>
    <td>邮件地址</td>
  </tr>
  <tr>
    <td>gender</td>
    <td>性别</td>
  </tr>
</table>

### 更改密码
* 请求地址: http://ip:port/accounts/password_change/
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
    <td>old_password</td>
    <td>是</td>
    <td>当前的密码</td>
  </tr>
  <tr>
    <td>new_password1</td>
    <td>是</td>
    <td>新密码</td>
  </tr>
  <tr>
    <td>new_password2</td>
    <td>是</td>
    <td>确认新密码</td>
  </tr>
</table>  
* 返回数据:无

### 搜索用户
* 请求地址: http://ip:port/accounts/search/
* 请求方法: GET
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>username</td>
    <td>是</td>
    <td>搜索的用户名</td>
  </tr>
</table>  
* 返回数据:
数据结构为字典，返回用户对象的所有字段
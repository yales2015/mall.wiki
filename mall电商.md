## 1.用户接口
### （1）登录
### url:localhost:8080/user/login
### body:
username  
password
### 返回:
```json
{
    "status": 0,
    "msg": "登录成功",
    "data": {
        "id": 1,
        "username": "admin",
        "password": "",
        "email": "admin@happymmall.com",
        "phone": "13800138000",
        "question": "问题",
        "answer": "答案",
        "role": 1,
        "createTime": 1478422605000,
        "updateTime": 1491305256000
    }
}
```
### （2）登出
### url:localhost:8080/user/logout
### body:
### 返回:
成功：
```json
{
  "status": 0,
  "msg": "登出成功"
}
```
### （3）注册
### url:localhost:8080/user/register
### body:
```json
username:test
password:123456
email:80422222@qq.com
phone:13817222289
question:您的毕业学校是？
answer:Havard
```
### 返回:
```json
成功：
{
  "status": 0,
  "msg": "注册成功"
}
用户名已存在：
{
  "status": 1,
  "msg": "用户名已存在"
}
email已存在：
{
  "status": 1,
  "msg": "email已存在"
}
```
### （4）检查用户名或邮箱是否有效
### url:localhost:8080/user/check_valid
### body:
```json
value:
type:[username/email]
```
### 返回:
```json
校验成功：
{
  "status": 0,
  "msg": "用户名存在"
}
校验失败：
{
  "status": 1,
  "msg": "校验失败，不存在"
}
```
### （5）获取用户信息
### url:localhost:8080/user/get_user_info
### body:
### 返回:
```json
成功：
{
  "status": 0,
  "data": {
    "id": 1,
    "username": "admin",
    "password": "",
    "email": "admin@happymmall.com",
    "phone": "13800138000",
    "question": "问题",
    "answer": "答案",
    "role": 1,
    "createTime": 1478422605000,
    "updateTime": 1491305256000
  }
}
失败：
{
  "status": 1,
  "msg": "用户未登陆，无法获取当前用户信息"
}
```
### （6）获取用户密保问题
### url:localhost:8080/user/forget_get_question
### body:
username
### 返回:
```json
成功：
{
  "status": 0,
  "data": "您的毕业学校是？"
}
失败：
{
  "status": 1,
  "msg": "用户不存在"
}
```
### （7）验证用户密保问题
### url:localhost:8080/user/forget_check_answer
### body:
```json
username:yy
question:您的毕业学校是？
answer:Harved
```
### 返回:
```json
成功：
{
  "status": 0,
  "data": "bf24a647-1c73-4578-a6de-c1ecdc42f633"
}
失败：
{
  "status": 1,
  "msg": "问题答案错误"
}

```
### （8）获取用户密保问题
### url:localhost:8080/user/forget_check_answer
### body:
```json
username:yy
passwordNew:654321
forgetToken:818586d8-840e-4a27-957d-b3659b5202c4#来自于验证密保问题的返回值
```
### 返回:
```json
成功：
{
  "status": 0,
  "data": "修改密码成功"
}
失败：
{
  "status": 1,
  "msg": "Token错误，请重新获取重置密码的Token"
}
```
### （9）重设密码
### url:localhost:8080/user/reset_password
### body:
```json
passwordOld:654321
passwordNew:123456
```
### 返回:
```json
成功：
{
  "status": 0,
  "msg": "密码更新成功"
}
失败：
{
  "status": 1,
  "msg": "用户未登录"
}
```
### （10）更新信息
### url:localhost:8080/user/update_information
### body:
```json
email:804773699@qq.com
phone:13817129389
question:您的毕业学校是？
answer:Harvard
```
### 返回:
```json
成功：
{
  "status": 0,
  "msg": "更新个人信息成功",
  "data": {
    "id": 24,
    "username": "yy",
    "password": null,
    "email": "804773699@qq.com",
    "phone": "13817129389",
    "question": "您的毕业学校是？",
    "answer": "Harvard",
    "role": null,
    "createTime": null,
    "updateTime": null
  }
}
失败：
{
  "status": 1,
  "msg": "用户未登录"
}
```
### （11）获取用户信息
### url:localhost:8080/user/update_information
### body:
### 返回:
```json
成功：
{
  "status": 0,
  "msg": "查找用户成功",
  "data": {
    "id": 24,
    "username": "yy",
    "password": "",
    "email": "804773699@qq.com",
    "phone": "13817129389",
    "question": "您的毕业学校是？",
    "answer": "Harvard",
    "role": 0,
    "createTime": 1516171055000,
    "updateTime": 1516178716000
  }
}
失败：
{
  "status": 10,
  "msg": "用户未登录,需要强制登录"
}
```
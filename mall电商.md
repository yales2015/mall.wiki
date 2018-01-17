## 1.用户接口
### （1）登录
### url:localhost:8080/user/login
### 类型:post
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
### 类型:post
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
### 类型:post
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
### 类型:post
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

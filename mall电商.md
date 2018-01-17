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
### （2）注册
### url:localhost:8080/user/register
### 类型:post
### body:
### 返回:

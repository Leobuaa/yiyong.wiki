数据格式样例json

```json
{
  "success": true,
  "msg": "返回信息成功",
  "data": 
  {
    "username": "Hello",
    "password": "World"
  }
}
```

或 

```json
{
  "success": true,
  "msg": "返回信息成功",
  "data":
  [
    {
      "id": "A",
      "gender": "男"
    },
    {
      "id": "B",
      "gender": "女"
    }
  ]
}
```

#### 登录
1. 管理员登录 `login(username, password)`

参数名称|数据类型|备注说明
---|---|---
username|string|管理员用户名
password|string|管理员密码

返回结果的数据格式

```json
{
  "success": true,
  "msg": "登录成功",
  "data": ""
}
```

或

```json
{
  "success": false,
  "msg": "登录失败",
  "data":
  {
    "errorCode": "1",
    "errorMsg": "您输入的用户名或密码错误"
  }
}
```

#### 管理产品类别
1. 获取产品类别 `getProductCategory()`

返回结果的数据格式

```json
{
  "success": true,
  "msg": "获取产品类别成功",
  "data":
  [
    {
      "id": "1",
      "name": "用友U8"
    },
    {
      "id": "2",
      "name": "用友T+"
    },
    {
      "id": "3",
      "name": "资产管理系统"
    },
    
  ]
}
```

或

```json
{
  "success": false,
  "msg": "获取产品类别失败",
  "data": ""
}
```

2. 添加产品类别 `addProductCategory(name)`

参数名称|数据类型|备注说明
---|---|---
name|string|产品类别的名字

返回结果的数据格式

```json
{
  "success": true,
  "msg": "添加产品类别成功",
  "data": ""
}
```

或

```json
{
  "success": false,
  "msg": "添加产品类别失败",
  "data": ""
}
```

3. 删除产品类别
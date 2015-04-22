####审核新注册的会员


1.获取待审核信息 `getVerifiedNot()`

返回结果的数据格式

```json
{
  "success":true,
  "msg":"获取待审核名单成功",
  "data":
  [
    {
      "id":1,
      "name":"华安",
      "company":"baidu",
      "phone":"13000000000",
      "landline":"110",
      "birthdate":2010-04-20,
      "gender":0,
      "password":"20100420",
      "credit":10000,
      "register_time":CURRENT_TIMESTAMP,
    },
  ],
}
```

或

```json
{
  "success":false,
  "msg":"获取待审核名单失败！",
}
```

2.审核 `examine(userID,verifiedCode)`

参数名称|数据类型|备注说明
---|---|---
userID|string|用户ID
verifiedCode|int|审核状态


返回结果的数据格式

```json
{
   "success":true,
   "msg":"审核完成",
   "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```

或

```json
{
  "success":false,
  "msg":"审核失败",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```

####管理已通过的会员

1.获取通过会员名单   `getUser()`

返回结果的数据格式

```json
{
  "success":true,
  "msg":"获取成功",
  "data":
  [
    {
      "id":1,
      "name":"华安",
      "company":"baidu",
      "phone":"13000000000",
      "landline":"110",
      "birthdate":2010-04-20,
      "gender":0,
      "password":"20100420",
      "credit":10000,
      "register_time":CURRENT_TIMESTAMP,
    },
  ],
}
```

或

```json
{
  "success":false,
  "msg":"获取失败",
}
```

2.删除会员   `deleteUser(userID)`

参数名称|数据类型|备注说明
---|---|---
userID|string|用户ID

返回结果的数据格式

```json
{
  "success":true,
  "msg":"删除成功",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```

或

```json
{
  "success":false,
  "msg":"删除失败",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```

3. 编辑会员信息   `editUser(userID,data[])`

参数名称|数据类型|备注说明
---|---|---
userID|string|用户ID
data[]|string数组|需要修改的用户信息

返回结果的数据类型

```json
{
  "success":true,
  "msg":"编辑成功",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```

或

```json
{
  "success":false,
  "msg":"编辑失败",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```

####管理客户经理

1.获取客户经理信息 `getManager()`

返回结果的数据格式

```json
{
  "success":true,
  "msg":"获取成功",
  "data":
  [
    {
      "id":1,
      "name":"李四",
      "phone":"13100000000",
    },
  ],
}
```

或

```json
{
  "success":false,
  "msg":"获取失败",
}
```

2.增加客户经理   `addManager(managerID,data[])`

参数名称|数据类型|备注说明
---|---|---
managerID|string|客户经理ID
data[]|string数组|客户经理信息

```json
{
  "success":true,
  "msg":"添加成功",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
   ],
}
```

或

```json
{
  "success":false,
  "msg":"添加失败",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
   ],
}
```

2.删除客户经理   `deleteManager(managerID)`

参数名称|数据类型|备注说明
---|---|---
managerID|string|客户经理ID

返回结果的数据格式

```json
{
  "success":true,
  "msg":"删除成功",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```

或

```json
{
  "success":false,
  "msg":"删除失败",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```


3. 编辑会员信息   `editManager(managerID,data[])`

参数名称|数据类型|备注说明
---|---|---
managerID|string|客户经理ID
data[]|string数组|需要修改的客户经理信息

返回结果的数据类型

```json
{
  "success":true,
  "msg":"编辑成功",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```

或

```json
{
  "success":false,
  "msg":"编辑失败",
  "data":
   [
      {
         "id":1,
      },
      {
         "id":2,
      },
      {
         "id":3,
      },
   ],
}
```
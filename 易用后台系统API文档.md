数据格式样例json

```json
{
  "success": true,
  "msg": "返回信息成功",
  "data": 
  {
    "username": "Hello",
    "password": "World"
  },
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
  ],
}
```

#### 登录
1.管理员登录 `login(username, password)` 前端：`/adminLogin`

参数名称|数据类型|备注说明
---|---|---
username|string|管理员用户名
password|string|管理员密码

返回结果的数据格式

```json
{
  "success": true,
  "msg": "登录管理员成功",
}
```

或

```json
{
  "success": false,
  "msg": "登录管理员失败",
  "data":
  {
    "errorCode": "1",
    "errorMsg": "您输入的用户名或密码错误",
  },
}
```

2.判断是否登录 `isLogin()` 前端：`/adminIsLogin`

返回结果的数据格式

```json
{
  "success": true,
  "msg": "管理员已经登录",
  "data": {
    "username": "admin",
  }
}
```

或

```json
{
  "success": false,
  "msg": "管理员尚未登录",
}
```

3.登出 `logout()` 前端：`/adminLogout`

返回结果的数据格式

```json
{
  "success": true,
  "msg": "登出管理员成功",
}
```

#### 管理产品类别
1.获取产品类别 `getProductCategory(page = 1, size = 10)`

参数名称|数据类型|备注说明
---|---|---
page|int|特定页码的产品类别，默认值为1
size|int|每一页显示产品类别的数量，默认值为10

返回结果的数据格式

```json
{
  "success": true,
  "msg": "获取产品类别成功",
  "data":
  [
    {
      "id": "1",
      "name": "用友U8",
    },
    {
      "id": "2",
      "name": "用友T+",
    },
    {
      "id": "3",
      "name": "资产管理系统",
    },
    
  ],
}
```

或

```json
{
  "success": false,
  "msg": "获取产品类别失败",
}
```

2.添加产品类别 `addProductCategory(name)`

参数名称|数据类型|备注说明
---|---|---
name|string|产品类别的名字

返回结果的数据格式

```json
{
  "success": true,
  "msg": "添加产品类别成功",
}
```

或

```json
{
  "success": false,
  "msg": "添加产品类别失败",
}
```

3.删除产品类别 `deleteProductCategory(id)`

参数名称|数据类型|备注说明
---|---|---
id|int|产品类别的id

返回结果的数据格式

```json
{
  "success": true,
  "msg": "删除产品类别及改产品类别下的产品版本成功",
}
```

或

```json
{
  "success": false,
  "msg": "删除产品类别失败",
}
```

4.更新产品类别 `updateProductCategory(id, name)`

参数名称|数据类型|备注说明
---|---|---
id|int|产品类别的id
name|string|产品类别的名字

返回结果的数据格式

```json
{
  "success": true,
  "msg": "更新产品类别成功",
}
```

或

```json
{
  "success": false,
  "msg": "更新产品类别失败",
}
```


#### 管理产品版本

1.获取产品版本 `getProductVersion(categoryId = 0, page = 1, size = 10)`

参数名称|数据类型|备注说明
---|---|---
categoryId|int|产品类别的id，默认值为0，当id为0时则返回所有产品类别的产品版本
page|int|特定页码的产品版本，默认值为1
size|int|每一页显示产品版本的数量，默认值为10

返回结果的数据格式

```json
{
  "success": true,
  "msg": "获取产品版本成功",
  "data":
  [
    {
      "id": "1",
      "categoryId": "1",
      "categoryName": "易用U8",
      "name": "U812",
    },
    {
      "id": "2",
      "categoryId": "1",
      "categoryName": "易用U8",
      "name": "U890",
    },
    {
      "id": "3",
      "categoryId": "1",
      "categoryName": "易用U8",
      "name": "U910",
    },
    
  ],
}
```

或

```json
{
  "success": false,
  "msg": "获取产品版本失败",
}
```

2.添加产品版本 `addProductVersion(categoryId, name)`

参数名称|数据类型|备注说明
---|---|---
categoryId|int|产品类别的id
name|string|产品版本的名字

返回结果的数据格式

```json
{
  "success": true,
  "msg": "添加产品版本成功",
}
```

或

```json
{
  "success": false,
  "msg": "添加产品版本失败",
}
```

3.删除产品版本 `deleteCategoryVersion(id)`

参数名称|数据类型|备注说明
---|---|---
id|int|产品类别的id

返回结果的数据格式

```json
{
  "success": true,
  "msg": "删除产品类别及改产品类别下的产品版本成功",
}
```

或

```json
{
  "success": false,
  "msg": "删除产品类别失败",
}
```

4.更新产品版本 `updateProductVersion(id, categoryId, name)`

参数名称|数据类型|备注说明
---|---|---
id|int|产品版本的id
categoryId|int|产品类别的id
name|string|产品版本的名字

返回结果的数据格式

```json
{
  "success": true,
  "msg": "更新产品版本成功",
}
```

或

```json
{
  "success": false,
  "msg": "更新产品版本失败",
}
```


#### 管理消费类别
1.获取消费类别 `getConsumptionType(page = 1, size = 10)`

参数名称|数据类型|备注说明
---|---|---
page|int|特定页码的消费类别，默认值为1
size|int|每一页显示消费类别的数量，默认值为10

返回结果的数据格式

```json
{
  "success": true,
  "msg": "获取消费类别成功",
  "data":
  [
    {
      "id": "1",
      "name": "软件费用",
    },
    {
      "id": "2",
      "name": "实施费用",
    },
    {
      "id": "3",
      "name": "开发费用",
    },
    
  ],
}
```

或

```json
{
  "success": false,
  "msg": "获取产品类别失败",
}
```

2.添加消费类别 `addConsumptionType(name)`

参数名称|数据类型|备注说明
---|---|---
name|string|消费类别的名字

返回结果的数据格式

```json
{
  "success": true,
  "msg": "添加消费类别成功",
}
```

或

```json
{
  "success": false,
  "msg": "添加消费类别失败",
}
```

3.删除消费类别 `deleteConsumptionType(id)`

参数名称|数据类型|备注说明
---|---|---
id|int|消费类别的id

返回结果的数据格式

```json
{
  "success": true,
  "msg": "删除消费类别成功",
}
```

或

```json
{
  "success": false,
  "msg": "删除消费类别失败",
}
```

4.更新消费类别 `updateConsumptionType(id, name)`

参数名称|数据类型|备注说明
---|---|---
id|int|消费类别的id
name|string|消费类别的名字

返回结果的数据格式

```json
{
  "success": true,
  "msg": "更新消费类别成功",
}
```

或

```json
{
  "success": false,
  "msg": "更新消费类别失败",
}
```


#### 管理礼品
1.获取礼品 `getPresent(page = 1, size = 10)`

参数名称|数据类型|备注说明
---|---|---
page|int|特定页码的礼品，默认值为1
size|int|每一页显示礼品的数量，默认值为10

返回结果的数据格式

```json
{
  "success": true,
  "msg": "获取礼品成功",
  "data":
  [
    {
      "id": "1",
      "name": "雨伞",
      "pictureUrl": "images.com/images/01",
      "description": "雨伞一把，送给敌人最好的礼物。你若不举，便是晴天。",
      "credit": "10",
    },
    {
      "id": "2",
      "name": "水杯",
      "pictureUrl": "",
      "description": "",
      "credit": "",
    },
    {
      "id": "3",
      "name": "代金券",
      "pictureUrl": "",
      "description": "",
      "credit": "",
    },
    
  ],
}
```

或

```json
{
  "success": false,
  "msg": "获取礼品失败",
}
```

2.添加礼品 `addPresent(name, picture, description, credit)`

参数名称|数据类型|备注说明
---|---|---
name|string|礼品的名字
picture|file|礼品的图片文件
description|string|礼品的简介描述
credit|int|兑换该礼品所需积分

返回结果的数据格式

```json
{
  "success": true,
  "msg": "添加礼品成功",
}
```

或

```json
{
  "success": false,
  "msg": "添加礼品失败",
}
```

3.删除礼品 `deletePresent(id)`

参数名称|数据类型|备注说明
---|---|---
id|int|礼品的id

返回结果的数据格式

```json
{
  "success": true,
  "msg": "删除礼品成功",
}
```

或

```json
{
  "success": false,
  "msg": "删除礼品失败",
}
```

4.更新礼品 `updatePresent(id, name, picture, description, credit)`

参数名称|数据类型|备注说明
---|---|---
id|int|礼品的id
name|string|礼品的名字
picture|file|礼品的图片文件
description|string|礼品的简介描述
credit|int|兑换该礼品所需积分

返回结果的数据格式

```json
{
  "success": true,
  "msg": "更新礼品成功",
}
```

或

```json
{
  "success": false,
  "msg": "更新礼品失败",
}
```

#### 管理兑换规则
1.获取兑换规则 `getRule(page = 1, size = 10)`

参数名称|数据类型|备注说明
---|---|---
page|int|特定页码的兑换规则，默认值为1
size|int|每一页显示兑换规则的数量，默认值为10

返回结果的数据格式

```json
{
  "success": true,
  "msg": "获取兑换规则成功",
  "data":
  [
    {
      "id": "1",
      "name": "积分兑换规则",
      "content": "1000元开发费可兑换1积分",
    },
    {
      "id": "2",
      "name": "",
      "content": "",
    },
    {
      "id": "3",
      "name": "",
      "content": "",
    },
    
  ],
}
```

或

```json
{
  "success": false,
  "msg": "获取积分兑换规则失败",
}
```

2.添加积分兑换规则 `addRule(name, content)`

参数名称|数据类型|备注说明
---|---|---
name|string|积分兑换规则的名字
content|string|积分兑换规则的内容

返回结果的数据格式

```json
{
  "success": true,
  "msg": "添加积分兑换规则成功",
}
```

或

```json
{
  "success": false,
  "msg": "添加积分兑换规则失败",
}
```

3.删除积分兑换规则 `deleteRule(id)`

参数名称|数据类型|备注说明
---|---|---
id|int|积分兑换规则的id

返回结果的数据格式

```json
{
  "success": true,
  "msg": "删除积分兑换规则成功",
}
```

或

```json
{
  "success": false,
  "msg": "删除积分兑换规则失败",
}
```

4.更新积分兑换规则 `updateRule(id, name, content)`

参数名称|数据类型|备注说明
---|---|---
id|int|积分兑换规则的id
name|string|积分兑换规则的名字
content|string|积分兑换规则的内容


返回结果的数据格式

```json
{
  "success": true,
  "msg": "更新积分兑换规则成功",
}
```

或

```json
{
  "success": false,
  "msg": "更新积分兑换规则失败",
}
```


#### 管理积分兑换记录
1.获取积分兑换记录 `getCreditExchange(page = 1, size = 10)`

参数名称|数据类型|备注说明
---|---|---
page|int|特定页码的积分兑换记录，默认值为1
size|int|每一页显示积分兑换记录的数量，默认值为10

返回结果的数据格式

```json
{
  "success": true,
  "msg": "获取积分兑换记录成功",
  "data":
  [
    {
      "id": "1",
      "userId": "1",
      "productCategory": "用友U8",
      "productVersion": "U820",
      "consumptionType": "软件费用",
      "managerName": "张全蛋",
      "credit": "10",
      "money": "10000",
      "availability": "1",
      "exchangeTime": "2015/04/21 15:43:25",
    },
    {
      "id": "2",
      "userId": "",
      "productCategory": "",
      "productVersion": "",
      "consumptionType": "",
      "managerName": "",
      "credit": "",
      "availability": "",
      "exchangeTime": "2015/04/21 15:43:25",
    },
    {
      "id": "3",
      "userId": "",
      "productCategory": "",
      "productVersion": "",
      "consumptionType": "",
      "managerName": "",
      "credit": "",
      "availability": "",
      "exchangeTime": "2015/04/21 15:43:25",
    },
    
  ],
}
```

或

```json
{
  "success": false,
  "msg": "获取积分兑换记录失败",
}
```


2.删除积分兑换记录(将其标记为无效, 扣除用户的积分) `deleteCreditExchange(id)`

参数名称|数据类型|备注说明
---|---|---
id|int|积分兑换记录的id

返回结果的数据格式

```json
{
  "success": true,
  "msg": "删除积分兑换记录成功",
}
```

或

```json
{
  "success": false,
  "msg": "删除积分兑换记录失败",
}
```


#### 管理积分使用记录

1.获取积分兑换记录 `getCreditUsage(page = 1, size = 10)`

参数名称|数据类型|备注说明
---|---|---
page|int|特定页码的积分使用记录，默认值为1
size|int|每一页显示积分使用记录的数量，默认值为10

返回结果的数据格式

```json
{
  "success": true,
  "msg": "获取积分使用记录成功",
  "data":
  [
    {
      "id": "1",
      "userId": "1",
      "presentId": "1",
      "presentName": "雨伞",
      "pictureUrl": "images.com/images/01",
      "description": "雨伞一把，送给敌人最好的礼物。你若不举，便是晴天。",
      "credit": "10",
      "useTime": "2015/04/21 16:30:30",
    },
    {
      "id": "2",
      "userId": "2",
      "presentId": "1",
      "presentName": "雨伞",
      "pictureUrl": "images.com/images/01",
      "description": "雨伞一把，送给敌人最好的礼物。你若不举，便是晴天。",
      "credit": "10",
      "useTime": "2015/04/21 16:30:30",
    },
    {
      "id": "3",
      "userId": "2",
      "presentId": "1",
      "presentName": "雨伞",
      "pictureUrl": "images.com/images/01",
      "description": "雨伞一把，送给敌人最好的礼物。你若不举，便是晴天。",
      "credit": "10",
      "useTime": "2015/04/21 16:30:30",
    },
    
  ],
}
```

或

```json
{
  "success": false,
  "msg": "获取积分使用记录失败",
}
```


#### 群发手机短信至部分会员

1. 发送短信  sendSMS(content, phones)

参数名称|数据类型|备注说明
---|---|---
content|string|短信的内容
phones|string|会员手机号码的数组, "18812345678,13012345678,..."
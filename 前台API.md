1. 用户注册(存储公司的信息, 绑定用户, 通知管理员审核, 审核通过后给会员发送短信)
1. 用户登录(通过已经通过审核的公司和密码进行登录, 并绑定该用户)
1. 通过手机号修改密码(可通过已经绑定公司的用户通过手机号码去发送密码, 尚待明确)
1. 兑换积分(通知客户经理审核，根据回复的内容来确定是否添加积分)
1. 兑换礼品
1. 通过wechatID判断用户的状态(是否存在, 所绑定的公司是否通过审核)
    1. 用户不存在
    1. 用户存在但是绑定的公司并未通过审核
    1. 用户存在并且公司通过了审核

* `getUserStatus(wechatId)`

```json
{
    "success": false,
    "msg": "用户不存在",
    "code": 1,
}

{
    "success": false,
    "msg": "用户已经注册但是仍在审核过程中",
    "code": 2,
}

{
    "success": true,
    "msg": "用户存在并且已经通过审核",
    "code": 3,
}
```

* `userRegister(name, company, phone, landline, birthdate, gender, password, wechatId)`

参数名称|数据类型|备注说明
---|---|---
name|string|客户名称
company|string|公司名称 *
phone|string|客户手机号码 *
landline|string|公司座机 *
birthdate|date|客户生日, 选填
gender|int|客户性别, 选填, 0保密, 1男, 2女
password|string|密码 *
wechatId|string|该用户的微信id *

```json
{
    "success": true,
    "msg": "成功提交用户信息，请耐心等待审核结果，审核结果将以手机短信的形式通知。",
    "code": 1,
}

{
    "success": false,
    "msg": "该微信用户已经注册，尚未通过审核，请耐心等待。",
    "code": 2,
}

{
    "success": false,
    "msg": "该微信用户已经注册，并且通过审核，请不要重复注册。",
    "code": 3,
}

{
    "success": false,
    "msg": "该公司已经注册, 但未通过审核。",
    "code": 4,
}

{
    "success": false,
    "msg": "该公司已经注册, 并且通过审核，请不要重复注册。",
    "code": 5,
}

{
    "success": false,
    "msg": "注册出现错误，请再次注册。",
    "code": 6,
}

{
    "success": false,
    "msg": "输入的数据格式有误",
    "code": 7,
}
```

* `userLogin(company, password, wechatId)`

参数名称|数据类型|备注说明
---|---|---
company|string|公司名称
password|string|密码
wechatId|string|用户微信id

```json
{
    "success": true,
    "msg": "登录成功",
    "code": 1,
}

{
    "success": false,
    "msg": "公司名称或密码错误，请重新输入后登录",
    "code": 2,
}

{
    "success": false,
    "msg": "该公司尚未注册，请先进行注册",
    "code": 3,
}

{
    "success": false,
    "msg": "该公司已经注册，还未通过审核",
    "code": 4,
}

{
    "success": false,
    "msg": "该微信用户已经绑定公司，可直接登录",
    "code": 5,
}

{
    "success": false,
    "msg": "输入的数据格式有误",
    "code": 6,
}
```


* `creditExchange(productCategory, productVersion, consumptionType, managerName, money)`

参数名称|数据类型|备注说明
---|---|---
productCategory|string|产品类别
productVersion|string|产品版本
consumptionType|string|消费类别
managerName|string|客户经理姓名
money|int|消费金额
wechatId|string|用户微信id

```json
{
    "success": true,
    "msg": "积分兑换记录已经提交，请耐心等待审核",
    "code": 1,
}

{
    "success": false,
    "msg": "该用户或公司暂不具备兑换积分的资格",
    "code": 2,
}

{
    "success": false,
    "msg": "输入的数据格式有误",
    "code": 3,
}

{
    "success": false,
    "msg": "提交积分兑换记录失败，请再次提交",
    "code": 4,
}
```
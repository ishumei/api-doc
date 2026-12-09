---
title: 账户与账单接口 | 数美
sidebar_label: 账户与账单接口

hide_title: true
description:
keywords:
  - 纠错文档
---

# 数美对外开放接口使用手册 - 账户与账单

---

版权所有，翻版必究

---

## 1. 文档目标

提供数美对外开放接口中账户余额查询与账单明细查询的调用说明。

## 2. 接口说明

- 接口访问凭证 accessKey 是每次调用接口必带参数，要求放到 Request-Body 中
- Request-Body 中必须是标准的 Json 格式
- 请求及返回结果都使用 UTF-8 字符集进行编码

### 2.1. 查询账户余额

**请求 URL**
https://api-web-bj.fengkongcloud.com/saas/balance/v1

**请求方法**
POST

**输入参数**

| 字段      | 类型   | 说明                     | 是否必须 |
| --------- | ------ | ------------------------ | -------- |
| accessKey | string | 用于权限认证，由数美提供 | 是       |

**输入示例**

```json
{
  "accessKey": "xxxxx"
}
```

**输出参数**

| 字段    | 类型   | 说明                        | 是否必须 |
| ------- | ------ | --------------------------- | -------- |
| code    | int    | 状态码，1100 成功，其他失败 | 是       |
| message | string | 提示语                      | 是       |
| content | object | 数据对象                    | 是       |

content 中的子参数：

| 字段    | 类型  | 说明           | 是否必须 |
| ------- | ----- | -------------- | -------- |
| balance | float | 余额，单位：元 | 是       |

**输出示例**

```json
{
  "code": 1100,
  "message": "成功",
  "content": {
    "balance": 1357.65
  }
}
```

### 2.2. 查询账单明细

**请求 URL**
https://api-operation-bj.fengkongcloud.com/api/bill/get

**请求方法**
POST

**输入参数**

说明: 对外api使用Accesskey（参数key为X-Accesskey）方式验证，每次请求需在HTTP请求头Header中携带此参数。

请求Header参数如下:

| 参数名称    | 类型   | 是否必选 | 说明                                  |
| ----------- | ------ | -------- | ------------------------------------- |
| X-Accesskey | string | 是       | 用于权限认证,开通账号服务时由数美提供 |

请求其他参数放在HTTP Body中,具体参数如下:

| 参数名称     | 类型   | 是否必选 | 说明              |
| ------------ | ------ | -------- | ----------------- |
| organization | string | 是       | 公司标识          |
| date         | string | 是       | 时间 示例:2023-10 |



**输入示例**

```json
{
  "organization":"xxxxx",
  "date":"2023-10"
}
```

**输出参数**

| 参数名称 | 类型   | 说明                                                         |
| -------- | ------ | ------------------------------------------------------------ |
| code     | int    | 返回码<br />1100：成功<br />1902: QPS超限<br />1902: 参数不合法<br />1903: 服务异常 |
| message  | string | 返回码详情描述                                               |
| content  | object    | 账单数据列表                                                 |



content 字段如下所示:

| 参数名称         | 类型   | 说明                          |
| ---------------- | ------ | ----------------------------- |
| name             | string | 公司简称                      |
| fullName         | string | 公司全称                      |
| totalPrice       | float  | 总金额   精度为小数点后2位    |
| writeOffPrice    | float  | 核销金额   精度为小数点后2位  |
| couponPrice      | float  | 优惠券金额  精度为小数点后2位 |
| cashPrice        | float  | 现金金额  精度为小数点后2位   |
| monthlyStatement | object    | 月账单                        |

monthlyStatement 是一个对象，key-value结构，key是产品标识，value中的字段如下

| 参数名称        | 类型     | 说明                                                         |
| --------------- |--------| ------------------------------------------------------------ |
| requestCount    | object | 请求量<br />请求量为用户请求api的量级，一次请求记1。音频流的requestCount为截取的音频片段数量。 |
| requestDuration | object | 请求音频时长<br />请求音频时长为客户请求的音频类数据的总时长 |
| bill            | array  | 月账单明细                                                   |

requestCount字段如下所示

| 参数名称 | 类型   | 说明   |
| -------- | ------ | ------ |
| count    | int    | 请求量 |
| unit     | string | 单位   |

requestDuration字段如下所示

| 参数名称 | 类型   | 说明     |
| -------- | ------ | -------- |
| duration | int    | 请求时长 |
| unit     | string | 单位     |

bill 字段如下所示

| 参数名称       | 类型     | 说明                                                         |
| -------------- |--------| ------------------------------------------------------------ |
| date           | string | 日期:年-月                                                   |
| product        | string | 产品                                                         |
| appName        | string | 应用名称                                                     |
| functionName   | string | 功能                                                         |
| unitPrice      | float  | 单价  精度为小数点后6位                                      |
| priceUnit      | string | 计费单位                                                     |
| count          | float  | 调用量  精度为小数点后4位<br />调用量为调用模型的次数，是真实的计费量，和请求量有区别。例如图片会按照截帧图计费，一张图如果被截了2张截帧图，请求量计1，调用量计2。 |
| unit           | string | 调用量单位                                                   |
| price          | float  | 总金额  精度为小数点后2位                                    |
| dailyStatement | array  | 日账单                                                       |



dailyStatement字段如下所示

| 参数名称     | 类型   | 说明                        |
| ------------ | ------ | --------------------------- |
| date         | string | 日期:年-月-日               |
| product      | string | 产品                        |
| appName      | string | 应用名称                    |
| functionName | string | 功能                        |
| unitPrice    | float  | 单价  精度为小数点后6位     |
| priceUnit    | string | 计费单位                    |
| count        | float  | 调用量  精度为小数点后4位   |
| unit         | string | 调用量单位                  |
| price        | float  | 计费金额  精度为小数点后2位 |



**输出示例**

```json
{
    "code": 1100,
    "message": "success",
    "content": {
        "name": "xxxx",
        "fullName": "xxxxx",
        "totalPrice": 559.35,
        "writeOffPrice": 0,
        "couponPrice": 0,
        "cashPrice": 559.35,
        "monthlyStatement": {
            "POST_AUDIOSTREAM_EN": {
                "requestCount": {
                    "count": 5409487763,
                    "unit": "次"
                },
                "requestDuration": {
                    "duration": 5409487763,
                    "unit": "秒"
                },
                "bill": [
                    {
                        "date": "2023-12",
                        "product": "智能语义-智能音频流识别（英语）",
                        "appName": "默认应用",
                        "functionName": "娇喘",
                        "unitPrice": 0.01,
                        "priceUnit": "元/小时",
                        "count": 49339.3514,
                        "unit": "小时",
                        "price": 493.39,
                        "dailyStatement": [
                            {
                                "date": "2023-12-31",
                                "product": "智能语义-智能音频流识别（英语）",
                                "appName": "默认应用",
                                "functionName": "娇喘",
                                "unitPrice": 0.01,
                                "priceUnit": "元/小时",
                                "count": 49339.3514,
                                "unit": "小时",
                                "price": 493.39
                            }
                        ]
                    }
                ]
            },
            "POST_IMG": {
                "requestCount": {
                    "count": 157690,
                    "unit": "次"
                },
                "requestDuration": {
                    "duration": 0,
                    "unit": "秒"
                },
                "bill": [
                    {
                        "date": "2023-12",
                        "product": "智能视觉-智能图片识别",
                        "appName": "默认应用",
                        "functionName": "图片文字违规识别",
                        "unitPrice": 1.5,
                        "priceUnit": "元/万张",
                        "count": 15.7691,
                        "unit": "万张",
                        "price": 23.65,
                        "dailyStatement": [
                            {
                                "date": "2023-12-31",
                                "product": "智能视觉-智能图片识别",
                                "appName": "默认应用",
                                "functionName": "图片文字违规识别",
                                "unitPrice": 1.5,
                                "priceUnit": "元/万张",
                                "count": 15.7691,
                                "unit": "万张",
                                "price": 23.65
                            }
                        ]
                    }
                ]
            },
            "POST_VIDEO": {
                "requestCount": {
                    "count": 282049,
                    "unit": "次"
                },
                "requestDuration": {
                    "duration": 0,
                    "unit": "秒"
                },
                "bill": [
                    {
                        "date": "2023-12",
                        "product": "天净-智能视频文件识别",
                        "appName": "默认应用",
                        "functionName": "截帧图片色情&性感",
                        "unitPrice": 1.5,
                        "priceUnit": "元/万次",
                        "count": 28.2049,
                        "unit": "万次",
                        "price": 42.31,
                        "dailyStatement": [
                            {
                                "date": "2023-12-31",
                                "product": "天净-智能视频文件识别",
                                "appName": "默认应用",
                                "functionName": "截帧图片色情&性感",
                                "unitPrice": 1.5,
                                "priceUnit": "元/万次",
                                "count": 28.2049,
                                "unit": "万次",
                                "price": 42.31
                            }
                        ]
                    }
                ]
            }
        }
    }
}
```

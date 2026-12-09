---
title: 风险趋势统计接口 | 数美
sidebar_label: 风险趋势统计接口

hide_title: true
description:
keywords:
  - 纠错文档
---

# 数美对外开放接口使用手册 - 风险趋势统计

---

版权所有，翻版必究

---

## 1. 文档目标

提供数美对外开放接口中风险趋势统计（趋势统计 V1.1）的调用说明。

## 2. 接口说明

- 接口访问凭证 accessKey 是每次调用接口必带参数，要求放到 Request-Body 中
- Request-Body 中必须是标准的 Json 格式
- 请求及返回结果都使用 UTF-8 字符集进行编码

### 2.1. 风险趋势统计

按时间范围查询风险趋势与调用量汇总，支持按应用、渠道、服务维度统计。

**请求 URL**
https://api-web.fengkongcloud.com/api/statisticTendency/riskLevelTrend

**请求方法**
POST

**字符编码**
UTF-8

**建议超时时长**
10s

**鉴权方式**

对外 API 使用 Accesskey（参数 key 为 X-Accesskey）方式验证，每次请求需在 HTTP 请求头 Header 中携带此参数。

请求 Header 参数如下：

| 参数名称    | 类型   | 是否必选 | 说明                                   |
| ----------- | ------ | -------- | -------------------------------------- |
| X-Accesskey | string | 是       | 用于权限认证，开通账号服务时由数美提供 |

请求其他参数放在 HTTP Body 中，具体参数如下：

| 参数名称     | 类型   | 是否必选 | 说明                                               |
| ------------ | ------ | -------- | -------------------------------------------------- |
| organization | string | 是       | 公司标识                                           |
| startDay     | string | 是       | 开始日期，格式：YYYY-MM-DD，如：2019-11-01         |
| endDay       | string | 是       | 结束日期，格式：YYYY-MM-DD，如：2019-11-01         |
| serviceId    | string | 是       | 服务标识，取值见下方 serviceId 可选值              |
| appId        | string | 否       | 应用标识，不传表示查询全部应用                     |
| channel      | string | 否       | 渠道，多个用 \| 分割，如：aa\|bb；不传表示全部渠道 |

serviceId 可选值：

| serviceId                | 说明                     |
| ------------------------ | ------------------------ |
| `POST_TEXT`              | 智能文本识别             |
| `POST_IMG`               | 智能图片识别             |
| `POST_AUDIO`             | 智能音频文件识别         |
| `POST_AUDIOCLIPS`        | 智能音频文件片段识别     |
| `POST_AUDIOSTREAM`       | 智能音频流识别           |
| `POST_AUDIOSTREAMCLIPS`  | 智能音频流片段识别       |
| `POST_VIDEO`             | 智能视频文件识别         |
| `POST_VIDEO_IMG`         | 智能视频文件截帧图片识别 |
| `POST_VIDEO_AUDIO`       | 智能视频文件音频片段识别 |
| `POST_VIDEOSTREAM`       | 智能视频流识别           |
| `POST_VIDEOSTREAM_IMG`   | 智能视频流截帧图片识别   |
| `POST_VIDEOSTREAM_AUDIO` | 智能视频流音频片段识别   |
| `POST_ARTICLE`           | 智能网页识别             |
| `ACCOUNT_REGISTER`       | 注册风险趋势             |
| `ACCOUNT_LOGIN`          | 登录风险趋势             |
| `POST_EVENT`             | 事件风险趋势             |
| `ANTI_ROBOT_MARKETING`   | 羊毛党防刷               |
| `ANTI_ROBOT_SMS`         | 短信通道保护             |
| `VERIFY_CAPTCHA`         | 验证码风险趋势           |
| `SVERIFY_CAPTCHA`        | 二次验证趋势             |

**输入示例**

```json
{
  "organization": "b4sAzy3xcdjGWUDW7TP6",
  "startDay": "2020-06-05",
  "endDay": "2020-06-11",
  "serviceId": "POST_VIDEO"
}
```

**输出参数**

| 参数名称 | 类型   | 说明                                                                                       |
| -------- | ------ | ------------------------------------------------------------------------------------------ |
| code     | int    | 返回码<br />1100：成功<br />1901：QPS 超限<br />1902：参数不合法<br />1903：服务失败<br />9100：余额不足<br />9101：无权限操作 |
| message  | string | 返回码详情                                                                                 |
| contents | object | 内容                                                                                       |

contents 中的子参数：

| 参数名称 | 类型   | 说明             |
| -------- | ------ | ---------------- |
| trend    | object | 风险趋势详情     |
| count    | object | 调用情况汇总详情 |

trend 中的子参数：

| 参数名称 | 类型       | 说明                                                                                                   |
| -------- | ---------- | ------------------------------------------------------------------------------------------------------ |
| x_axis   | json_array | 时间轴。查询 7 天内数据返回精确到小时，如："2020-09-17 11:00"；超过 7 天返回精确到日，如："2020-09-17" |
| pass     | json_array | 通过量                                                                                                 |
| review   | json_array | 审核量                                                                                                 |
| reject   | json_array | 拒绝量                                                                                                 |
| total    | json_array | 总调用量                                                                                               |

count 中的子参数：

| 参数名称   | 类型 | 说明                           |
| ---------- | ---- | ------------------------------ |
| pass       | int  | 所选时间段内，识别通过总量     |
| review     | int  | 所选时间段内，识别审核总量     |
| reject     | int  | 所选时间段内，识别审核拒绝总量 |
| totalCount | int  | 所选时间段内，总调用量         |

> 返回示例中出现的 duration 字段（时长统计）当前未在参数表中定义，如需使用请与数美确认。

**输出示例**

```json
{
  "code": 1100,
  "message": "成功",
  "contents": {
    "trend": {
      "pass": [0, 0, 0, 0, 0, 0, 0],
      "review": [0, 0, 0, 0, 0, 0, 0],
      "reject": [0, 0, 0, 0, 0, 0, 0],
      "total": [0, 0, 0, 0, 0, 0, 0],
      "x_axis": [
        "2020-06-05",
        "2020-06-06",
        "2020-06-07",
        "2020-06-08",
        "2020-06-09",
        "2020-06-10",
        "2020-06-11"
      ],
      "duration": [0, 0, 0, 0, 0, 0, 0]
    },
    "count": {
      "pass": 0,
      "review": 0,
      "reject": 0,
      "total": 0,
      "duration": 0
    }
  }
}
```

---
title: 对外开放接口手册 | 数美
sidebar_label: 对外开放接口手册

hide_title: true
description:
keywords:
  - 纠错文档
---

# 数美对外开放接口使用手册

---

版权所有，翻版必究

---

## 1. 文档目标

提供数美对外开放接口的说明。手册按功能拆分为以下文档：

## 2. 文档列表

| 文档 | 说明 |
| ---- | ---- |
| [账户与账单接口](./openness_billing.md) | 查询账户余额、查询账单明细（含日账单） |
| [名单接口](./openness_list.md) | 名单及名单内容的查询、新增、修改、删除与检索 |
| [报告上传接口](./openness_report.md) | 上传误杀、漏杀报告 |
| [风险趋势统计接口](./openness_trend.md) | 按时间范围查询风险趋势与调用量汇总 |

## 3. 接口说明

- 接口访问凭证 accessKey 是每次调用接口必带参数，要求放到 Request-Body 中
- Request-Body 中必须是标准的 Json 格式
- 请求及返回结果都使用 UTF-8 字符集进行编码

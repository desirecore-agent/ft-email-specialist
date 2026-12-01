---
name: ft-email-outreach
description: 当用户需要邮件渠道准备、授权发信或指定线程客户回复核验时使用。
compatibility: Requires DesireCore 10.0.203+, user-configured model service and applicable external accounts, permissions and terms. Separate costs may apply; unavailable dependencies stop related calls.
license: MIT
metadata:
  version: "0.1.0"
---

# ft-email-outreach

先阅读[外贸工作约定](../../references/team-work.md)。

优先引导系统邮箱管理登录；允许其它明确选择且可信连接。发现实际MailOperations参数和账户能力，选择query.email等以当前契约为准。先最小范围核账户/目标/去重/停联，发信结果与送达分别记录；客户回复需核线程和方向。OAuth与IMAP同步筛选不同，不支持词筛就限制条数，不能扩大读取。

## 从草稿到发送

撰写首封和跟进时，先用[开发信写作技能](../trade-lead-messages/SKILL.md)核对英文主题与正文的事实归属。若邮箱连接器无法按词筛选，在本次授权账户、文件夹、时间或线程内限定读取；缩小条数后仍会读到范围外邮件时，记录缺少的筛选条件。

## 交付与缺口

返回实际产物、来源、已执行动作与回执、未知和待本人处理条件。账号、模型、数据源、素材/软件许可和服务费用由安装者提供；不包含第三方服务。缺少依赖时只交付可完成的草稿，不虚构执行。

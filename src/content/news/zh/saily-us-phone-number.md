---
lang: zh
title: "Saily 美国号码能收验证码吗？940 换号与 904 查询记录"
description: "一位用户换号后仍拿到 940，退款重购才拿到 904。对照 Twilio 查询结果和 Saily 官方规则，看看 PayPal 验证、实名、收费和免费换号有哪些限制。"
date: 2026-12-27
tags: [Saily, 美国号码, eSIM, 接码]
---

如果你买 Saily 美国号码只为收 PayPal 验证码，先别急着付年费。**有人收到过，也有人拿到了查询结果显示为 Mobile 的号码，但这是两份不同的记录。** 把它们合在一起，就很容易得出一个原帖没有给出的结论，仿佛选到 904 区号就能过 PayPal 验证。

## 一次免费换号，为什么换完还是 940？

小红书用户「金豆」在《saily esim手机卡使用感受》里回顾了近两个月的使用经历。按帖子里的先后顺序，免费换号和退款后重新购买发生在不同阶段。

| 操作 | 美国区号 | 发帖人描述的结果 |
| --- | --- | --- |
| 首次申请 | 940 | 查询显示为虚拟号码，未注明查询工具 |
| 用掉一次换号机会 | 940 | 换了号码，仍被标记为虚拟号 |
| 联系客服退款后重购 | 904 | 发帖人称 Twilio 显示 Mobile |
| 再买一个号码 | 904 | 发帖人称仍显示 Mobile |

据发帖人回忆，客服没法指定换成非虚拟号，也不保证下一次分到哪种号码，最后同意退款。**拿到第一个 904 的那一步已经是另一笔购买。** 如果你的号码刚好也以 940 开头，别把仅有的换号机会当成切换区号的按钮。

帖子还提到，作者申请时接近零点，当时在网页端能办理。截图没有其他时段的对照，也没有供应商变更公告。靠这份记录判断什么时候容易拿到哪种号，依据不够。至于办理入口，[Saily 号码页](https://saily.com/esim-phone-number/)目前给出的路径是打开 App，选择 Get phone number。

## Twilio 显示 Mobile，为什么还可能收不到短信？

[Twilio 的线路类型查询](https://www.twilio.com/docs/lookup/v2-api/line-type-intelligence)针对一个完整号码，结果可区分移动号码、固定 VoIP 和非固定 VoIP 等类别。查询报告回答的是这个号码在数据库里归到哪一类。换一家平台填入同一串数字，对方是否接受、是否发短信，还得看那家平台的规则。

[Saily 的验证码说明](https://support.saily.com/hc/en-us/articles/27948689277596-Can-I-use-Saily-phone-number-for-OTP-and-2FA)明确提醒，号码使用 VoIP 技术，PayPal、部分银行和金融应用可能拒绝。帮助中心也列出了用户曾在 WhatsApp、Signal 和 Airbnb 等服务上收到验证码的反馈。即便同一个人用同一个号码，也不能拿其中一家收到的短信来判断另一家。

金豆提到注册 PayPal 和 Northwest 需要 +1 号码。截图里看不到这两家发来的验证码、注册完成页或原始查询报告。表里记录的是作者的查询经历，SimDirs 没有拿到完整号码做独立复查。

另有一位在泰国的用户于 2026 年 10 月反馈，用 KBank Visa 支付了 238.09 泰铢，App 显示为一年号码费，在泰版 iPhone 上收到过 PayPal 验证短信。那份记录没有提供区号，也没有后续换设备登录的结果。它能说明一次短信送达，无法回答半年后能否靠同一个号码找回账户。

## 付款前先看证件和两笔费用

使用中国签发的证件时，[Saily 号码实名清单](https://support.saily.com/hc/en-us/articles/29288111980060-What-are-the-types-of-documents-Saily-accepts-for-the-Phone-Numbers-KYC-verification)要求同时提交**护照和身份证**。即使人在国外，判断依据仍是证件签发地。只有护照在手、身份证只存了手机截图的旅客，最好等拿到有效原件再买。购买后要在 App 里完成验证，可能还需要自拍或活体检查。

官网把美国号码订阅和通话短信包分开列。号码每月 US$0.99 起，可选月付、季付或年付，自动续订。通话短信包另列 US$0.99 起。结账时看清本次扣款总额、下次续订日和套餐适用地区。单买旅行流量包不会自动分到美国号码。

接酒店回电也会用掉分钟数。[通话计费说明](https://support.saily.com/hc/en-us/articles/27948683924380-How-do-Saily-phone-number-minutes-and-billing-work)写明，接通后呼入和呼出共用额度，未接通不扣。出发前查一下[支持通话的目的地](https://support.saily.com/hc/en-us/articles/27948695958684-Which-countries-support-Saily-phone-number-calls)。发短信时，[普通 GSM-7 短信](https://support.saily.com/hc/en-us/articles/27948666453404-How-do-SMS-and-MMS-work-with-Saily-phone-number)单条上限为 160 个字符，写中文时一条最多可缩到 70 个字符，长消息可能扣多条额度。图片彩信不受支持。

## 收不到验证码，什么时候值得换号？

先看问题出在哪一步。提交号码时就提示不接受该类型，先问目标平台支持哪些号码。页面显示已发送却一直收不到，可以请熟人发一条普通短信作对照，记下请求时间和错误提示，再联系支持。普通短信到了，至少说明这次普通短信能送达，仍需单独排查验证码。

按 [Saily 换号说明](https://support.saily.com/hc/en-us/articles/27948598334620-What-is-a-Saily-phone-number)，收不到验证码、频繁收到骚扰电话，或号码已被别人注册过，都可以在 App 里申请一次免费换号。

1. 先把旧号绑定的账号逐个列出来，添加备用验证方式，确认不用旧号也能登录。
2. 点首页顶部的 eSIM 选择器，找到对应的 eSIM，点右侧的三个点。
3. 在 Phone number 下选择 Change number，选原因，读完提示再确认，最后点 Done。
4. 回首页顶部查看进度。分配新号最长可能需要 24 小时。旧号在替换前仍可使用，替换完成后无法找回。

如果旧号还绑着收款账户，先完成解绑再点确认。新号可能很快分配下来，不能把这 24 小时当成迁移账户的宽限期。想退款则向客服确认具体订单，[流量套餐退款条件](https://support.saily.com/hc/en-us/articles/16420576170652-What-is-Saily-s-refund-policy)不能直接套在号码订阅上。

只想在旅行期间接电话，可以先看 [Saily 套餐详情](/zh/sims/saily/)。如果号码要用来长期找回账号，建议先读[接码选卡指南](/zh/news/esim-verification-number-guide-2026/)，再对照[中国大陆境内保号卡最全盘点](/zh/news/dito-voxi-club-sim/)里的续期和漫游条件。

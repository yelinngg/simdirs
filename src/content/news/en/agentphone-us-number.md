---
lang: en
title: "AgentPhone US numbers: $3 rent and the SMS code limit"
description: "See what the $5 signup credit covers, why an AgentPhone text may contain a placeholder, and how to keep or release a US number billed every 30 days."
date: 2026-12-21
tags: [US numbers, VoIP, SMS, AgentPhone]
---

One user signed up at [AgentPhone](https://www.agentphone.ai/) by email, entered the six digits sent to their inbox and found an active US +1 number in the dashboard. The first $3 rental charge left $2 of the $5 welcome credit. The user reported no deposit or card on file at that point.

Can that remaining credit get you a login code from another site? **AgentPhone replaces one-time codes with placeholders on accounts that have never made a real payment.** Its [verification guide](https://www.agentphone.ai/use-case/verification-codes) specifically excludes the signup credit. A positive balance and a paid account are two different things here.

## Why one user paid nothing and another added $10

The author of a Xiaohongshu post about getting a US number at no upfront cost described a browser signup. They selected Sign up, entered their name and email, clicked Send code and used the six digits from the email to select Verify and create account. They then chose a US number under Numbers in the dashboard. That route did not require a mobile app.

A different person in the comments reported a payment prompt when trying to read a verification code. They later said they had added **$10**. They did not show a minimum deposit or say whether the earlier code became visible. **That deposit is not evidence of a $10 unlock fee.**

In Billing, look for a successful payment with a receipt, separate from promotional credit. Check the amount offered at checkout before paying. If auto-recharge is on, check both the balance that triggers a charge and the amount the service adds each time.

## Can I use the number to verify Codex?

**Don’t top up solely for Codex verification.** A commenter asked about it but did not report a successful test. [OpenAI’s phone verification guide](https://help.openai.com/en/articles/8983040-what-does-phone-verification-look-like) says a prompt may appear when using Codex in the ChatGPT desktop app or signing in to Codex CLI with a ChatGPT account. You need a supported mobile number you control. VoIP, landline and Google Voice numbers are not supported.

Connecting Codex to an inbox through MCP tools gives it access to messages. That integration says nothing about which numbers OpenAI accepts at sign-in. A +1 prefix alone does not establish how a service classifies a line, and adding credit won’t change that classification.

## Where the messages go

AgentPhone gives software and AI agents a cloud phone number for texts and calls. There is no SIM to insert or eSIM profile to install. Your phone keeps using its existing internet connection. Renting a US number does not give you mobile data for a trip to the US.

The email code at signup confirms access to your email. Later texts addressed to the US number travel separately. An application can read inbound messages or receive them at a webhook, an address that accepts new messages automatically. Before connecting a shared workspace, check who can read messages and where the application stores logs.

## Three different reasons a code may be missing

**The site rejects the number immediately.** Some services decline numbers they classify as VoIP. Paying AgentPhone cannot change the sender's policy. Check which verification methods the site accepts before spending money specifically for that account.

**The site says it sent a text, but there is no message.** Check the country code and final digits against the number in your dashboard. Look for a matching inbound record. A text from a colleague confirms that one sender can reach you, but it tells you little about a particular site's verification service.

**The text arrived with a placeholder.** Check billing for a completed payment. Number rent deducted from promotional credit does not satisfy the payment requirement. AgentPhone recommends adding funds once. A saved card alone is not evidence of a completed payment. Use the number only for accounts you or your business control, subject to the other service's rules.

## A Telegram code and a regular text on the same line

On December 20, 2026, [NodeSeek user guomeiooi](https://www.nodeseek.com/post-1142940-1) described receiving texts from Google Voice but seeing a funding requirement when trying to read a Telegram code. Google Voice was the sender. The post does not demonstrate that the number could register a Google Voice account.

[Reply 5 in a second discussion](https://www.nodeseek.com/post-1142490-1) also described a hidden code and a prompt to add funds. Both reports fit the documented restriction. Neither supplied a successful follow-up after payment on the same service. Paying removes one potential barrier, but the sender still controls acceptance.

For an application you manage, try a harmless test message first. Match the destination and time to the inbox entry. If the dashboard records it but your application gets no event, check the webhook address and application logs. Keep real login codes out of shared debugging channels.

## What a quiet month costs

The [billing documentation](https://docs.agentphone.ai/usage) lists standard US numbers at $3 each every 30 days. Even with no traffic, the $2 left in this example falls $1 short of renewal. That shortfall tells you nothing about the minimum deposit the checkout will accept.

US and Canadian SMS costs $0.02 per segment in either direction. A long message may span several segments. Receiving 50 segments in a billing period adds $1, bringing the total to $4 before any carrier surcharges, assuming no calls or other usage.

Incoming calls also draw down the balance. The [price list](https://www.agentphone.ai/pricing) quotes $0.13 per minute when your software handles the call over a webhook and $0.22 for an AgentPhone-hosted agent. Both are billed by the second. Outbound calls require paid access. The [quickstart](https://docs.agentphone.ai/quickstart) also specifies 10DLC registration and number activation for outbound US local texting. Receiving an ordinary text does not require that registration, but even a brief reply counts as outbound.

## Why one notification can cost two segments

The billing guide gives an example of 161 ordinary GSM-7 letters. A single segment holds 160 such letters, but a multipart message normally allows 153 per part. The example takes two segments, or $0.04 at the standard US rate.

Unicode messages allow 70 UTF-16 code units in one segment and 67 per part in a longer message. Some emoji consume two units. Estimate costs with the full notification text rather than counting lines on screen.

If an outbound message fails after a charge, look for a separate credit in Billing. Only eligible failures qualify for automatic credits. The channel and error code matter. Keep the message ID handy for a billing inquiry.

The [number management guide](https://docs.agentphone.ai/documentation/guides/phone-numbers) also documents an optional `expiresAt` setting that releases the number automatically. Before repurposing a software-provisioned test number as a permanent contact, check for a scheduled release as well as the available credit.

## Keep the number or stop the charges

The user in the opening example saw January 19, 2027 as the next charge date. Check your own dashboard before setting a reminder. A 30-day cycle can shift against the calendar.

The billing guide gives credit-billed numbers a 30-day grace period after an unpaid renewal before release. It does not promise uninterrupted messaging during that period. Keep enough credit for both rent and traffic if you depend on the number.

Before giving up the number, set up another recovery method for important accounts. Save backup codes and try signing in from a second window while the original session stays open. Remove the old number from recovery settings before releasing it under Numbers in AgentPhone. **Deleting the agent alone leaves number charges running. Releasing the number is irreversible.**

If you need a mobile line on your handset, see the [SIM and eSIM verification guide](/news/esim-verification-number-guide-2026/). Check that the plan includes a mobile number and inbound SMS before comparing renewal costs.

Checked December 30, 2026. The signup and deposit reports come from different users. SimDirs did not independently reproduce that signup or test verification on third-party sites.
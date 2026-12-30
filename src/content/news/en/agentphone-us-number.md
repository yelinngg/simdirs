---
lang: en
title: "Can AgentPhone receive SMS codes? US number setup and costs"
description: "See what the $5 credit covers, how to test a US number, why a code may be hidden and what you’ll need to renew the line after 30 days."
date: 2026-12-21
tags: [US numbers, VoIP, SMS, AgentPhone]
---

**AgentPhone can receive ordinary texts, but the signup credit alone won’t let you read one-time codes.** Even after you pay, the sender may reject the number. If you only need it for one account, check which types of numbers that service accepts before spending anything.

[AgentPhone](https://www.agentphone.ai/) provides cloud numbers for software and AI assistants. For example, your application could read a customer’s request to reschedule an appointment and update a calendar. You don’t install a SIM or get a US data plan. For a mobile line on your handset, see the [SIM and eSIM verification guide](/news/esim-verification-number-guide-2026/).

## How far does the $5 credit go?

The [billing guide](https://docs.agentphone.ai/usage) lists a one-time $5 credit. Renting a standard US number costs $3, leaving $2 without an upfront payment. **The rental renews every 30 days. The credit doesn’t.**

| Item | Rate | Billing unit |
| --- | --- | --- |
| Standard US number | $3 | Per number every 30 days |
| US and Canadian texts | $0.02 | Per segment, incoming or outgoing |
| Calls handled by your software | $0.13/min | Per second |
| AgentPhone-hosted voice agent | $0.22/min | Per second |

Suppose you receive 50 segments and make no calls or other transactions. That’s $1 for texts and $3 for rent. You have $1 left and need another $2 for the next rental. This example excludes possible carrier surcharges. The shortfall is not a minimum deposit. See the [price list](https://www.agentphone.ai/pricing) for voice rates.

A single message in your inbox can cost two segments. For instance, 161 ordinary GSM-7 letters cost $0.04. A Unicode text can hold 70 UTF-16 code units, dropping to 67 per part in a longer message. Some emoji take two units.

## How to set up a number and test the inbox

The author of a Xiaohongshu post about getting a US number with no upfront payment described the following browser signup. You don’t need a mobile app for this route.

1. Select **Sign up**, enter your name and email and click **Send code**.
2. Enter the six digits from your email and select **Verify and create account**. This confirms access to your email, not SMS delivery to a US number.
3. Choose a US number under **Dashboard → Numbers**. Check the rental period and price before confirming, then note your balance and next billing date.
4. Send a harmless test text from your own phone. Check the number’s inbox first. If the message is there but your application didn’t receive a notification, check the webhook address and application logs.

**Can you reply right away?** The [quickstart](https://docs.agentphone.ai/quickstart) explains that outbound US local texting requires 10DLC registration and number activation. Replies count as outbound texts. Outbound calls require paid access. If a text fails after a charge, look for a separate credit in Billing using the message ID. Only eligible failures receive automatic credits.

## Why isn’t the verification code visible?

### The website rejects the number immediately

Check whether the sender requires a mobile line. A +1 prefix doesn’t distinguish a mobile number from a VoIP line. Paying AgentPhone won’t change the sender’s eligibility rules.

One commenter asked about Codex. [OpenAI’s phone verification guide](https://help.openai.com/en/articles/8983040-what-does-phone-verification-look-like) excludes VoIP, landline and Google Voice numbers when phone verification is required. Giving Codex CLI access to an inbox through MCP tools doesn’t establish that the number will work at sign-in. **Don’t top up solely for Codex verification.**

### The website says it sent a text, but the inbox is empty

Check the country code, last few digits and time of the request. Send an ordinary test text. If only that message arrives, ask the sender whether it supports your number. A missing message alone isn’t evidence that your balance is too low.

### The text arrived with a placeholder instead of digits

[AgentPhone’s verification guide](https://www.agentphone.ai/use-case/verification-codes) says it replaces one-time codes with placeholders until the account has made a real payment. Rental charges deducted from promotional credit don’t count. Check **Billing** for a successful payment rather than relying on the balance.

A different person in the Xiaohongshu comments reported a payment prompt and later said they added **$10**. They didn’t say whether the earlier code became visible or show that $10 was a minimum. Check the amount offered at checkout and whether automatic top-ups are enabled.

[A NodeSeek user](https://www.nodeseek.com/post-1142940-1) received an ordinary message sent from Google Voice but encountered a payment prompt for a Telegram code on the same line. [Another commenter](https://www.nodeseek.com/post-1142490-1) reported a similar prompt. Neither documented successful verification after paying.

## Renewing or releasing your number

**To keep the line**, set a reminder using the next charge date in Numbers and allow $3 plus expected usage. A 30-day cycle can shift against the calendar. If you provisioned the number through software, check for an [automatic release date](https://docs.agentphone.ai/documentation/guides/phone-numbers) in `expiresAt` as well.

**If renewal fails**, credit-billed numbers have a 30-day grace period before release. The billing guide doesn’t promise uninterrupted SMS service during that period.

**To stop paying**, change any account recovery methods first. Stay signed in while you test the replacement in another window. Then release the number under Numbers. Deleting the AI assistant alone won’t stop rental charges. Releasing the number is irreversible.

Checked December 30, 2026. Signup and message delivery reports come from users. The cost example uses published rates. SimDirs did not independently test third-party verification.

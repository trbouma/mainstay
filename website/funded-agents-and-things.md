---
title: Funded Agents, Funded Things, Credit Keys and Prepaid Intelligence
description: Learn who holds a prepaid allowance, how a Credit Key carries value and what happens to the change after an AI purchase.
---

# Funded Agents, Funded Things, Credit Keys and Prepaid Intelligence

**An autonomous system can possess purchasing power without possessing authority over its funder’s account.**

Give a research assistant ten credits and it can buy translations. Give
a pocket display the same credits and it can buy answers. In either case,
the provider must accept those credits. You decide whether to send more.

## Four terms for one purchase

A **Funded Agent** or **Funded Thing** can carry its allowance in a
**Credit Key**. Buying AI services from that allowance is what we call
**Prepaid Intelligence**.

| Term | Meaning in Mainstay | Example |
| --- | --- | --- |
| **Funded Agents** | Software that holds and spends a finite allocation of value. | A research assistant buys one translation at a time from providers that accept its credits. |
| **Funded Things** | Physical devices that hold and spend a finite allocation of value. | A pocket display buys a trivia fact and saves the change for its next request. |
| **Credit Keys** | Bearer tokens that carry spendable value. Anyone holding one can spend it where those credits are accepted. | A coding assistant presents a ten-credit token and receives a new one worth nine credits after a one-credit purchase. |
| **Prepaid Intelligence** | A way to buy AI services from an allowance funded in advance and replenished as needed. | A family buys a question box with its first 100 credits included and decides when to top it up. |

These terms can overlap. A question box is a Funded Thing. Selling it
with an allowance for answers is an example of Prepaid Intelligence.
A Funded Agent could buy the same answers. Both could also spend their
funds on other services, such as storage, wherever the credits are accepted.

## What is a Credit Key?

**An API Key grants access. A Credit Key carries value.**

An API Key lets software make requests under an account or project.
The provider tracks usage against that account, which may itself be prepaid.
The software usually keeps using the same key.

In Clear402, a Credit Key is a Cashu token. When Goose paid for its
[first answer while building Memory Match](prepaid-intelligence-in-action.md#what-did-three-credits-buy),
it handed over a Credit Key worth ten Inference Credits. Clear402 charged
one and returned a new Credit Key worth nine. Goose saved the change
for the next call. The original key was spent.

An **Inference Credit** measures purchasing power. An **inference token**
is a piece of text a model reads or writes. A provider can charge a fixed
price per answer or set different rates for uncached input, cached input
and output. The rate sheet tells you how much work the credits can buy.

Goose can pay Clear402 with a Credit Key while Clear402 uses its own
API Key to reach an upstream provider. Keep Credit Keys out of prompts
and logs. A copy can be spent by whoever gets to it first.

[Compare an API Key and a Credit Key in Clear402 025](https://trbouma.github.io/clear402/milestone-025/)

[Why one Credit Key has two spellings](copying-a-credit-key.md)

## Who controls the next payment?

With **delegated spending**, you give an assistant permission to charge
your account. You can cap that permission at ten credits and revoke it
before the next charge.

With **funded spending**, you transfer ten credits. If the assistant
spends six, it still holds four. You can decline to send more, but you
generally cannot recall a bearer token you already handed over.

Both models can enforce a budget. The allowance bounds your exposure only
if the recipient has no automatic refill or other access to your funds.
Provider restrictions and approval rules can still be useful. The token
alone cannot ensure that an assistant makes a good purchase.

## What the ecosystem has demonstrated

[Prepaid Intelligence in Action](prepaid-intelligence-in-action.md) follows
three live trials, from a kitchen display buying news to a coding assistant
building a playable game.

### Funded Agents

In [Clear402’s two-credit trial](https://trbouma.github.io/clear402/milestone-006/),
software paid for one answer, refreshed the change with Clear Brazil and
used the replacement token to buy another answer. The agent could keep
and present a token without running a wallet application.

[Read Clear402 004 · Funded Agents and Pay-Per-Use Services](https://trbouma.github.io/clear402/milestone-004/)

### Funded Things

**A device can possess purchasing power simply by holding a token.**

A person used [OakGate](product-family.md#oakgate) to send Inference
Credits over Bluetooth to a small ESP32 display. The phone could leave.
[SmartThing](product-family.md#smartthing) checked the price over Wi-Fi,
paid Clear402 for an answer and kept the change. The owner could top it
up again from a nearby phone.

[Clear](product-family.md#clear) issues and validates the credits.
Clear402 sets the price, decides which credits it accepts and manages
access to the model. The display needs a connection to the service.
It has no model-provider API key of its own.

What if the display gives a credit back to a visitor?
[Follow the credit into OakGate](complexity-and-privacy.md) to see what
the mint can learn at each step.

[Read SmartThing 001 · Funded Things](https://smartthing.safebox.dev/milestone-001/)

## What happens when an agent runs out of credits?

In the [Taskwell simulation](https://trbouma.github.io/taskwell/), a
volunteer asks an agent to compare two community garden proposals.
The agent spends one credit summarizing each proposal. With both
summaries in hand and no credits left, the volunteer can stop or
add one more credit for the comparison.

[Taskwell](product-family.md#taskwell) would keep track of the work.
[Clear402](product-family.md#clear402) handles the individual purchases.
If a connection drops during payment, the proposed harness checks the
original purchase before spending again. The simulation uses no real funds.

[Explore the Taskwell walkthrough](https://trbouma.github.io/taskwell/funded-task/)

## Prepaid Intelligence at the shop

Imagine a question box with **100 credits included** printed on the
package. At one credit per answer, those credits buy 100 answers. If
the price changes, so does the number of answers the balance can buy.
A manufacturer promising 100 answers would need to honour that quantity.

The manufacturer can include the initial allowance in the sale price.
When the balance falls below the next quoted price, purchases pause.
The family can add more credits or leave the box as it is, without a
recurring charge.

SmartThing has demonstrated purchases, change and top-ups. Selling a
device with its first allowance included is a proposed retail application.

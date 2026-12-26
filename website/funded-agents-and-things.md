---
title: Funded Agents, Funded Things and Prepaid Intelligence
description: How software and devices can pay for AI services from an allowance while the person funding them keeps control of their account.
---

# Funded Agents, Funded Things and Prepaid Intelligence

**An autonomous system can possess purchasing power without possessing authority over its funder’s account.**

Give a research assistant ten credits and it can buy translations. Give
a pocket display the same credits and it can buy answers. In either case,
the provider must accept those credits. You decide whether to send more.

## Three terms, two questions

The first two terms tell us **who holds the funds**. The third tells us
**how someone buys an AI service**.

| Term | Meaning in Mainstay | Example |
| --- | --- | --- |
| **Funded Agents** | Software that holds and spends a finite allocation of value. | A research assistant buys one translation at a time from providers that accept its credits. |
| **Funded Things** | Physical devices that hold and spend a finite allocation of value. | A pocket display buys a trivia fact and saves the change for its next request. |
| **Prepaid Intelligence** | A way to buy AI services from an allowance funded in advance and replenished as needed. | A family buys a question box with its first 100 credits included and decides when to top it up. |

These terms can overlap. A question box is a Funded Thing. Selling it
with an allowance for answers is an example of Prepaid Intelligence.
A Funded Agent could buy the same answers. Both could also spend their
funds on other services, such as storage, wherever the credits are accepted.

## Who controls the next payment?

With **delegated spending**, you give an assistant permission to charge
your account. You can cap that permission at ten credits and revoke it
before the next charge.

With **funded spending**, you transfer ten credits. If the assistant
spends six, it still holds four. You can decline to send more, but you
generally cannot recall a bearer token you already handed over. Anyone
who obtains a copy could spend the remaining credits first.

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

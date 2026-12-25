---
title: Acorn Connect
description: See how a QR code from OakGate could let Taskwell save a report in your Acorn while you keep control of which records it can use.
---

# Acorn Connect

**What if you could bring your work with you as easily as you bring your wallet?**

Imagine you used [Taskwell](product-family.md#taskwell) to plan a community
barbecue. The report includes the shopping list, volunteer schedule and
rain plan. The next morning you arrive at the community centre with your
phone. The plan is on your laptop at home.

With **Acorn Connect**, you could open Taskwell on another device and
retrieve the report from the Acorn you already use with OakGate.

!!! note "A proposed feature"
    Taskwell is the first application planned for Acorn Connect. You can
    [sign in and try the Taskwell simulation](https://taskwell.safebox.dev/)
    today. QR pairing and saving reports to your Acorn are still in design.

## One scan, then your approval

An Acorn is a wallet that can also hold encrypted records. You could give
an application permission to use a small part of that collection.

1. **Show a QR code in OakGate.** Open your wallet and choose **Acorn Connect**.
   The code is a temporary invitation. It cannot open your records on its own.
2. **Scan it in Taskwell.** Sign in on your laptop and choose **Connect my Acorn**.
   Check that both screens show the same short code.
3. **Decide in OakGate.** Check the Taskwell address, the account, the
   requested permissions and when they expire. Approve only if they match
   what you intended.
4. **Save your plan.** Choose the finished report and wait for confirmation.
   When you sign in to Taskwell again, you can reopen it while the connection
   remains active.

## What would Taskwell see?

Here is the permission request for the first example.

| Permission | Your decision |
| --- | --- |
| Remember your Taskwell language and report format | Allow |
| Find, open and save completed Taskwell reports | Allow |
| Read personal documents or another app's records | No access |
| See wallet balances, spend credits or copy wallet keys | No access |

Taskwell and OakGate can read the reports they handle. Opening a saved
shopping list would cost no inference credits. If you later asked an AI
model to revise the list for twice as many guests, you would review what
gets sent and approve the cost separately.

## What if you change your mind?

**Sign out** when you finish on a borrowed computer. Your reports stay in
your Acorn. **Revoke access** in OakGate when you want Taskwell to stop
using them. You can do this even if you cannot get back into Taskwell.
Revocation blocks future access. It cannot recall copies already exported
or information you previously sent to a model.

The same approach could work for other applications. A gardening app
could remember planting dates in its own collection without seeing the
volunteer schedule or gaining access to your funds.

[Meet the Mainstay family](product-family.md) ·
[How a funded agent spends](funded-agents-and-things.md) ·
[Read the architectural specification](https://github.com/trbouma/mainstay/blob/main/docs/ACORN-CONNECT.md)

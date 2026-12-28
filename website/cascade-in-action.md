---
title: Cascade in action
description: How a tap that failed during OakGate’s gift card pilot led to two-way payments and a new way to think about the card.
---

<img class="cascade-mark" src="../assets/cascade-logo.svg" alt="">

# Cascade in action

Two everyday gestures took us back to earlier phases of Cascade. This
page follows a tap on a gift card. [The Credit Key that wouldn’t copy](copying-a-credit-key.md)
follows a long press in a messaging app.

**What happens if we tap the card the other way around?**

In the OakGate pilot, someone carrying a gift card could tap it against
a shop’s phone to pay. Then we opened **Send** on a wallet phone and
tapped the same card to put money back on it.

The phone said it wasn’t an OakGate payment card.

We could have stopped at improving the error message. Instead, we asked
why a card that could spend money couldn’t also receive it.

## What a pilot brings into focus

In [Cascade](development-methodology.md), a pilot concentrates on
**Scalability** and **Usability**. Can we operate this reliably as more
people use it? Can they understand what happened and decide what to do
next? Working with real cards and phones also puts people in a position
to try something nobody thought to include in the test plan.

That unexpected tap took us back to **Possibility**. If a friend could
add funds, the person carrying the card could receive help as well as
pay for groceries, all without needing a phone or an account.

**Feasibility** gave us a concrete test. Could we interrupt a payment
after the credit issuer processed it, recover it and credit the card
exactly once? We did that in an isolated trial. In the Android pilot,
we then confirmed that the same physical card could receive and spend
both Cash and ImagineIF community credits.

## Back to the pilot

The next surprise came when we tried to add 100 sats to a card holding
83. The pilot capped the total balance at 100 sats. The wallet told us
it couldn’t add the amount, leaving us to work out why.

That one attempt gave us two different questions to pursue.

- **Usability.** Could the wallet explain the limit and help the sender
  choose an amount that fits? Raising the limit let us complete the
  payment, but the next person could still hit the same confusing message.
- **Scalability.** If thousands of cards can receive funds, how many
  interrupted payments can the service reconcile on its own? How many
  will need a person to investigate? The pilot gave us a recovery
  procedure. Measuring that workload is still ahead of us.

## Different projects, different phases

While we explored what else an OakGate card could do, our focus in
Grove and Spurline was **reliability**. That’s part of **Scalability**
in Cascade. Can the services people already depend on keep doing their
jobs as demand grows?

A Clear withdrawal gave us a way to test that question. The mint swapped
the proofs in 36 milliseconds, yet the wallet took almost six seconds to
issue one Mint Note. [Follow the delay through Acorn and Spurline](wallet-reliability.md)
and see what we observed in OakGate.

Spurline summarizes relay activity hourly so visitors can see the latest
figures without asking the relay to count events on every page view.
We borrowed that approach for Grove. Its hourly summaries show how many
objects it stores and how much space they occupy.

Then OakGate gave us a new question for Grove. Could OakGate authorize
uploads for its wallets without asking Grove to maintain a list of every
wallet holder? That [sponsored storage proposal](https://github.com/trbouma/grove/blob/main/docs/specs/SPONSORED-STORAGE-AND-DELEGATED-UPLOAD-AUTHORIZATION.md)
takes us back to **Possibility**. The **Feasibility** test is whether
Grove can accept an authorized upload and reject one that exceeds the
sponsor’s limits while continuing to serve existing users.

## The next possibility

Two-way payments brought back a childhood memory of carrying a UNICEF
collection box on Halloween. Could a volunteer collect donations with
a tap while only the charity could withdraw them?

That question helped us see a gift as one kind of **Allocation Card**.
A gift lets the holder spend. A collection card would need to prevent
that. A revocable allocation raises another feasibility question. If
the giver cancels just as the holder moves the balance into a personal
wallet, can the system guarantee that only one of them receives it?

Both ideas are proposals. We can explore them while continuing to
improve the gift people already use. **A pilot can be testing one
idea at scale, refining another and discovering a third.**

[Read the OakGate pilot results](https://github.com/trbouma/oakgate/blob/main/docs/074-two-way-allocation-cards.md) · [Follow the work across three projects](ecosystem-development-model.md)

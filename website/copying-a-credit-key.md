---
title: The Credit Key that wouldn’t copy
description: How a snag selecting text in Signal led to a new way to share credits across Mainstay and a proposal for the Cashu community.
---

<img class="cascade-mark" src="../assets/cascade-logo.svg" alt="">

# The Credit Key that wouldn’t copy

**We could send money through a message. The hard part was selecting it.**

A [Credit Key](funded-agents-and-things.md#what-is-a-credit-key) is a piece
of text that carries spendable value. Copy it from a wallet, send it to
someone, and they can paste it into a compatible app. That was the idea.

Then we tried it in Signal. A long press could select just part of the
key. A hyphen in the middle was enough to mark the end of a word.
On a phone, dragging a selection handle to the end of a long string is
fiddly. Miss one character and the recipient can’t use the key.

A **Copy** button helped inside our own apps. Once the key landed in
someone else’s messaging app, our button was gone.

## A usability problem opened up a possibility

Could we make the whole key behave like one word?

We tried writing the same key using only letters and digits. The format,
called **Bech32m**, includes a checksum that helps a receiving app spot
copying errors. It makes the text about a fifth longer for large keys.
We traded a shorter string for one that’s easier to select.

That small decision reached every product that handed a key to a person.
A wallet could offer the new spelling only if the app at the other end
could read it. And if a payment stalled, the app had to recognize the
same money whichever spelling the user pasted next.

## How the change travelled

| Product | What changed |
| --- | --- |
| **Safebox-Acorn** | Gave wallets a way to switch between the two spellings and recover the original text exactly. |
| **OakGate** | Made the new spelling the default when copying Clear credits. People can still choose the original format for another wallet. |
| **Clear** | Both deployed mints learned to read either spelling and return the requested format for supported operations. |
| **Clear402** | Recognizes the same payment across formats, including when someone retries a request or recovers change. |
| **Taskwell** | Lets people paste either format and switch formats when taking credits back, including in Test Drive. |
| **Goose** | Lets a coding agent return its remaining allowance as a single Credit Key on the Mac clipboard. |

**SmartThing could stay as it was.** A Bluetooth transfer from OakGate to
a device has no text for anyone to select. The two ends of that connection
still use the original format. The distinction gave us a practical rule
for future changes. Ask who has to handle the key at each step.

## The test that brought the money home

We gave Goose **100,000 Inference Credits** from OakGate. It built a
personal homepage called *The Curious Corner* in two paid calls through
Clear402. The first cost 10,000 credits and the second cost 1,200.

What could we do with the other **88,800**?

Goose set those credits aside and copied one Bech32m Credit Key to the
Mac clipboard. In OakGate, we chose **Scan → Paste from clipboard**,
checked the amount and accepted it. Clear Brazil exchanged the credits.
Two seconds later, OakGate recorded the full amount.

| Where the allowance went | Inference Credits |
| --- | ---: |
| Spent on the homepage | 11,200 |
| Returned to OakGate | 88,800 |
| Left in Goose after cash-out | 0 |

If the clipboard had been cleared before redemption, Goose could have
copied the same key again. While the cash-out was pending, Goose couldn’t
spend it. That protection mattered more than the convenience of copying.

!!! warning "Two spellings, one balance"
    Anyone with either copy can try to spend the credits. A checksum helps
    catch mistakes. It doesn’t make a message private. Only confirm a
    cash-out in Goose after the receiving wallet confirms redemption.

## What Cascade taught us

[Cascade](development-methodology.md) gives us a way to follow a discovery
back through decisions we thought we had settled.

- **Usability** uncovered the problem in an app we didn’t control.
- **Possibility** gave us a different question. Could the key itself be easier to handle wherever it travelled?
- **Feasibility** meant getting two independently written implementations to reproduce the exact same key, then returning real credits to a wallet.
- **Scalability** raised a compatibility question. Could we roll this out across wallets, mints, services and devices without requiring everyone to upgrade together?

That brings us back to **Usability**. The next test is to hand someone
a key in a message and watch them select, paste and redeem it without
coaching. We’ve verified the transfer. We still need to measure how often
people can complete it on the first try across phones and messaging apps.

The lasting change was a distinction we can now make throughout Mainstay.
**How people copy a Credit Key can evolve independently of how the money
is spent.** We’ve [proposed the encoding to the Cashu community](https://github.com/cashubtc/nuts/pull/516)
as an optional extension to its existing token specification.

[See the interoperability checks](https://github.com/trbouma/mainstay/blob/main/docs/CREDIT-KEY-INTEROPERABILITY.md) ·
[Read the OakGate card example](cascade-in-action.md) ·
[Explore payment transport and settlement](payment-transport-and-settlement.md)

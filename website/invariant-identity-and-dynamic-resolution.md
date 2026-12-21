---
title: Invariant Identity and Dynamic Resolution
description: How OakGate finds a wallet by its public key and how Clear credits could survive a change of mint address.
---

# Invariant Identity and Dynamic Resolution

If a friend changes their email address, you update their contact card.
You still know who they are. But if a stranger sends you a new address
and asks you to send money there, how do you know it belongs to your friend?

Mainstay separates two questions.

- **Which wallet or credit do I mean?** Keep a stable identifier. That is
  *invariant identity*.
- **Where can I reach it today?** Look up the current route and check
  that it belongs to the intended destination. That is *dynamic resolution*.

| What you want to reach | What stays the same | What can change |
| --- | --- | --- |
| A friend’s wallet | Its public key, called an npub | Where it receives payments |
| The mint behind a Clear credit | The credit’s identifier and issuing keys | The mint’s web address |

## OakGate found a wallet using its public key

**What worked in a live test.** An OakGate user sent Cash and Clear Brazil
credits to a standalone Acorn wallet. The recipient had no OakGate account
or registered payment address. The sender entered just the wallet’s npub.

How did OakGate know where to send the payment? When the Acorn wallet
was created, it signed a short list of places where it could receive
payments. OakGate found that list on Spurline, a service that passes
along encrypted messages. It checked the signature against the npub
and confirmed that the delivery address was one it allowed.

The standalone wallet accepted both payments and sent some of each back
using the OakGate user’s usual payment address. The two wallets could
pay each other even though they used different ways to find each other.

**What remains open.** Spurline happened to be both the place OakGate
looked and the place Acorn received payments. An npub by itself gives
no directions. If the wallets start in different places, the recipient
can tell the sender where to look. Publishing the signed list in more
places could make discovery easier, but it would also make the link
between a wallet and its inbox more widely visible.

[Follow the live round trip](https://trbouma.github.io/oakgate/standalone-acorn-payments/)
or read [OakGate’s discovery proposal](https://github.com/trbouma/oakgate/blob/main/docs/079-npub-inbox-discovery.md).

## What if a Clear mint loses its domain name?

**A proposed recovery scenario.** Imagine you have 20 community food
credits. At the grocery store, your wallet cannot reach the mint, the
service that issues the credits and checks whether they have already
been spent. The domain registrar has suspended its web address.

Your wallet still holds the 20 credits. The shop may have to wait for
confirmation before it can accept them. How could service resume?

1. **The operator brings the same mint online at a new address.** It
   keeps the original issuing keys and the records of which credits
   were issued and which have already been spent.
2. **The mint signs an update.** The wallet could find the new address
   through a separate channel that still works while the old domain is down.
3. **The wallet checks the update.** It would verify the signature against
   the mint’s trusted identity and check that the new location serves
   the original issuing keys before presenting the credits.

The mint’s set of issuing keys, called a **keyset**, determines the
identifier for this Clear unit (CMU). A different keyset would create
a different unit. With the original keyset and records intact, the same 20 credits
could pay for the groceries without any exchange or reissue.

Automatic discovery of a replacement mint address is still a proposal.
Until the wallet can verify a route, it should keep the credits and
explain why the payment cannot be confirmed.

## What this means for continuity

A stable identifier gives you a way to recognize the right destination
when a route changes. It cannot bring a service back online or recover
missing records. That is why the Clear example needs both a verified
new address and a mint that remembers what has already been spent.

[Explore continuity in Mainstay](continuity.md) ·
[Read the technical specification](https://github.com/trbouma/mainstay/blob/main/docs/INVARIANT-IDENTITY-AND-DYNAMIC-RESOLUTION.md)

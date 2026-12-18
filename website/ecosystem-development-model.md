---
title: Ecosystem Development Model
description: How OakGate, Safebox Acorn and Clear evolved together to support a gift card that can recover from an interrupted transfer.
---

# Ecosystem Development Model

A wallet holder wants to put 10 sats and one community credit on a card
and give it to someone who has no account. The recipient should be able
to tap at a shop. That sounds like a feature for OakGate, the app the
giver uses. Then a transfer stalls.

**The Cash arrived. The credit issuer processed the exchange, but its
reply never reached the wallet. Can the giver finish the gift without
paying twice?**

That question explains how we develop the [Mainstay product family](product-family.md).
We start with an experience someone needs, identify which project can
answer each part of the question, and work in that repository until we
can demonstrate the answer. Then we bring the pieces back together and
test the original experience.

The [Cascade Development Methodology](development-methodology.md) follows four
cascading, iterative phases — **Possibility, Feasibility, Scalability
and Usability**. The path below shows how one feasibility question took
us across three repositories. A discovery in any of them can send us
back to an earlier phase.

[![OakGate defines the gift, Acorn tracks transfers, Clear restores lost signatures, Acorn resumes the transfer and OakGate tests checkout. Mainstay can coordinate deployment.](assets/gift-card-development.svg)](assets/gift-card-development.svg)

*Follow the numbered steps to see how the work moved between repositories. [Open the full-size diagram](assets/gift-card-development.svg).*

## Where the work belongs

| Question | Project | What it contributes |
| --- | --- | --- |
| What did the giver approve, and when can the card be used? | [OakGate](https://trbouma.github.io/oakgate/) | Sign-in, managed custody, card verification, amounts, spending limits and the gift’s deadline. |
| Which wallet operation was interrupted, and can it resume safely? | [Safebox Acorn](https://trbouma.github.io/safebox-acorn/) | Wallet keys, transfers, an encrypted journal of work in progress and methods to check or resume the original operation. |
| Did the credit mint process the exchange? | [Clear](https://trbouma.github.io/clear/) | The issuer’s record of the exchange, the original signatures needed for recovery and the current state of the credits. |
| Which services are available to this installation? | [Mainstay](product-vision.md) | Deployment and service configuration where Mainstay coordinates an installation. The same wallet operations can also run independently. |

Clear answers for its own community credits. A Cash wallet asks the
corresponding Cashu mint about sats. Acorn is a library that applications
use directly. A standalone OakGate installation can use these capabilities
without routing payments through Mainstay.

## Follow the gift across three repositories

### 1. OakGate defines the promise

Pairing an ordinary card gives someone a way to access an existing wallet.
Giving away that card would expose the giver’s balance. For a gift,
OakGate prepares a separate Acorn that can exist before the recipient
signs in. The Android wallet writes a credential to the card, then reads
it back. At this point the gift holds no funds.

The giver reviews the amounts, fees and lifetime. OakGate needs to move
only the approved amounts, leave the giver’s change alone and keep the
card inactive until **both** transfers are confirmed.

### 2. Acorn turns the requirement into reusable wallet operations

A gift needs two different ways to move value. **Partial funding** sends
a chosen amount while retaining change. A **sweep** moves the remaining
spendable balance of an asset, accounting for fees. The latter is useful
when closing a temporary wallet.

Acorn gives each recoverable transfer a stable identifier and records its
progress in an encrypted journal. Its public API lets an application
check what happened after a restart. Another wallet application could
use the same operations without adopting OakGate’s gift deadlines or
card screens.

### 3. Clear supplies the missing evidence

In the interrupted exchange, the Clear mint has already accepted the old
credits and signed their replacements. Only the mint can return those
original signatures. Clear added support for restoring them. Acorn can
then check which proofs are still spendable and continue the original
transfer without repeating the exchange.

A mint’s successful exchange is only one step. Acorn still needs evidence
that the receiving wallet accepted the transfer. If the evidence is
incomplete, OakGate keeps the gift pending.

### 4. OakGate puts the answer back in the giver’s hands

When the giver resumes, OakGate checks the original approval and asks
Acorn about each transfer. The confirmed Cash stays put. The credit
transfer resumes under its original identifier. Once both amounts are
confirmed, OakGate can activate the gift and start its term.

At checkout the cashier creates the usual payment request. A tap lets the
gift Acorn pay the **same Lightning invoice or Clear request** shown on
the terminal. The merchant waits for the usual receipt. An uncertain
purchase stays on hold while OakGate checks the evidence. Tapping again
cannot authorize another card debit on that receipt.

## What the tests established

| Scope | Evidence at the December 2026 milestone |
| --- | --- |
| Wallet and mint | In separate live Cash and Clear tests, the client deliberately discarded a successful swap reply. A fresh process recovered the original signatures and completed the return sweep without repeating the swap. |
| Application integration | Isolated OakGate trials used synthetic funds to exercise partial funding, mixed gifts, interrupted payments and repeat taps against the original checkout request. |
| Physical pilot | The Android wallet wrote and verified unfunded cards. Gift funding and POS gift payments remained disabled on the pilot service. A funded card purchase on a physical terminal was still outstanding. |

The distinction matters. A successful sweep establishes that a wallet
can move the remaining value. OakGate must still decide **who is entitled
to receive it**. Redemption into a personal wallet, automatic returns at
expiry and retirement of empty gifts remained planned workflows at this
milestone.

In the next stage, the same physical card received and spent both Cash
and ImagineIF credits. [Cascade in action](cascade-in-action.md) follows
the unexpected tap that led to two-way payments.

## Apply the model to the next feature

1. **Describe the decision.** What should a person be able to do, and what could go wrong halfway through?
2. **Choose the owner.** Which component can establish each fact? Would another wallet benefit from the same operation?
3. **Agree on the evidence.** Define what the caller supplies, what proves success and what remains uncertain after a timeout.
4. **Test the component independently.** Reproduce the failure, restart and show that recovery preserves the original operation.
5. **Integrate through a public interface.** Pin the tested dependency, exercise existing workflows and keep new behavior separately controllable.
6. **Return to the person.** Demonstrate the original task on the intended devices and record what is still unverified.

The process can start in any repository. Once Acorn can recover a sweep,
for example, an application developer can explore closing a temporary
wallet without first designing a new transfer protocol. A proposal to
send unused concert credits to a charity starts with a different question.
Who chose the beneficiary, and what did the attendee agree to? That
decision belongs in the campaign terms. The mint still answers the same
questions about the credits.

## Further reading

- [Mainstay’s engineering note on responsibility boundaries and iteration](https://github.com/trbouma/mainstay/blob/main/docs/ECOSYSTEM-RESPONSIBILITY-BOUNDARIES-AND-ITERATION.md)
- [Acorn’s live Cash and Clear recovery results](https://github.com/trbouma/safebox-acorn/blob/main/docs/OUTBOUND-SWEEPS.md#live-cash-and-clear-recovery-results)
- [OakGate milestone 071 · Gift cards and the management of bearer wallets](https://github.com/trbouma/oakgate/blob/main/docs/071-gift-card-milestone.md)
- [The concert that gives back](https://trbouma.github.io/oakgate/user-experiences/concert/)

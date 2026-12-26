---
title: Payment Transport Is Independent of Payment Settlement
description: See how a QR scan, a Bluetooth connection and an NFC tap start payments, and how a seller knows the payment arrived.
---

# Payment Transport Is Independent of Payment Settlement

The camera on our phone struggled to read a QR code on a 1.8-inch
screen. We switched to Bluetooth. **The phone read the same request,
and the price was still one credit.**

That small change illustrates a useful distinction. *Transport* is how
the devices exchange information. *Settlement* is how the seller knows
the payment went through. Between those two steps, someone or something
with permission must authorize the spending.

## Three ways to start a payment

### Scan a QR code

A visitor wants to pay for the next news briefing on a shared display.
They scan the code with OakGate, check the price and approve one credit.
The display collects the credit through Clear402. In our
[CrowPanel test](https://smartthing.safebox.dev/milestone-005/), its
balance went from **62 to 63** and stayed there after a restart.

### Find the terminal over Bluetooth

On the smaller Waveshare screen, the customer can leave the camera
closed. They choose **Scan via Bluetooth** in OakGate, compare the code
on the phone with the one on the terminal and approve the request.

The terminal uses Wi-Fi to collect the credit directly from Clear Brazil,
the service that issues it. In our
[Bluetooth test](https://smartthing.safebox.dev/milestone-006/), the
terminal saved **one credit**. The QR code on its screen was another way
to read that same request. The customer only had to pay once.

### Tap an NFC card

At an OakGate checkout, someone without a phone can tap an Allocation
Card. The tap lets the terminal present the card’s credential. The wallet
behind the card pays the shop. In the
[card pilot](https://github.com/trbouma/oakgate/blob/main/docs/074-two-way-allocation-cards.md),
the same card paid **15 satoshis** through Lightning on one purchase
and **one ImagineIF credit** through Clear on another.

## When should the seller hand over the goods?

A successful scan or tap tells you the reader picked something up.
**Wait for the seller’s own payment confirmation.** If the connection
drops after approval, check the original sale before asking anyone to
pay again. Even when two devices can talk to each other nearby, the
payment may still need an internet connection.

That leaves room to choose what works at the counter. A large display
can show a QR code. A tiny screen can offer Bluetooth. A person without
a phone can use a card. The merchant can decide which payments to accept
and how to verify them independently of that choice.

[Read the architectural principle](https://github.com/trbouma/mainstay/blob/main/docs/PAYMENT-TRANSPORT-AND-SETTLEMENT.md) ·
[How a device holds credits](funded-agents-and-things.md#funded-things) ·
[Who can see a payment?](complexity-and-privacy.md)

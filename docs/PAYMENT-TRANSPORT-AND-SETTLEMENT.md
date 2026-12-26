# Payment Transport Is Independent of Payment Settlement

**Mainstay architectural principle**

> Choose how participants exchange payment information for the setting.
> Decide whether value has moved using the rules and evidence of the payment system.

A practical test is to replace the camera with a Bluetooth reader. If the
same request reaches the same wallet, the amount, recipient, authorization
requirements and evidence of payment should stay the same. The receiver
should still be able to recover the transaction if either device loses power.

## Three decisions in a payment

| Decision | Question | Example |
| --- | --- | --- |
| Transport | What information crosses the gap between devices, and how? | A QR code carries a request. A Bluetooth read supplies enough information to reconstruct it. An NFC tap presents a credential. |
| Authorization | Who may spend which funds, under what conditions? | A payer approves a reviewed request in OakGate, or a wallet enforces the terms of a presented card. |
| Settlement | What evidence lets the recipient count the payment as received? | The merchant verifies the original invoice or Clear request. A terminal collecting a token also needs to recover and store that receipt. |

Here, settlement concerns the particular payment. A treasurer’s later
redemption of credits for goods, services or money is a separate agreement.
The choice of transport says nothing about which credits a merchant accepts.

## Evidence from the pilots

### One request, two readers

The [Waveshare point of sale](https://smartthing.safebox.dev/milestone-006/)
obtains a five-minute quote for one Inference Credit from Clear Brazil.
The QR contains the public request. Bluetooth Low Energy supplies a
20-byte quote reference and expiry. OakGate Wallet 0.10 uses the agreed
Clear Brazil profile to reconstruct the same request. The payer compares
the eight-character codes, then reviews and approves the payment.

A camera scan and a Bluetooth read refer to **one outstanding quote**.
The terminal keeps its claim secret private, polls the mint over Wi-Fi
and claims the paid token. It records the validated token and clears the
pending request together. A lost claim response can be recovered against
the same quote. Switching readers must never create a second sale.

During the Bluetooth test the POS count rose from zero to one with no
pending request. Clear Brazil recorded a matching one-credit claim.
The USB count does not expose a quote ID for an exact audit match.
The same firmware offers QR as a fallback. The separate
[CrowPanel QR test](https://smartthing.safebox.dev/milestone-005/)
used the Clear402 Funding Gateway and increased its balance from 62 to 63.
These tests also show that a QR code does not dictate whether the receiver
contacts a mint directly or uses a gateway.

### One reader, two payment systems

In [OakGate’s Allocation Card pilot](https://github.com/trbouma/oakgate/blob/main/docs/074-two-way-allocation-cards.md),
a tap presented a credential to the point of sale. The wallet backing the
card paid the merchant’s Lightning invoice for Cash or the merchant’s Clear
request for ImagineIF credits. The merchant checked the corresponding
receipt. Reading the card alone established neither sufficient funds nor
payment. [Storing a bearer token on the card](https://github.com/trbouma/oakgate/blob/main/docs/087-funded-cards.md)
is a separate proposal with different recovery requirements.

## Rules for implementations

1. **Identify the payload.** A public request asks for payment. A credential
   may confer spending authority. A bearer token can itself be spent by
   someone who copies it. Never advertise a token or a private claim secret
   as public request data.
2. **Preserve payment intent.** Validate the recipient, amount, issuer,
   unit, expiry and request reference wherever applicable. Reject a changed
   request at review. A matching display code helps select a nearby device
   but does not establish the merchant’s identity.
3. **Preserve the authorization boundary.** Keep approval and policy checks
   in the wallet or other authorized component. A fallback must preserve
   those checks. A request that is safe to display publicly and a private
   token transfer need different protections even over the same radio.
4. **Confirm at the receiver.** Use the original invoice, quote or wallet
   receipt. For a direct ecash handoff, receiving bytes or seeing an unspent
   proof cannot rule out another copy. A successful mint swap into fresh
   proofs invalidates the old copies. Keep receipt and recovery evidence
   without logging spendable material.
5. **Recover before retrying.** A timeout after approval is an uncertain
   outcome. Reconcile the original payment before offering another charge.
   Test duplicate scans, expiry, changed requests and interrupted claims.
   Local connectivity between devices does not guarantee offline settlement.

[Visitor overview](../website/payment-transport-and-settlement.md) ·
[Complexity and privacy](COMPLEXITY-AND-PRIVACY.md) ·
[Wallet reliability](../website/wallet-reliability.md)

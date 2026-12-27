# Prepaid Intelligence in Action

**Ecosystem milestone · Live trials with SmartThing, Taskwell and Goose**

[Visitor overview](../website/prepaid-intelligence-in-action.md) · [Shared vocabulary](../website/funded-agents-and-things.md) · [Ecosystem development model](ECOSYSTEM-RESPONSIBILITY-BOUNDARIES-AND-ITERATION.md)

A device, a purpose-built agent and a third-party coding assistant each bought
AI services with Clear Brazil Inference Credits. Each client could carry
spending power forward by keeping the change. The funder could walk away
with their wallet and decide later whether to send more.

[![Clear issues credits. OakGate funds SmartThing, Taskwell or Goose. Each client pays Clear402 for AI services and keeps any change.](../website/assets/prepaid-intelligence.svg)](../website/assets/prepaid-intelligence.svg)

[Open the full-size diagram](../website/assets/prepaid-intelligence.svg)

## Three independent demonstrations

| Client | Work delivered | Accounting | What the trial established |
| --- | --- | --- | --- |
| [SmartThing 004](https://smartthing.safebox.dev/milestone-004/) | Two on-demand GDELT briefings and one scheduled World Brief | 3 purchases at 1 credit each | A physical device can pay on a schedule and respond to a person without disrupting that schedule. |
| [Taskwell 002](https://trbouma.github.io/taskwell/milestone-002/) | A weekend itinerary and a coffee shop business plan | 10 funded − 4 − 5 = 1 remaining | An agent can reuse change across assignments and resume a stalled purchase. |
| [Clear402 018](https://trbouma.github.io/clear402/milestone-018/) | A playable Memory Match game in a single HTML file | 10 funded − 3 = 7 remaining | An existing coding assistant can use prepaid inference through a provider adapter while retaining its own tool approvals. |

Each row describes a separate balance. The unit of sale in these trials was
a briefing or a completed model call. The application determined how many
purchases a piece of work needed.

## Follow the money through Memory Match

1. **Clear and the treasury.** The Clear Brazil mint supports the treasury’s
   Inference Credits. The treasury authorizes issuance. The mint verifies
   proofs and prevents a second spend. Clear402 decides which services
   accept the unit and at what rate.
2. **OakGate.** The developer used the wallet to create a ten-credit bearer
   token from an existing balance and loaded it into the
   [Goose CLI fork](https://github.com/trbouma/goose/blob/3831142a494d59cdb111abdf1d3daf5e89344d4e/CLEAR402.md).
   Handing over the token gave Goose no authority to withdraw more.
3. **Clear402.** Goose checked the HTTP 402 offer for Mistral Small 3.2
   through OpenRouter. It presented ten credits for a one-credit call.
   Clear402 returned a tool request and nine credits in change. The gateway
   operator managed upstream credentials and billing.
4. **Goose.** The provider saved and refreshed change through the Funding
   Gateway. The next call turned nine credits into eight and supplied the
   game code. After the local write succeeded, a final call turned eight
   into seven and explained the result. The developer controlled local
   commands and played the game in a browser.

[![Goose started with 10 Inference Credits. Clear402 returned 9 after the file request, 8 after the game code and 7 after the explanation.](../website/assets/goose-memory-match.svg)](../website/assets/goose-memory-match.svg)

[Open the full-size Memory Match diagram](../website/assets/goose-memory-match.svg)

Clear402 recorded three settlements. Goose independently showed seven
credits available. The loaded balance was the spending limit. A separate
three-credit assignment cap and desktop integration remain future work.

## Recovery is part of the payment model

Taskwell held a two-credit token while its last purchase was uncertain.
Resuming the original request completed the plan for one credit and returned
one. Earlier failed Goose attempts followed the other path. Verified
cancellation established that payment had not settled and the proofs were
unspent before restoring the ten-credit allowance.

An implementation must save the purchase and its retry identifier before
sending funds, keep uncertain funds reserved and save verified change before
spending again. Recovering an answer cannot tell the agent whether a local
command already ran. Check local state before repeating a side effect.

## Limits of the demonstration

- A bearer token can be copied. The first successful spend consumes its
  value. Presenting the whole balance exposes it to the recipient while
  change is outstanding. Fund only what the client may spend.
- The clients avoided personal model-provider keys. The gateway still
  manages its own upstream relationships. Mint-assisted refresh also
  gives the mint visibility into replacement tokens. See
  [Complexity and Privacy](COMPLEXITY-AND-PRIVACY.md).
- These trials exercised independently deployed products. They demonstrate
  a common payment contract across clients, without establishing universal
  credit acceptance, a fixed cost per task or a guarantee of useful output.

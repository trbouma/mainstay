# Delegating complexity and preserving privacy

**Mainstay architectural principle**

> Delegate complexity where necessary. Preserve privacy wherever possible.

Keep each sensitive operation with the person or component that can perform it reliably while exposing the least information. When a constraint justifies assistance, delegate only that operation. A constrained sender’s choice of helper should never determine how a capable recipient manages its own funds.

## How to apply the principle

Ask these questions for each operation, including recovery.

1. **What constraint justifies delegating?** Name the work the client cannot reliably perform, such as preparing a split and recovering it after a power loss. Consider whether a small client library could do it locally.
2. **What would the helper learn or control?** Identify the input data, new secrets, links between transactions and authority to act. Include gateways, backups and support tooling.
3. **How much must be exposed?** Limit the amount, scope and duration. Distinguish the amount a recipient receives from the larger amount a helper may handle.
4. **How does the recipient regain control?** Keep a compatible wallet-managed path. Record enough to recover interrupted work without exposing bearer material in logs or asking someone to pay twice.

A capable client should keep a more private operation as its default. If that operation fails, recover it or explain the alternative before changing who can see or spend the value. Avoid silent fallback to a more trusted service.

## One handoff, two decisions

| Operation | Design choice | What the choice exposes |
| --- | --- | --- |
| SmartThing prepares a giveaway | Let Clear split a limited operating allowance into a visitor token and a remainder. | The mint handles the input and both spendable outputs. The visitor receives only the giveaway. |
| OakGate accepts the giveaway | Keep the standard Safebox-Acorn swap. Acorn creates fresh secrets, blinds the outputs and unblinds the mint’s signatures. | Clear sees the submitted proofs and denominations. OakGate’s hosted wallet knows the replacement secrets. |
| The holder later spends | Present the new Mint Notes through the ordinary payment path. | Clear can verify the notes when presented. The signatures alone do not connect them to the earlier giveaway. |

Clear’s optional refresh, splitting, consolidation and payment request services make bearer payments practical for clients that do not run a full wallet. A helper that sees complete bearer proofs could retain a copy and race the holder to spend them. Retained identifiers could also let it recognize those proofs later. Encrypting the recovery journal protects stored records while the running service still handles the value.

OakGate already has a wallet that can prepare its own outputs. **Keep wallet-managed blind swaps as the OakGate default.** Moving that work to Clear solely to simplify integration would disclose the replacement secrets to another service. In hosted OakGate the wallet runs on the server. A holder who operates the wallet locally can keep that work on their own device.

Only a successful swap invalidates old copies. A transfer over Bluetooth, a proof-state check or a new token encoding leaves the underlying proofs unchanged. A later swap cannot erase prior observations. Timing, amounts and shared operator records may still connect events, especially when one operator runs both wallet and mint.

## Scope

This principle guides product design and review. It grants no spending authority and changes no protocol or deployment setting. Apply it to records as well. For instance, a service that needs confirmation of eligibility should request the minimum evidence needed to decide, with a clear reason for any additional disclosure.

- [Visitor example](../website/complexity-and-privacy.md)
- [Mainstay Privacy Model](MAINSTAY-PRIVACY-MODEL.md)
- [Clear · Mint Note privacy and mint-assisted operations](https://github.com/trbouma/clear/blob/main/docs/MINT-NOTE-PRIVACY.md)
- [SmartThing · The Float](https://github.com/trbouma/smartthing/blob/main/docs/003-the-float.md)

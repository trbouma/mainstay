# How a copy-and-paste problem changed Credit Key sharing

[Read the Cascade case study](../website/copying-a-credit-key.md) · [Cascade methodology](../website/development-methodology.md)

## The decision

An OakGate user could copy a complete Credit Key with one button. After
the user pasted it into Signal, the next person had to select it again.
Punctuation in the Base64url text could split that selection. Adding more
copy buttons in our own products could solve only half the problem.

We separated the **text people share** from the **proofs software spends**.
Wallets can display a single alphanumeric string while the payment path
continues to use the original Cashu V4 representation. That distinction
reached the wallet library, two mints, a gateway, an application and a
third-party agent harness. It also explained why we could leave a device
protocol alone.

## The compatibility rule

A V4 token written as `cashuB…` and its Bech32m spelling `cashub1…`
represent one set of proofs. Preserve the original CBOR bytes and the
count of trailing Base64url padding characters. Reconstruct the original
text before operations that bind a retry to the tender. Preserve case
when detecting formats. Accept lower or upper case Bech32m, reject mixed
case and verify the checksum. Continue to validate the token, credit
identity and amount after decoding.

For example, suppose a client submits the original token, the mint
refreshes it, and the reply is lost. The client retries the same
operation with its saved retry key and the Bech32m spelling. It must
recover the same replacement proofs. Re-encoding cannot authorize a
second payment. Clear exercises this case on both SQLite and PostgreSQL.

This is a local conversion. Ordinary wallet-to-wallet sharing requires
no new mint endpoint. Clear and Clear402 also support the format at
their service boundaries for clients using assisted operations. Their
default responses remain `cashuB`. A caller can request Bech32m on
supported responses with `X-Clear-Token-Format: bech32m`.

## Checks across the family

The December 2026 review used disposable test data. The table identifies
the revisions reviewed and the scope of the checks.

| Product | Checks passed | What we exercised |
| --- | ---: | --- |
| [Safebox-Acorn](https://github.com/trbouma/safebox-acorn/commit/3f31769) | 54 | Token codec and read-only proof status |
| [OakGate](https://github.com/trbouma/oakgate/commit/a3649be) | 64 | Issuance, scanning, wallet boundaries, clipboard controls, Bluetooth refill and reconnection |
| [Clear](https://github.com/trbouma/clear/commit/3ca3912) | 111 | Token sharing, payment requests, refresh, split and consolidation, including disposable PostgreSQL 17 tests |
| [Clear402](https://github.com/trbouma/clear402/commit/b14586c) | 447 | Service regression suite, including exact payments, mixed-format tenders, metered retries, cancellation and change |
| [Taskwell](https://github.com/trbouma/taskwell/commit/199b37e) | 178 | Hosted and local suites plus browser controls for deposits, Test Drive and repeatable cash-out |
| [Goose fork](https://github.com/trbouma/goose/commit/0b8a71a) | 46 | Clear402 provider and CLI tests, including failed clipboard writes, restart and cash-out locks. Two opt-in public quote tests were excluded. |

The **900 checks** include existing regression coverage. They are not
900 separate Bech32m scenarios. We also ran SmartThing’s host tests
against the advertised Clear402 offer and synthetic tokens. OakGate
continues to send `cashuB` over Bluetooth. SmartThing needs no Bech32m
decoder for that path. This review did not flash or exercise hardware.

On Beelink and Clear Brazil, we ran four public test vectors through
the installed conversion functions in OakGate, Clear on both hosts,
Clear402 and Taskwell. They produced the same text, recovered the original
from both permitted cases and rejected truncated inputs. We also checked
the public health, mint information, service discovery and Test Drive
pages. These checks did not submit a live payment.

## Evidence from the earlier live cash-out

Goose received 100,000 Clear Brazil Inference Credits and spent 11,200
on two Qwen3 Coder calls through Clear402 to build *The Curious Corner*.
The user then returned the 88,800 remaining credits directly to OakGate.

| Observation on 28 December 2026 | Evidence |
| --- | --- |
| Goose reserved the withdrawal | 88,800 pending cash-out and zero available to spend |
| Clear Brazil at 20:24:23 UTC | One swap, eight inputs and eight signed outputs. Each side totalled 88,800 Inference Credits. |
| OakGate at 20:24:25 UTC | One incoming acceptance of 88,800 Inference Credits, with no fee |
| Goose after the return | Two balance checks showed zero available and no pending cash-out |

The two seconds separate the mint and wallet records. They do not
measure the whole interaction. We matched the records by credit identity,
amount and timing. The mint record alone cannot identify the recipient.

Only acknowledge a cash-out after the receiving wallet confirms redemption.
Until then the same token can be copied again. Either copy carries value.
A checksum helps detect mistakes. It cannot protect a key exposed through
clipboard history, a chat transcript or a log.

## Where the evidence stops

The new spelling costs about 20% more characters for large tokens.
Test length limits and QR readability separately from clipboard selection.
A useful next study would give people disposable keys in both formats,
vary the order and record first-attempt success, corrections and time to
review on different phones. Record outcomes without collecting the keys.

The [Cashu discussion](https://github.com/cashubtc/nuts/issues/515)
led to a [proposed optional NUT-00 extension](https://github.com/cashubtc/nuts/pull/516).
The [public vectors](https://github.com/trbouma/nuts/blob/ead1b71acbde439792f4bc7b85637fcc3f9e4db0/tests/00-tests.md#bech32m-encoding-of-v4-tokens)
let other implementations test compatibility independently. Support in
the Mainstay family does not imply adoption by other Cashu wallets.

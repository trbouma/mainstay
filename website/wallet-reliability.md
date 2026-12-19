---
title: Wallet reliability across Mainstay
description: How timing one Clear withdrawal led to faster wallet operations in Safebox-Acorn and Spurline, and what we observed in OakGate.
---

<img class="cascade-mark" src="../assets/cascade-logo.svg" alt="">

# Wallet reliability across Mainstay

Withdrawing one Satellite Share took **5.78 seconds**. Was the Clear
mint slow? In that run, the mint took 36 milliseconds to swap the proofs.
The wallet spent more than 3.5 seconds acquiring and releasing its lock.

That observation changed where we looked. We followed the request from
Safebox-Acorn, the wallet, through Spurline, its home relay, to the
PostgreSQL queries that served the wallet’s records. By the last live
trial, **withdrawing the share and accepting it back together took 1.94
seconds** on the wallet’s timers. We also noticed that OakGate felt
considerably faster.

## Why this is reliability work

[Cascade](development-methodology.md#3-scalability) puts reliability
under **Scalability**. The payment already worked. The question was
whether someone could keep using it as their wallet accumulated receipts
and the relay served more wallets. A long pause after handing over a
payment leaves both people wondering whether to try again.

We set two successive targets. First, issue a Mint Note from an existing
balance in under a second. Then issue it and accept it back in under two.
A successful return had to restore the original balance in the same
currency at the same mint, with no unresolved swap. If a reply went
missing, the wallet still had to know how to recover without crediting
the same payment twice.

## Follow one withdrawal

We added stage timings to Acorn and used one Satellite Share throughout
the live comparisons. In the early 5,782 ms sample, acquiring the wallet
lock took 1,719 ms, checking relay readiness took 790 ms and releasing the
lock took 1,825 ms. The mint’s spent-state check and swap together took
64 ms. That breakdown gave us a better experiment than changing the mint.

| Live checkpoint | Issue | Accept back | Combined |
| --- | ---: | ---: | ---: |
| Early timed withdrawal | 5,782 ms | — | — |
| After the first relay query changes | 2,777 ms | — | — |
| After indexed author lookups | 1,211 ms | — | — |
| First paired measurement, Phase 7 | 1,003 ms | 2,114 ms | 3,117 ms |
| Phase 8 | 935 ms | 1,554 ms | 2,489 ms |
| Phase 9 | 814 ms | 1,129 ms | 1,943 ms |

Each row is one observation. A dash means we did not time acceptance.
The numbered phases are engineering iterations within this Cascade
activity. Network conditions, connection setup and waits for the next
clock second varied between runs. In one intermediate withdrawal, waiting
for a later timestamp during unlock alone added 238 ms.

## What changed in the wallet

**Make fewer trips to the relay.** Acorn reused a home-relay connection
within a Clear command, requested the profile and lock together, and
reused verified results within the same operation. It could fetch public
mint keys while waiting for wallet data. It still checked lock ownership
before spending and kept balances separate by mint and currency.

**Handle two writes in the same second.** A fast withdrawal could finish
in the second it acquired the lock. The relay’s ordering rule then
determined which record won. Acorn now checks whether it can publish a
release that wins that tie and reads back the exact record. If that fails,
it waits and checks ownership again. Acquisition still requires a later
timestamp. This also helped with the journals that record payment progress.

**Keep recovery work off the ordinary path when it is safe.** Once issue
fell below a second, acceptance took most of the remaining time. In one
wallet, reading history transferred about 83 KB of encrypted content.
For a newly pasted token, Acorn can skip searching that history when it
has just verified the pending receipt under the same lock, found no prior
replacement proofs and received a successful new swap directly from the
mint. It still writes and verifies the history entry. Retries and restored
swaps still search for an earlier credit.

## What changed in the relay

A lock changes frequently. Looking up its current value could involve
examining thousands of obsolete versions. Spurline narrowed heavily
repeated lookups to current records and used an existing index to find
the authenticated wallet author. It still checks the complete author
identity and enforces read permissions.

We tested those changes separately from the live wallet.

| Disposable PostgreSQL experiment | Before | After |
| --- | ---: | ---: |
| Median lock lookup with 10,000 historical versions across three records | 8.94 ms | 0.68 ms |
| Median withdrawal with about 1.18 million authors and 35 ms of simulated delay per relay operation | 1,228 ms | 936 ms |
| Median deletion lookup with 128 candidate proof event IDs | 2.7 ms | 1.5 ms |

The middle experiment held Acorn fixed and ran six withdrawals per relay
version. It showed how a small cost paid on many protected reads can add
up across a payment. The final change grouped deletion targets into one
database query. It was still local during the 1.94-second live trial.
None of these query changes required a database migration.

## What carried over to OakGate

OakGate uses Acorn to accept Clear payments and fund gifts. Its
[dependency update](https://github.com/trbouma/oakgate/commit/fb8a6aef1d95c76890f16d8318c26164bca604c3)
includes the optimized wallet. A pilot user reported a substantial
improvement in responsiveness. That gives us a reason to measure the
same operations in OakGate. Its application calls do not necessarily
use the shortcuts available to someone pasting a token into the CLI.

The next comparison should time a payment from tap to confirmation on
the same device, with comparable wallet history and relay load. Record
the wallet and relay versions, the median and slowest five percent of
payments, failures and how often someone has to intervene. Interrupt a
payment after the mint swap and confirm that retrying credits it once.
That would tell us whether the improvement holds when a cashier is
waiting and what happens when the connection drops.

## How to read the two-second result

The final live trial took 814.45 ms to issue and 1,128.50 ms to accept.
The share returned to the wallet, the balance matched and no swap
remained pending. Starting two Poetry commands and passing the token
privately between them brought elapsed time to **3.57 seconds**. The
wallet met its timing target once. We have yet to establish how often
a person sees confirmation within two seconds.

For a repeatable comparison, use a disposable wallet with existing
receipts and proof history. Run the same issue and acceptance operations
with `--timings`. Keep the bearer token private. Add only the two
`total` values because stages can overlap or include other stages.
Measure elapsed time separately, check the balance and reconcile any
uncertain payment before trying again.

[Acorn’s wallet consistency and recovery notes](https://github.com/trbouma/safebox-acorn/blob/c6c1e8eaf37547c204f175bbd9618066b339cb6d/docs/PROOF-STATE-RELAY-CONSISTENCY.md#phase-9-clear-acceptance-timing)
and [Spurline’s PostgreSQL experiments](https://github.com/trbouma/spurline/blob/37e1ec5bb081a6707f48cb15b27c0fcd11de810c/docs/postgresql-query-performance.md#repeated-wallet-records)
describe the implementation and test conditions.

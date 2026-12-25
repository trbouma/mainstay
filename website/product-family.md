---
title: Product Family
description: Explore the Mainstay infrastructure and the applications and devices built with it.
---

# Product Family

## What can you build?

Start with the part your application needs. Use [Clear](#clear) to issue
and validate credits, [Spurline](#spurline) to relay signed messages and
[Safebox-Acorn](#acorn) to put a wallet in your application. You can use
one component independently or have Mainstay coordinate a local deployment.

OakGate, Clear402 and SmartThing demonstrate live payments. Taskwell offers a public simulation and a private harness for funded assignments.

| Example | What the application decides | What another team could build |
| --- | --- | --- |
| [OakGate](#oakgate) | How a person signs in, manages a wallet and taps a card at checkout | A campus meal program with its own eligibility rules and checkout experience |
| [Clear402](#clear402) | Which services are offered, what each request costs and which credits are accepted | A translation service that accepts a research grant’s credits one request at a time |
| [Taskwell](#taskwell) | How a software agent could pause and resume work within a prepaid budget | A research assistant that compares proposals with a fixed allowance |
| [SmartThing](#smartthing) | When a device buys an answer and how much it can spend | A classroom trivia display that runs on a teacher’s prepaid budget |

**Funded Agents** and **Funded Things** can hold a budget in a wallet
or carry a bearer token directly. Clear402 has accepted payments from
both software and a pocket display. **Prepaid Intelligence** describes
how either can buy AI services from an allowance funded in advance.

[Compare the two kinds of buyer and follow their purchases](funded-agents-and-things.md).

[Explore the Ecosystem Development Model](ecosystem-development-model.md)
to see how a gift card in OakGate led to recovery work in Acorn and Clear.

<div class="product-grid" markdown>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/safebox-web/" aria-label="Visit the Safebox Web website">
  <img src="../assets/safebox-logo.png" alt="Safebox Web">
</a>

## Safebox Web

The standalone user app for records, payments, recovery, handles, and everyday
wallet workflows. Safebox Web provides Mainstay's practical application
foundation.

[Visit Safebox Web](https://trbouma.github.io/safebox-web/)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/safebox-acorn/" aria-label="Visit the Acorn website">
  <img src="../assets/acorn-logo.png" alt="Acorn">
</a>

## Acorn

The protocol-first component for user-controlled keys, funds, and records.
Acorn keeps portable signing, recovery, and wallet authority below the
application layer.

[Visit Acorn](https://trbouma.github.io/safebox-acorn/)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/stroma/" aria-label="Visit the Stroma website">
  <img src="../assets/stroma-logo.png" alt="Stroma">
</a>

## Stroma

The shared Nostr library for event encoding, signing, verification, encryption,
and relay communication. Acorn uses it for wallet operations. Spurline, Etrix,
and OakGate also use it to check signatures, including experimental ML-DSA
and SLH-DSA profiles.

[Visit Stroma](https://trbouma.github.io/stroma/)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/grove/" aria-label="Visit the Grove website">
  <img src="../assets/grove-logo.png" alt="Grove">
</a>

## Grove

A local-first Blossom server for opaque, content-addressed encrypted blobs and
attachments. Grove preserves and retrieves bytes without needing to understand
their plaintext or application meaning.

[Visit Grove](https://trbouma.github.io/grove/)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/spurline/" aria-label="Visit the Spurline website">
  <img src="../assets/spurline-logo.svg" alt="Spurline">
</a>

## Spurline

A local-first Nostr relay with SQLite and PostgreSQL storage. An authorized
relay can also sign a receipt identifying the exact signed event it observed.
Selective synchronization and community mesh operation remain design goals.

[Visit Spurline](https://trbouma.github.io/spurline/)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/clear/" aria-label="Visit the Clear website">
  <img src="../assets/clear-logo.svg" alt="Clear">
</a>

## Clear

Clear issues, validates and retires Cashu bearer notes under treasury
authority. Each issuer defines what its credits represent and how it will
honour them. Participating providers decide which credits to accept.

[Visit Clear](https://trbouma.github.io/clear/)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/openetr/" aria-label="Visit the OpenETR website">
  <img src="../assets/openetr-logo.png" alt="OpenETR">
</a>

## OpenETR

An open protocol for deriving consequential state from end-verifiable evidence
concerning exact Digital Artifacts. OpenETR keeps artifact identity, signed
evidence, derived state, and external recognition distinct.

**Etrix** is an application that uses OpenETR to inspect records and check
witness receipts. Other applications can apply the same rules independently.

[Visit OpenETR](https://trbouma.github.io/openetr/) · [Explore Etrix](https://github.com/trbouma/openetr)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/openqr/" aria-label="Visit the OpenQR website">
  <img src="../assets/openqr-logo.svg" alt="OpenQR">
</a>

## OpenQR

The public acquisition and presentation surface for OpenETR evidence. OpenQR
turns a printed QR code or digital link into a digest-verified artifact and its
signed Anchor Records, while leaving authenticity, authority, and recognition
to the applicable rulebook.

[Visit OpenQR](https://trbouma.github.io/openqr/)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/oakgate/" aria-label="Visit the OakGate website">
  <img src="../assets/oakgate-logo.png" alt="OakGate">
</a>

## OakGate

Managed access to Acorn wallets through familiar sign-in. OakGate supports
payments, record checks, and point-of-sale workflows. It can verify witness
receipts independently of the application that presented the record.

[Visit OakGate](https://trbouma.github.io/oakgate/)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/clear402/" aria-label="Visit the Clear402 documentation">
  <img src="../assets/clear402-logo.svg" alt="Clear402">
</a>

## Clear402

Clear402 quotes a price for a model response or service such as a news
briefing. A person, agent or device can pay with a supported token without
opening an account with the model provider. Eligible purchases return
unused value as a fresh token.

[Explore Clear402](https://trbouma.github.io/clear402/)

</article>

<article class="product-card" markdown>

<a href="https://trbouma.github.io/taskwell/" aria-label="Visit the Taskwell documentation">
  <img src="../assets/taskwell-logo.svg" alt="Taskwell">
</a>

## Taskwell

**Stop prompting. Start assigning.**

The private Taskwell app uses a prepaid allowance to buy answers through
Clear402 and saves progress between steps. Try a simulated assignment
online, or see how [Acorn Connect](acorn-connect.md) could let you keep
finished reports in your existing Acorn.

[Try Taskwell](https://taskwell.safebox.dev/) · [Read the design](https://trbouma.github.io/taskwell/001-funded-agent-harness-architecture/)

</article>

<article class="product-card" markdown>

<a href="https://smartthing.safebox.dev/" aria-label="Visit the SmartThing documentation">
  <img src="../assets/smartthing-logo.svg" alt="SmartThing">
</a>

## SmartThing

Give a device ten Inference Credits and it can buy ten answers at one credit
each. Press a button to get a trivia fact, continue a haiku or ask “Why?”
again. The device pays [Clear402](https://trbouma.github.io/clear402/) over
Wi-Fi and saves the change for the next request.

When the credits run out, bring an Android phone nearby and send more
from [OakGate](#oakgate) over Bluetooth. The device needs no AI provider
account or API key.

[Explore the SmartThing documentation](https://smartthing.safebox.dev/)

</article>

</div>

## How the pieces fit

The default installation connects Safebox Web and its Acorn worker to local
services. OakGate, Etrix, and OpenQR are separate applications. Lockbox is the
proposed appliance for hosting a local deployment.

For example, a clerk can check a presented document in Etrix or OakGate.
The application looks for signed records and optional witness receipts.
Stroma checks signatures. OpenETR rules explain what the records say about
the document's status. The clerk applies the organization's recognition policy.

Mainstay discovers available services and explains their state in plain
language. It must keep different mints, currencies, issuers, relays, and
storage providers visible enough that convenience never becomes false
equivalence.

Across the family, the public proposition is **Move Value. Keep Going.**
Clear, Acorn, and the safebox applications support the movement of
community-defined value. OpenETR and OpenQR support checking the consequential
state of records and claims. Mainstay coordinates the experience while leaving
issuance, settlement, verification, and recognition with the components and
governing parties responsible for them.

Value can be monetary, contractual, institutional, or embodied in physical
goods. The family can record and verify changes in control, custody, shipment,
delivery, and acceptance, but the evidence of a transition is not the physical
transition itself and does not independently determine legal ownership.

OpenETR is not another storage provider or system of record. It complements
Mainstay with Digital Controllable Records: portable signed evidence from which
consequential state can be derived under defined rules. Mainstay can present an
exact Digital Artifact, its evidence, and the resulting state while leaving
recognition and effect with the people, organizations, and authorities relying
on it.

OpenQR makes that evidence approachable at the point of use. It resolves a QR
or GS1 Digital Link, verifies exact artifact bytes and signed anchors, and
presents the result for inspection. It does not decide whether an issuer is
authorized, a product is authentic, or a record has legal or community effect.

OakGate and Safebox Web offer different access and custody choices around
Acorn. Safebox Web does not retain a user's signing key. OakGate deliberately
takes on a managed relationship. Operators should explain who holds the keys
and demonstrate recovery and departure before relying on a managed deployment.

Stroma is not another application or hosted infrastructure service. It is the
small protocol layer Acorn uses to speak Nostr without importing social-client
behavior into the wallet kernel. Spurline and other compatible relays remain
independent services on the other side of that wire boundary.

## Clear and local economies

Clear adds an optional local economic layer. A church, food-bank network,
campus, event, resort, co-working facility, or Indigenous community program can
operate bounded credits recognized by participating people and providers.

A resort could issue guest credits, staff allowances, activity vouchers, meal
credits, or local service credits on its own network. Acorn holds the proofs,
Mainstay presents the experience, Spurline carries signed local events, and
Lockbox can host the runtime. The resort treasury remains responsible for
issuance and provider settlement.

These currencies are voluntary, limited-recognition instruments rather than
legal tender. Mainstay must keep every currency and its governing organization
distinct.

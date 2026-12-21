---
title: Vision and Mandate
description: Mainstay's role in community continuity and cooperative independence.
---

# Vision and Mandate

**Move Value. Keep Going.**

Our vision is for individuals, organizations, and communities to keep their
own records, administer their resources, and exchange value under their own
authority while staying connected to the wider world.

We call this **cooperative independence**. A community can work with banks,
public agencies, and neighbours without giving any one provider the only
copy of its records or the only way to carry out its work.

## Make the infrastructure boring

Think about a shareholder vote. The shareholder expects to cast a vote
and have it counted. Behind that ordinary experience, someone has to
establish voting rights, process instructions and reconcile the result.
The work matters most when something goes wrong.

We want the same predictability for a community payment. If the connection
drops at checkout, can the shop tell whether it was paid? Can the customer
safely try again? Can a new operator restore the service and explain the
outcome from the records?

Those questions guide investment in **Clear**, **Spurline** and
**Safebox-Acorn**. We want developers to rely on documented interfaces,
operators to rehearse recovery, and applications to distinguish a pending
transfer from a completed one. The [gift card example](ecosystem-development-model.md)
shows how an interrupted payment led to recovery work across projects.

Our measure of success is what others can build and keep running without
having to recreate the underlying infrastructure.

## Our mandate

1. **Recordkeeping.** Preserve original documents and the signed evidence
   people need to check their status, even when applications change.
2. **Treasury.** Support issuance, transfer, accounting, and redemption under
   each issuer's rules. Keep currencies separate and distinguish pending
   transfers from spendable funds.
3. **Access.** Support direct and managed participation. Make clear who
   holds the keys and what recovery or departure requires.
4. **Continuity.** Help operators prepare for outages, hand over responsibilities,
   restore services, and preserve evidence as technology changes.

Consider a food bank that works with several grocers. Its treasurer sets a
voucher budget. A participant presents a voucher at a shop. The grocer needs
to know whether the issuer will honour it, and a successor treasurer needs
to reconcile what was redeemed. Those are the everyday tasks Mainstay is
designed to support. An outage makes the same questions more urgent.

[Clarity of Priority](policy-briefs/clarity-of-priority.md) explains how
community purpose and applicable obligations guide these decisions.

## Locally governed exchange

Exchange includes presenting, disclosing, and transferring records and
evidence as well as moving value, rights, or goods. Local governance determines
what may be exchanged, who may participate, and what recognition or effect
follows. It does not require every exchange to remain within one locality;
communities can cooperate with outside institutions and networks under agreed
rules.

Moving value exercises control and changes consequential state. Checking
status examines verifiable evidence and determines what follows under a defined
rulebook. Recognition remains with the community, institution, or relying
party; Mainstay does not turn cryptographic verification into a claim of legal
or institutional effect.

Value is not limited to money. It can include credits, vouchers, benefits,
claims, rights, custody, and the goods to which those instruments or records
refer. Mainstay can coordinate and evidence a transfer of control, custody,
shipment, delivery, or acceptance. A digital state transition does not by
itself establish that a physical object moved or that legal ownership changed.

## The product promise

Our goal is one familiar experience across connected, local, mobile, and
community modes. People should see which records are available locally,
which payments are confirmed, and which decisions must wait.

A local Clear mint can operate without Bitcoin or Lightning. An external mint
may confirm or reject a pending transfer when it returns. A restored connection
alone does not guarantee settlement or a complete history. See
[Continuity](continuity.md) and [Project Status](project-status.md).

People do not need to understand relays, proof denominations, blob storage, or
synchronization protocols to know what is available and what to do next.

## Identity outlives location

Mainstay treats identity as durable while routes remain replaceable. A service
remains the same service when it moves from a local container to a LAN address,
public endpoint, VPN route, or future FIPS path. Records, wallets, and
currencies likewise retain stable identifiers even when the route to the
service responsible for them changes.

This turns identity-based resolution into a digital-resilience capability.
DNS, HTTPS, and public IP connectivity can remain useful ways to reach a
service without becoming the source of its identity or a requirement for local
operation. Mainstay can use the best eligible route for the present context,
then use another route when conditions change without asking the user to treat
the service as something new.

The goal is not an Internet-free system. It is a system in which the Internet
is one available path rather than the single foundation for identity,
discovery, and continuity. This also lets autonomous Mainstay venues cooperate
across a wider network without surrendering their local authority or depending
on one central host.

## Product principles

1. **Local-first, not local-only.** Use helpful network services without making
   ordinary local operation depend on their continuous availability.
2. **Continuity without ambiguity.** Show what is confirmed, what is pending,
   and what can be finalized later.
3. **The app is not the authority.** Preserve portable records, keys, funds,
   policies, and evidence outside the application boundary.
4. **One experience across modes.** Do not turn disruption into an unfamiliar
   emergency-only product.
5. **Good boundaries, not barriers.** Keep the sibling products separately
   deployable, testable, and replaceable, with clear authority and failure
   boundaries. Use open protocols so separation preserves interoperability
   and continuity rather than obstructing them.
6. **Bounded economies remain bounded.** Never imply that separate Clear
   currencies are interchangeable, universally accepted, or legal tender.
7. **Identity outlives location.** Preserve stable identities and resolve a
   currently eligible path instead of storing one network address as permanent
   truth.
8. **Local stewardship, shared governance.** Give each community or
   organization a dependable place to operate its own documented rules for
   access, recognition, issuance, and reconciliation while remaining connected
   to compatible outside systems.
9. **Security includes availability.** Treat confidentiality, integrity, and
   availability as complementary obligations. A network route is only one
   contributor to keeping authorized services and information usable.
10. **Evidence does not replace the physical act.** Represent transfers of
    goods, custody, or control without claiming that a digital event alone
    proves physical movement or legal ownership.

## The product model

```text
Mainstay coordinates the software.
Lockbox is the proposed appliance.
Move Value. Keep Going.
```

**Our House. Our Rules. Our Business.** is the governance expression of that
model: local stewardship, accountable procedures, ordinary work, and
appropriate confidentiality within a community's legitimate scope.

**There's no place like home.** remains the welcoming expression of Mainstay's
local-first character. **Move Value. Keep Going.** states what the community
infrastructure is fundamentally there to do.

Today Mainstay gives operators an installer and dashboard. Safebox Web is
the default user application. The longer-term aim is a unified entry point
that can run on ordinary equipment or on a dedicated Lockbox.

## What Mainstay does not become

**Mainstay is intentionally not a system of record.** It does not become the
mint, the relay, the institutional ledger, or the holder of every authority
key. It presents and coordinates state preserved by the underlying components
without claiming that the application itself is the final authority.

Working in conjunction with OpenETR, however, Mainstay can help an institution
or community preserve independently verifiable records without making the app
their source of authority. OpenETR identifies exact Digital Artifacts, preserves
signed evidence in Digital Controllable Records, and derives consequential
state under defined rules. Mainstay keeps the artifacts, evidence, and resulting
state understandable and available when conditions change. The responsible
institution, community, or relying party still decides whether to recognize
that state and what practical or legal effect to give it.

That distinction allows the app to evolve without trapping the user. Acorn
keys and proofs remain portable. Stroma keeps the Nostr wire boundary narrow
and replaceable. Grove blobs remain content-addressed. Spurline preserves
the original signed events. Clear currencies retain their own governance
and ledgers.

## Direction

Safebox Web is the practical application foundation. Mainstay already assembles
the working service bundle around it. Current development continues proving
each component independently, strengthens local operation, simplifies the
shared user experience, and builds out the complete Lockbox profile.

The result is calm capability: keys, records, payments, and local
resource coordination remain understandable when conditions change.

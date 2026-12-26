---
title: Project Status
description: What works today and what remains under construction in Mainstay.
---

# Project Status

Mainstay is a working, early-stage local-first product. Its installer brings up
an integrated service bundle and dashboard, while this site documents how the
sibling products fit together and which parts are still under construction.

## In the default installation

Mainstay supplies an interactive installer, recovery tools, and a service
dashboard. Its Docker Compose deployment brings up Safebox Web, the Acorn
service worker, Spurline, Grove, Clear, and the Clear operator. These support
wallet and record workflows, local event and file storage, and experimental
community currencies. A healthy service does not establish that every record
is recoverable or that an external mint is available.

## Demonstrated separately

- [Prepaid Intelligence in Action](prepaid-intelligence-in-action.md) records
  live Clear402 purchases by a SmartThing display, Taskwell and a fork of
  the Goose coding assistant.

- OakGate provides managed Acorn access, payments, and record checks through
  the wallet and point of sale. It is not the default Mainstay client.
- OpenQR resolves public references and helps people check artifacts.
  Etrix is an application that applies the OpenETR records framework.
- Spurline supports PostgreSQL and optional operator-authorized witnessing.
  Stroma supplies signature verification for classical and experimental
  post-quantum events. Etrix and OakGate can check witness receipts against
  the exact signed event without treating the witness as the decision maker.

On December 13, 2026, the operator reported a successful
[remote Spurline test](https://trbouma.github.io/spurline/pq-witness-milestone/)
after switching the witness to SLH-DSA-SHA2-128s and renewing authorization
until revoked. The test retrieved a kind 1415 event and verified its kind 1418
receipt. The grant also covered kind 1416, which this run did not exercise.
This was a deployed interoperability check, not a test of the whole Mainstay
installation or a post-quantum guarantee for every component.

## Under construction

- continue proving each sibling component independently;
- define stable service discovery and health contracts;
- bring the current Safebox Web experience toward the Mainstay application model;
- test recovery of local events and encrypted files together after a service loss;
- improve Clear currency discovery without combining balances or issuers;
- demonstrate managed recovery and independent departure in the integrated deployment;
- integrate OakGate, private Redis sessions, and durable Keycloak identity as
  an optional Mainstay deployment profile before considering OakGate the
  default managed web client, following the
  [deployment integration review](https://github.com/trbouma/mainstay/blob/main/docs/OAKGATE-MAINSTAY-DEPLOYMENT-INTEGRATION.md);
- define the first FreeBSD Lockbox service profile;
- design TROPIC01 and keypad authority boundaries; and
- create end-to-end local and community continuity tests.

## Repositories

- [Mainstay](https://github.com/trbouma/mainstay)
- [Safebox Web](https://github.com/trbouma/safebox-web)
- [Acorn](https://github.com/trbouma/safebox-acorn)
- [Stroma](https://github.com/trbouma/stroma)
- [Grove](https://github.com/trbouma/grove)
- [Spurline](https://github.com/trbouma/spurline)
- [Clear](https://github.com/trbouma/clear)
- [OpenETR and the Etrix app](https://github.com/trbouma/openetr)
- [OpenQR](https://github.com/trbouma/openqr)
- [OakGate](https://github.com/trbouma/oakgate)

!!! warning "Early-stage work"
    The product family is experimental. Do not rely on it for critical records,
    financial value, emergency operations, or production infrastructure without
    independent review and appropriate operational controls.

---
title: Complexity and privacy
description: Follow one credit from a SmartThing display to an OakGate wallet and see what each service needs to know.
---

# Delegate complexity where necessary. Preserve privacy wherever possible.

A small display has three credits. It buys an answer for one credit, keeps one for its next turn and offers the last one to a visitor. **Who needs to know what happens to that visitor’s credit next?**

## At the display

[SmartThing](product-family.md#smartthing) can run on a small battery-powered device. With an optional feature called *The Float*, the display can give a visitor a credit after a paid reply.

The display asks [Clear](product-family.md#clear), the mint, to divide its two remaining credits into two separate tokens. Now it can give one away without handing over its operating balance.

The display has less work to do. In return, it trusts Clear with both tokens. A token works like digital cash. Anyone who keeps a usable copy could try to spend it first. If the mint kept a record of the notes it prepared, it could recognize them when they come back.

## At the visitor’s phone

The visitor collects the credit over Bluetooth and accepts it in [OakGate](product-family.md#oakgate). OakGate already has a full wallet, so it can take a different approach.

1. The wallet presents the giveaway to Clear and asks for a fresh Mint Note worth the same amount.
2. The wallet chooses a new secret and hides it while Clear signs. This is called *blinding*.
3. The wallet finishes the new note. Once the exchange succeeds, the display’s old copy can no longer spend that credit.

Clear saw the giveaway come back. It did not learn the new secret during the exchange. When the new note is presented, its signature alone cannot tell Clear which giveaway it came from.

## What stays private?

The visitor still trusts OakGate, whose wallet runs on its server. Timing and unusual amounts can also provide clues. The exchange protects the new note’s secret from the mint going forward. It cannot erase what the mint already saw.

That’s the choice Mainstay aims to preserve. **A device can ask for help without requiring the person who receives its credit to make the same trade-off.**

[Explore Funded Things](funded-agents-and-things.md#funded-things) · [Read the architectural principle](https://github.com/trbouma/mainstay/blob/main/docs/COMPLEXITY-AND-PRIVACY.md) · [Explore Mint Note privacy in Clear](https://trbouma.github.io/clear/mint-note-privacy/)

---
title: Cascade Development Methodology
description: Explore possibility. Establish feasibility. Prove scalability. Refine usability.
---

<img class="cascade-mark" src="../assets/cascade-logo.svg" alt="">

# Cascade Development Methodology

**Explore possibility. Establish feasibility. Prove scalability. Refine usability.**

In Cascade, each phase changes the question we’re trying to answer. An idea gives us
something to test. A working example gives us something to scale. The
conditions we encounter at scale give us a realistic setting in which to
see whether people can use it.

The phases **cascade** because each builds on what the previous one
established. They’re **iterative** because we can repeat an experiment
within a phase or return to any earlier phase. A new opportunity is as
good a reason to go back as a problem.

[![Cascade Development Methodology. Solid arrows descend from Possibility through Feasibility and Scalability to Usability. A dashed return path connects each later phase to every earlier one.](assets/development-methodology.svg)](assets/development-methodology.svg)

*For example, a usability test can reveal a new possibility and take us straight back to phase 1.* [Open the full-size diagram](assets/development-methodology.svg)

## 1. Possibility

**What could someone do that they can’t do today?**

Start with a person and a situation. Explore different ways the situation
could turn out. Choose a possibility worth pursuing and identify the
assumption that matters most.

Imagine giving someone a funded card they can use at a shop without a
phone or an account. Pairing the card with the giver’s wallet would
expose the giver’s other funds. Could the card have a wallet of its own?

**Carry forward** a concrete scenario and a question the next experiment
can answer.

## 2. Feasibility

**Can we make it work, including when something goes wrong?**

Build the smallest example that tests the key assumption. Try to break
it, change the approach and repeat. Record the conditions under which it
works and where the evidence stops.

For the gift card, try funding a separate wallet with both Cash and Clear
credits. Interrupt the transfer after the mint has processed it. Can the
giver resume without paying twice? A successful recovery gives us a
behavior we need to preserve as the system grows.

**Carry forward** a working example, evidence from the experiment and
the limits we still need to explore.

## 3. Scalability

**What changes when we do this many times, in more places or under pressure?**

Take the working example into the conditions we expect in practice.
Increase the volume, vary the setting and look for work that becomes too
slow, expensive or difficult for people to manage.

One gift can be checked by hand. Imagine 20,000 concert wristbands that
all expire at 11 pm. How many purchases might still be settling? Can the
organizer account for every remaining credit after a restart? How many
exceptions would staff have to investigate the next morning?

**Carry forward** the operating conditions we have tested, the limits we
found and the work people will need to do. The concert is a proposed
test case. Its attendance figure is no claim about current capacity.

## 4. Usability

**Can the people involved accomplish the task and understand the result?**

Watch people use the system in those conditions. Include the person who
starts the task, the people who receive the result and anyone who has to
resolve a problem. Observe where they hesitate, ask for help or make a
reasonable choice that leads to an unexpected outcome.

Can the giver tell a card has been written but still needs funding?
Can the recipient explain what happens to unused credits at expiry?
When the terminal says a payment is pending, does the cashier know
whether to wait or ask for another tap?

**Carry forward** what people actually did, where the experience fell
short and which question to revisit.

## How the loop works

Go back to the phase that can answer the new question. Keep the evidence
that still holds, change the assumption that needs work and repeat the
affected checks as you move forward again.

| Discovery | Return to | Next experiment |
| --- | --- | --- |
| A giver mistakes “card verified” for “ready to spend.” | Usability | Change the message and watch another giver prepare a card. |
| A cashier waits too long for confirmation during the interval. | Scalability | Reproduce the rush across several terminals and measure delays. |
| A large batch exposes a transfer whose outcome cannot be established after a restart. | Feasibility | Isolate one interrupted transfer and prove it can be reconciled safely. |
| A concert organizer asks whether unused credits could support a music charity. | Possibility | Explore a new beneficiary, what attendees would agree to and how the charity could receive value. |

That last discovery can start a new cycle while work on the original
gift continues. One feature may be ready for a usability study while a
related idea is still a sketch.

A pilot usually puts **Scalability** and **Usability** in the foreground.
When someone tries an unexpected use, we can revisit **Possibility** and
test its **Feasibility** while the pilot continues.
[See Cascade in action in the OakGate card pilot](cascade-in-action.md).

A second pilot started with a familiar gesture. A long press in Signal
could select only part of a Credit Key. [Follow that observation from a
phone screen to a Cashu proposal](copying-a-credit-key.md).

## How Cascade complements Agile

**Cascade responds to imagination and possibility. Agile responds to
users and changing requirements.** A team can use both in the same
iteration. Cascade helps the team choose a question worth exploring.
Agile helps it put a small, working change in people’s hands and adapt
to what they learn.

Imagine turning a concert wristband into a gift for a local music
charity. The team could start by showing attendees where unused credits
would go. If attendees ask, “Can I choose the charity?”, that feedback
opens a new possibility. The team can explore what it would take to
support several charities while improving the explanation for the
first event.

## Working across projects

The phase tells us **which question to pursue**. The
[Ecosystem Development Model](ecosystem-development-model.md) helps us
choose **where to work on it**. A single feasibility experiment can take
us from OakGate to Safebox Acorn to Clear and back again. Each project
contributes evidence toward the same question.

**Each project can work in a different phase at the same time.** Even
within one project, the phase belongs to the question we’re asking.
Grove can be improving storage reliability under **Scalability** while
a new OakGate requirement takes upload authorization back to
**Possibility** and **Feasibility**. [See how Grove and Spurline work alongside OakGate](cascade-in-action.md#different-projects-different-phases).

For a short record of an iteration, write down the question, what we
tried, what we observed and which phase we’ll visit next. That makes
the next decision understandable even when the work moves to another
repository.

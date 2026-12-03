# Module 2 · Prototype the Idea Worth Building

## Juno — Prioritization Challenger

**Use case:** 🔍 Insights

### Prototype

- **Live app:** https://juno-logic-check.base44.app/
- **Base44 editor:** https://app.base44.com/apps/6b11a14d95fb2c4a3867370a/editor/preview
- **Source:** https://github.com/grantmcasey/juno-base44

## The Idea

Juno acts as a devil's advocate during product prioritization.

The PM has already prioritized the backlog using their normal process, such as RICE. Juno surfaces evidence, assumptions, and uncertainty that suggest a decision deserves another look.

> **Juno challenges. The PM decides.**

This is primarily an **Insights** use case: Juno's value is making important signals visible that may be buried or inadequately represented in the existing prioritization.

## What It Demonstrates

The prototype tests a simple workflow:

1. A PM reviews an already-prioritized backlog.
2. Juno challenges selected priorities using supporting evidence.
3. Juno distinguishes direct evidence from inference and identifies its uncertainty.
4. The PM evaluates the challenge and keeps responsibility for the decision.

**Testable assumption:** When Juno surfaces overlooked evidence or uncertainty, the PM will reconsider the priority and make a better-supported judgment.

Success does **not** mean the PM agrees with Juno. Success means Juno causes the PM to examine something relevant that wasn't sufficiently considered.

## Show & Swap Debrief

Peer feedback validated the core concept: Juno's role as a challenger, not a decision-maker, was clear without explanation.

The strongest parts were:
- Direct vs. Inferred evidence labels
- Explicit uncertainty
- Evidence that exposed information the RICE score wasn't capturing
- Clear messaging that Juno had not changed the ranking

The biggest gap was also clear:

> **Juno shows how to challenge a decision well, but not yet what happens after the PM decides.**

The next iteration should make **Investigate** open the underlying evidence and give **Agree** a useful next step, while still requiring the PM to make any prioritization change.

Peer testing also raised an open product question: should Juno be a separate destination, or should these challenges appear directly inside the PM's existing planning workflow, such as Jira?

## Key Learning

The idea became stronger when Juno shifted from an **AI prioritizer** to an **AI devil's advocate**.

Prioritization remains the PM's job. Juno provides value by surfacing what the PM may have missed.

> **Juno challenges. The PM decides.**

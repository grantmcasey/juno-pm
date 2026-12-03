# Module 2 · Prototype the Idea Worth Building

## Juno — Prioritization Challenger

**AI use case:** 🔍 Insights

### Links

- **Live prototype:** https://juno-logic-check.base44.app/
- **Base44 editor:** https://app.base44.com/apps/6b11a14d95fb2c4a3867370a/editor/preview
- **Prototype source:** https://github.com/grantmcasey/juno-base44

---

## The Idea

Juno acts as a devil's advocate during product prioritization.

A Product Manager has already prioritized the backlog using the team's normal framework, such as RICE. Juno reviews the existing prioritization and surfaces evidence, assumptions, contradictions, or uncertainty that suggest a decision deserves another look.

Juno does not make the prioritization decision.

> **Juno challenges. The PM decides.**

## User

A Product Manager who owns a defined product area and is accountable for deciding which backlog features engineering should work on next.

The prototype focuses on the moment before sprint planning, when the PM is reviewing an already-prioritized backlog.

## Why This Is an Insights Use Case

Juno's primary value is not automating prioritization or simply helping a PM prioritize faster.

Its value is making something that was buried visible.

Juno surfaces evidence and uncertainty that may not be adequately represented by the PM's existing prioritization framework, then asks the PM to reconsider the decision.

The PM remains responsible for interpreting that information and making the final call.

## Testable Assumption

> When Juno surfaces previously overlooked evidence or uncertainty that challenges an existing priority, the PM will reconsider the decision and make a better-supported judgment.

Success does not require the PM to agree with Juno.

The feature provides value if Juno causes the PM to examine relevant evidence, risk, or assumptions that were not sufficiently considered in the original decision.

## What It Demonstrates

The prototype demonstrates one focused workflow:

1. The PM reviews an existing prioritized backlog.
2. Juno flags a small number of decisions that deserve a second look.
3. Juno explains why it is challenging the decision.
4. Supporting information is distinguished as direct evidence or inference.
5. Juno explicitly identifies what it is uncertain about.
6. The PM evaluates the challenge and retains responsibility for the final prioritization decision.

The prototype intentionally avoids autonomous reprioritization.

---

## Show and Swap Debrief

Peer testing validated that Juno's role was understandable without verbal explanation: Juno challenges the PM's prioritization but does not reorder the backlog or take control of the decision.

The strongest part of the prototype was Juno's ability to explain *why* an existing priority deserved another look. In particular, the SSO example surfaced commercial evidence that was not adequately represented by the existing prioritization score while also acknowledging weaknesses in that evidence.

Several design choices helped make the AI's reasoning inspectable:

- Direct vs. Inferred evidence labels
- Explicit statements of uncertainty
- A clear indication that Juno has not changed the PM's ranking
- "No challenge is not an endorsement" for items Juno does not flag

Peer testing also exposed an important gap:

> **The prototype demonstrates how Juno argues well, but not yet what happens after the PM decides.**

The Agree, Disagree, and Investigate actions need to lead to meaningful next steps without allowing Juno to take over prioritization.

"Investigate" should let the PM inspect the underlying evidence rather than simply trust Juno's summary. "Agree" should allow the PM to revisit the relevant prioritization assumptions or add the challenge to the planning workflow, while leaving any resulting change under the PM's control.

The test also surfaced a broader workflow question that remains open:

> Should Juno be a separate destination, or should its challenges appear inside the tools where PMs already prioritize and plan?

That question is intentionally left unresolved by this low-fidelity prototype.

---

## What I Learned

The most important design decision was defining what Juno should **not** do.

The original concept was closer to an "Evidence-Backed Risk Prioritizer." That framing risked outsourcing one of the Product Manager's most important responsibilities: thinking critically about trade-offs and deciding what the team should build.

The prototype became stronger when Juno shifted from **decision-maker** to **devil's advocate**.

That also clarified the AI use case as **Insights**, rather than Automation.

The human's job is to prioritize.

Juno's job is to surface what the human may have missed.

A successful Juno challenge therefore does not have to change the PM's decision. It should make the reasoning behind that decision stronger.

> **Juno challenges. The PM decides.**

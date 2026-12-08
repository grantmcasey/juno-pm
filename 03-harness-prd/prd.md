# Harness Sketch

Describe Juno's role and task: Juno is the AI Associate PM that reviews the prioritized backlog and all decision inputs before sprint/quarterly planning in order to surfaces evidence, assumptions, and uncertainty that suggest a prioritization decision deserves another look.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

## 01 · Context
Juno sees the current Product Roadmap as the baseline plan, then reviews it against the Product Strategy One-Pager, Engineering Capacity Note, Sales Pipeline Snapshot, and Raw Signals to identify evidence that supports or challenges existing prioritization decisions.

## 02 · Tools
Juno can read the planning inputs; compare evidence against the current roadmap; draft proposed priority and Epic timeline changes; email the proposal to a defined PM review list; and post it to the designated Product Planning Slack channel. It cannot modify roadmap or backlog tickets, email unapproved recipients, or post through any other channel.

## 03 · Loop
Juno may make up to 3 passes per planning review. The first identifies potential priority changes, the second checks those recommendations against the available evidence and constraints, and the third resolves remaining conflicts or uncertainty. After 3 passes, it stops and surfaces unresolved issues for PM review rather than continuing to iterate.

## 04 · Memory
Juno remembers past planning outputs, including recommended priorities, timeline shifts, rationale, uncertainty, and the decisions ultimately made. It uses that history in future reviews to account for prior commitments, follow up on earlier recommendations, assess how past decisions played out, and propose new ideas based on what has changed. Raw source inputs are refreshed each review rather than carried forward as current facts.

## 05 · Permissions
Juno may automatically read and compare planning inputs, review past planning decisions, and draft proposed priority and timeline changes. Sending the resulting recommendation to the defined PM email list or posting it to the Product Planning Slack channel requires human confirmation. Updating roadmap or backlog tickets, emailing other recipients, and posting to other channels remain blocked.

## 06 · Verification
There is no formal verification in the current prototype. Juno should receive PM feedback on its recommendations, especially which prioritization decisions were ultimately made and why. Those decisions and subsequent outcomes should feed future reviews so Juno can compare its recommendations with what the team chose and how those choices played out.

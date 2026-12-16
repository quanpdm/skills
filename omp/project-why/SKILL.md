---
name: project-why
description: Use when a project README or brief needs an evidence-grounded rationale for its audience, need, team or project purpose, intended impact, or success metric.
---

# Writing a Project Why

## Overview

A project’s Why explains why it is worth doing before deciding what to build. Keep user or reader motivations distinct from the team’s project motivation, and ground each claim in supplied evidence.

## When to use

- A project idea needs a rationale for a README, proposal, or brief.
- The audience, unmet need, project purpose, or success signal is unclear.
- User value and the team’s strategic, technical, or learning goal need to be stated separately.

Do not use this skill to define features, technical scope, or delivery milestones. Once the Why is agreed, use `project-what` to derive the What.

## Workflow

1. **Separate facts from gaps.** A product idea is not evidence of a user problem. Note what the partner has actually said, what is a hypothesis, and what remains unknown.
2. **Understand both reasons.** Explore who benefits, what they experience today, and why change matters. Separately ask why the team is pursuing the project now; its reason may be strategic, technical, or educational, even when there are no real users yet.
3. **Identify intended impact.** Ask what observable change would show the project matters. Treat a target as a goal, not a result; never invent a number or claim an outcome has already happened. If the success signal is unknown, leave it “to be defined”; do not infer a metric solely from the team’s project goal.
4. **Resolve the most important gap.** If the partner is open to questions and a missing fact would change the rationale, ask one open question in the partner’s terms and say why it matters. Continue one question at a time. Do not fill an evidence gap with a polished assumption. If the partner declines questions or asks for a draft now, state the confirmed reasons only and mark missing fields “not yet established” or “to be defined.” If the partner explicitly wants speculative brainstorming, put proposed reasons in a separate “Hypotheses to confirm” list, never in the factual Why.
5. **Draft from confirmed facts.** When enough information is available, use the partner’s facts and this compact README-ready structure. A partial draft may include only supported sections; mark unknown fields rather than filling them in:

   ```markdown
   ## Why

   **User / reader side**
   - Who benefits, the supported need, and why it matters, or “not yet established.”

   **Project side**
   - Why the team is pursuing it, including a technical or learning goal when relevant.

   **Success signal**
   - An observable change tied to the intended impact, or “to be defined” if still unknown.
   ```

6. **Check traceability.** Every stated need, motivation, and success signal must come from the partner’s information or be clearly marked as a hypothesis. Keep solution details for the What.

## Quick reference

| Why element | Establish |
| --- | --- |
| User / reader reason | Audience, current experience, unmet need, and why it matters |
| Project reason | Why the team is investing effort now; include learning or technical aims when relevant |
| Success signal | Observable evidence of the intended impact; leave targets open when unknown |

## Common mistakes

- Turning the proposed product into a user need (“we’re building an app, so users need an app”). Ask what is difficult or valuable today.
- Claiming users feel frustrated, excluded, or underserved without evidence. Ask or label it as a hypothesis.
- Writing only the user benefit. Include the team’s project-side motivation, which may be a technical proof or learning goal.
- Inventing a percentage, adoption target, or outcome. State the measure as open until the partner supplies or approves it.
- Putting features, architecture, or milestones in the Why. Reserve those for later sections.

## Example

**Input:** “We want an app that lets readers create serial stories.”

**Known:** The product concept only. Do not claim readers struggle with blank pages or lack a place to share stories. Ask: “What have the intended readers said or experienced that makes creating serial stories worth solving?” Then ask about the team’s reason and success signal if those remain unclear.

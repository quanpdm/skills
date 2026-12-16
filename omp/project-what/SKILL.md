---
name: project-what
description: Use when an agreed project Why needs to be translated into a README or brief defining capabilities, features, technical scope, exclusions, or success checks.
---

# Writing a Project What

## Overview

The What turns an agreed Why into a clear statement of project outcomes and boundaries. The Why is its source: every commitment must be traceable to it or to a decision the partner has confirmed.

## When to use

- A project’s Why has been agreed and the project brief or README needs a What section.
- Capabilities, features, technical scope, exclusions, or success checks need to be made explicit.

If the Why is missing, unsettled, or contradictory, use `project-why` first. Do not use this skill to design architecture or sequence milestones; those are downstream How/planning work.

## Workflow

1. **Require an agreed Why.** If there is no agreed Why, do not draft a What, even if the partner asks for one; direct them to `project-why` and agree the rationale first. If the Why is unsettled or contradictory, do not draft or label a provisional What; ask one focused question to resolve it. Proceed only when the source is accepted.
2. **Trace each item.** Record its source or status:
   - **Derived:** directly follows from an outcome in the agreed Why.
   - **Confirmed:** explicitly supplied or approved by the partner.
   - **Proposed — needs approval:** a plausible way to meet the Why, but not established as a requirement.
   - **Open:** not decided or not supported by the available information.

   Keep section membership strict: Core capabilities may contain Derived or Confirmed outcomes. Features, Technical scope, and Out of scope contain only Confirmed decisions. Success checks may state a Derived intended outcome, but an unapproved measure or target stays “To be defined.” Put every Proposed item only under Open decisions, never under a canonical What heading, even with a Proposed label.
3. **Separate capability from feature.** A capability states an outcome the project must enable; a feature is a concrete behavior that may deliver it. Keep the capability grounded in the Why. Treat implementation choices as proposals until confirmed.
4. **Set technical scope carefully.** Include only approved platform, system, data, infrastructure, or operational boundaries. Do not infer a web app, API, database, vendor, architecture, or tech stack from the user problem. Candidate technical options are not approved scope; list them only under Open decisions. If no boundary is given, mark it Open and leave design for the How.
5. **State exclusions and success honestly.** Put only partner-confirmed exclusions in Out of scope; silence is not an exclusion, and a proposed exclusion belongs under Open decisions. Derive success checks from the Why’s intended impact, but use only approved measures, baselines, targets, and timeframes. Otherwise mark them “To be defined.”
6. **Resolve consequential gaps.** Ask one focused question at a time when an answer would change the project’s scope or success. If the partner requests a draft before deciding, write only grounded or confirmed content, use Open markers for empty sections, and list candidate features, technical options, or exclusions under Open decisions. Never place any proposal inside Features, Technical scope, Out of scope, or Success checks, even when it has a Proposed label.
7. **Use a README-ready structure.** Mirror the project’s needed sections without adding a roadmap:

   ```markdown
   ## What

   ### Core capabilities
   - [Derived / Confirmed] Outcome — source: [Why or partner decision].

   ### Features
   - [Confirmed] ... / Open if no behavior is approved.

   ### Technical scope
   - [Confirmed] ... / Open if no boundary is approved.

   ### Out of scope
   - [Confirmed exclusion] ... / Open if no exclusion is approved.

   ### Success checks
   - [Derived intended outcome] ...; measure, baseline, target, or timeframe “To be defined” unless approved.

   ### Open decisions
   - [Proposed — needs approval] Candidate features, technical options, or exclusions; none is a commitment until approved.
   ```

8. **Review the contract.** Confirm that accepted capabilities serve the Why, features implement a capability, each technical boundary and exclusion was actually approved, and no proposed or open item reads like a commitment.

## Quick reference

| Section | Include | When unknown |
| --- | --- | --- |
| Core capabilities | Outcomes directly tied to the Why | Ask or mark Open |
| Features | Confirmed behaviors that support a capability | Mark Open; put candidates under Open decisions |
| Technical scope | Explicitly approved boundaries, not architecture | Mark Open; put candidates under Open decisions and defer design to How |
| Out of scope | Explicitly confirmed exclusions only | Mark Open; put candidate exclusions under Open decisions |
| Success checks | Approved measures tied to intended impact | Mark To be defined; do not invent targets |

## Common mistakes

- Treating a plausible feature as a requirement. Keep Features to confirmed behaviors; list candidates only under Open decisions.
- Turning an outcome into an assumed product flow. A need for book discovery does not prove the library has an API, availability feed, or preference data.
- Writing technical choices into scope without approval. “Technical scope” records boundaries; architecture and stack belong in How.
- Filling Out of scope with every unmentioned feature. Record only explicit exclusions.
- Inventing percentages, baselines, or deadlines. Use To be defined until the partner approves a measure and target.
- Copying the Why into What without translating it into outcomes and boundaries. Keep a source link for every accepted item.
- Adding milestones to the What. Keep delivery order in a separate planning section.

## Example

**Agreed Why:** Library patrons spend too long browsing and leave without books that interest them; staff repeat similar recommendation conversations. Success signal is not yet defined.

- **Core capability — Derived:** Help patrons find an interesting book with less browsing; support the staff-effort goal. Both outcomes trace to the Why.
- **Features — Open:** No concrete behaviors have been confirmed.
- **Technical scope — Open:** The Why does not establish catalog access, an API, or a platform.
- **Out of scope — Open:** No exclusions have been confirmed.
- **Success checks — To be defined:** Agree on how to observe faster discovery and reduced repeated staff effort; do not invent a percentage or deadline.
- **Open decision — Proposed:** Asking patrons for interests and suggesting titles is one possible discovery flow; confirm it before adding it to Features.

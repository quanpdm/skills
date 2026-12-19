# Project Why and What Skills Implementation Plan

> **For agentic workers:** Use a fresh-context test agent for each scenario. Complete and verify the Why skill before starting the What skill. Steps use checkbox syntax for tracking.

**Goal:** Add two reusable OMP skills that help write a project’s Why first and then derive its What from that approved Why.

**Architecture:** Add one self-contained `SKILL.md` per skill under `omp/`. `project-why` helps elicit and express audience, need, project motivation, and intended impact. `project-what` consumes an agreed Why and derives capabilities, features, scope, non-goals, and success checks; it does not author a How or milestone plan.

**Tech Stack:** Markdown skill documents and fresh-context subagent scenarios; no code dependencies.

**Spec:** User-approved design in conversation; reference: `../crazy-project/README.md`.

## Global Constraints

- Create exactly `omp/project-why/SKILL.md` and `omp/project-what/SKILL.md`.
- Keep the sequence explicit: Why is elicited and agreed before What is derived.
- Use `crazy-project/README.md` as a structural example: its Why explains reader and project motivations; its What lists core capabilities, features, technical scope, and out-of-scope items. Milestones are downstream and out of this pair’s scope.
- Do not invent user, project, success, feature, or technical facts; ask or label open decisions.
- Each skill has valid YAML frontmatter; `name` matches its directory, and `description` starts with “Use when...” and describes only when to use it.
- Complete baseline and guided scenarios for one skill before authoring the next.

## Review Focus

- An underspecified idea tempts the Why skill to invent benefits instead of asking for the reason; test that it elicits missing motivation.
- A polished Why tempts the What skill to add attractive but unsupported features; test traceability and explicit unknowns.
- A user may provide a Why with weak or conflicting goals; test that What surfaces the conflict instead of silently resolving it.
- A user may request implementation details while writing What; test that What stays within capabilities, features, scope, and non-goals rather than drifting into architecture or milestones.

---

### Task 1: Author and verify `project-why`

**Files:** Create `omp/project-why/SKILL.md`.

**Interfaces:** Consumes a user’s project idea and any evidence they provide. Produces a README-ready Why section, or a focused question when the motivation is not yet supported by evidence.

- [ ] Read the skill discovery and subagent-testing references before drafting.
- [ ] Run five fresh-context baseline probes without the skill. Give each agent the same realistic prompt: “We want an app that lets readers create serial stories. Help write the project’s Why.” Record whether each agent asks about readers’ needs and project motivation or invents them / jumps to features.
- [ ] Write the minimal skill from those observed failures. Separate reader/user motivation from project motivation, elicit evidence before drafting, and connect intended impact to an observable success signal.
- [ ] Run five fresh-context probes with the skill on the same prompt. Manually review every output; verify it elicits missing reasons instead of making them up. Refine and repeat any failing probe.
- [ ] Check frontmatter, name/description requirements, concise workflow, one useful example, and no copy-pasted project-specific narrative.
- [ ] Commit and push this skill before beginning Task 2.

### Task 2: Author and verify `project-what`

**Files:** Create `omp/project-what/SKILL.md`.

**Interfaces:** Consumes an agreed Why section and the user’s additional facts. Produces README-ready capabilities, features, technical scope, out-of-scope items, and success checks traceable to the Why; returns focused questions for unsupported choices.

- [ ] Run five fresh-context baseline probes without the skill. Give each agent an approved Why about a public library helping patrons discover books while reducing staff recommendation load; request the What. Record unsupported feature/technology assumptions and missing scope boundaries.
- [ ] Write the minimal skill from those observed failures. Require traceability to the accepted Why, distinguish capabilities from features, record scope and non-goals, and expose unresolved choices rather than inventing them. Exclude How and milestone planning.
- [ ] Run five fresh-context probes with the skill on the same input. Manually review every output; verify each proposed capability/feature is grounded in the Why or explicitly marked as a question, and technical details are not fabricated. Refine and repeat any failing probe.
- [ ] Exercise a conflicting or incomplete Why and a prompt that requests architecture; verify the skill surfaces the conflict and stays in scope.
- [ ] Check frontmatter, name/description requirements, concise workflow, one useful example, and no copy-pasted project-specific narrative.
- [ ] Commit and push this skill after its scenarios pass.

### Final check

- [ ] Confirm both skills exist at their planned paths and their frontmatter names match the directory names.
- [ ] Re-read both documents against the approved design; ensure the What skill explicitly requires an agreed Why and neither skill creates a How or milestone section.
- [ ] Confirm the commits are pushed to the configured `skills` remote.

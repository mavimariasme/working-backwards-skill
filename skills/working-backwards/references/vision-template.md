# Vision Document Template

The Working Backwards skill produces exactly one output: a **Vision Document**, saved as `vision.md`. There is no PRF or other intent format.

Pick the profile that matches the engagement type chosen at the start of the session. Write the whole document in the customer's chosen working language (English, Spanish, or Portuguese), but keep the filename `vision.md`.

- **Workshop profile (1-day or 2-day)** — a small, single-use-case vision whose MVP fits the timebox. Use for a time-boxed AI-DLC workshop.
- **Production profile** — a full vision plus a realistic MVP, following the AWS AI-DLC Vision Document guide. Use for a production project.

For brownfield in either profile, add the brownfield blocks at the end.

---

## Workshop Profile (1-day or 2-day AI-DLC workshop)

Keep it to roughly one page. The point of a workshop is to build something real in the time available, so the MVP must be finishable in the day(s) and the full vision stays light.

```markdown
# [Customer Name] — AI-DLC Workshop Vision

**Engagement:** [1-day / 2-day] workshop   **Date:** [today]   **Type:** Greenfield | Brownfield

## Selected Use Case

- **Use Case Name:** [from Stage 3]
- **Context:** [purpose, current state, and — brownfield — what the system does today, from Stage 1]
- **Why this use case:** [from Stage 3]
- **Discarded alternatives:** [use case — why not, from Stage 3]

## Problem Statement

[Expanded Today Statement from Stage 2 — current situation and pain, from the user's perspective.]

## Target Users

- [Role/team from Stage 1]
- [Role/team from Stage 1]

## Success Vision

[The 12-month narrative from Stage 4 — the future state as if it already exists.]

## Success Criteria

| Metric | Baseline | Target | Measured how |
|---|---|---|---|
| [from Stage 5] | [baseline or "TBD"] | [target] | [method] |
| [from Stage 5] | [baseline or "TBD"] | [target] | [method] |
| [from Stage 5] | [baseline or "TBD"] | [target] | [method] |

## MVP Scope — what we will build in the workshop

### In scope (fits the [1 / 2]-day timebox)

- [Feature — the happy path only]
- [Feature]

### Out of scope (future / full vision)

| Excluded feature | Reason deferred | Target phase |
|---|---|---|
| [feature] | [why it can wait] | [Phase 2/3/TBD] |

## Open Questions

- [ ] [Anything undecided — becomes a Requirements Analysis clarifying question]
- [ ] [Open question]
```

---

## Production Profile (production project)

Follows the AWS AI-DLC Vision Document guide. Separate the full (aspirational) vision from the MVP (the smallest thing that delivers value) — mixing them causes scope creep.

```markdown
# [Project Name] — Vision Document

**Date:** [today]   **Type:** Greenfield | Brownfield   **Target release:** [from North Star timeline]

## Executive Summary

[3-5 sentences: what it is, who it serves, the business problem it addresses, and the measurable expected outcome. From Stage 2 + Stage 5.]

## Business Context

### Problem Statement
[The specific business problem. Concrete, not "improve efficiency." From Stage 2.]

### Business Drivers
[Why now? Market, competitive, regulatory, or internal pressures.]

### Target Users and Stakeholders

| User Type | Description | Primary Need |
|---|---|---|
| [from Stage 1] | [who they are] | [what they need] |

### Business Constraints
[Budget, regulatory, policy, or timeline boundaries that are non-negotiable.]

### Success Metrics

| Metric | Current State | Target State | Measurement Method |
|---|---|---|---|
| [from Stage 5] | [baseline] | [goal] | [how measured] |

## Full Scope Vision

### Product Vision Statement
[One sentence or short paragraph: the long-term aspirational state. From Stage 3/4.]

### Feature Areas
[For each area, from Stage 6a:]

#### Feature Area: [Name]
- **Description:** [what this area covers]
- **Key Capabilities:** [capability; capability; capability]
- **User Value:** [why it matters]

### Integration Points
- [System/Service] — [purpose of integration]

### User Journeys (Full Vision)
[2-3 end-to-end journeys at full maturity, from Stage 4.]

## MVP Scope

### MVP Objective
[1-2 sentences: the single most important thing the MVP must prove or deliver.]

### MVP Success Criteria
- [ ] [Testable criterion]
- [ ] [Testable criterion]

### Features In Scope (MVP)

| Feature | Description | Priority | Rationale for Inclusion |
|---|---|---|---|
| [from Stage 6b] | [brief] | Must Have | [why it cannot be deferred] |

### Features Explicitly Out of Scope (MVP)

| Feature | Reason for Deferral | Target Phase |
|---|---|---|
| [from Stage 6c] | [why it can wait] | [Phase 2/3/TBD] |

### MVP Constraints and Assumptions
- **Assumption:** [statement] — **Risk if wrong:** [consequence]
- **Accepted Limitation:** [what is intentionally limited and why]

## Risks and Dependencies

### Key Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| [from Stage 7] | High/Med/Low | High/Med/Low | [strategy] |

### External Dependencies
- [Dependency] — [Owner] — [Status]

### Open Questions
- [ ] [from Stage 7 — becomes a Requirements Analysis clarifying question]
```

---

## Brownfield Additions (either profile)

Add these where they fit (the Workshop profile can fold them into Selected Use Case and MVP Scope; the Production profile adds them under Business Context and MVP Scope).

```markdown
### Current State
[One paragraph: what the system does today. From Stage 1.]

### What Must NOT Change
[Existing components, APIs, schemas, or data the new work must not touch. From Stage 6d.
This is the most important brownfield input — it keeps AI-DLC from destabilizing working parts.]

| Item (service / API / schema / data) | Why it must stay unchanged |
|---|---|
| [item] | [reason] |
```

---

## Technical Context Addendum (optional, from Stage 8)

Append only if the customer chose to note technical decisions during the session. The full `tech-env.md` is still produced separately by the `tech-env` skill.

```markdown
## Technical Context (preliminary — full tech-env.md to follow)

- **Project type:** Greenfield / Brownfield
- **Languages / frameworks:** [required; prohibited]
- **Cloud / deployment model:** [provider; serverless / containers / other]
- **Compliance / security:** [SOC 2 / HIPAA / PCI-DSS / GDPR / internal / none specific]
- **Example code available:** [yes — where / no]
- **Brownfield — off-limits:** [APIs, schemas, services that must not change]
```

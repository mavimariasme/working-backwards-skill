# Vision Document Examples

Worked examples of the Vision Document this skill produces, one per engagement type. They are grounded in the AWS AI-DLC "writing-inputs" docs, which are the source of truth: https://github.com/awslabs/aidlc-workflows/tree/v1/docs/writing-inputs

Pick the example that matches the **engagement type** (Step 1) and the **project type** (greenfield/brownfield, Step 3) chosen at the start of the session. Show it to the customer so they see the shape and depth to aim for, then fill in their own content using `../vision-template.md`.

| Engagement type     | Project type | Example file                     | Based on                                             |
| ------------------- | ------------ | -------------------------------- | ---------------------------------------------------- |
| 1-day workshop      | Greenfield   | `vision-1day-workshop.md`        | Adapted (thin slice) from the AWS minimal CalcEngine vision |
| 2-day workshop      | Greenfield   | `vision-2day-workshop.md`        | AWS minimal CalcEngine vision (verbatim)             |
| Production project  | Greenfield   | `vision-prod-project.md`         | AWS full CalcEngine vision (verbatim)                |
| 1–2 day workshop    | Brownfield   | `vision-brownfield-workshop.md`  | AWS minimal brownfield vision (verbatim)             |

## Greenfield vs brownfield

- The **greenfield** examples (CalcEngine) start from nothing — the MVP is the whole system.
- The **brownfield** example (a returns-and-refunds module on an existing OrderFlow platform) adds a required **Current State** section and a **What Must Not Change** section. For a brownfield *production* project, use the production structure in `../vision-template.md` plus those brownfield blocks.

## Scope grows with the timebox

The 1-day, 2-day, and production greenfield examples are the same product (CalcEngine) at three scope sizes. Compare their "Features In Scope" lists:

- **1-day:** basic arithmetic only — one thin, finishable slice.
- **2-day:** adds trigonometry, logarithms, statistics, combinatorics, and API tiers.
- **Production:** the full feature areas, full-vision user journeys, and a long-term roadmap.

A workshop MVP must be finishable inside the timebox. When in doubt, cut toward the 1-day shape.

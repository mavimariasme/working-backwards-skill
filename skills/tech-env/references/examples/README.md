# Technical Environment (tech-env.md) Examples

Worked examples of the `tech-env.md` this skill produces, one per engagement type. They are grounded in the AWS AI-DLC "writing-inputs" docs, which are the source of truth: https://github.com/awslabs/aidlc-workflows/tree/v1/docs/writing-inputs

Pick the example that matches the **engagement type** (Step 1) and the **project type** (greenfield/brownfield, Step 3) chosen at the start of the session. Show it to the team so they see the shape and depth to aim for, then produce their own document using `../tech-env-structure.md`.

| Engagement type     | Project type | Example file                       | Based on                                              |
| ------------------- | ------------ | ---------------------------------- | ----------------------------------------------------- |
| 1-day workshop      | Greenfield   | `tech-env-1day-workshop.md`        | Adapted (trimmed) from the AWS minimal CalcEngine tech-env |
| 2-day workshop      | Greenfield   | `tech-env-2day-workshop.md`        | AWS minimal CalcEngine tech-env (verbatim)            |
| Production project  | Greenfield   | `tech-env-prod-project.md`         | AWS full CalcEngine tech-env (verbatim)               |
| 1–2 day workshop    | Brownfield   | `tech-env-brownfield-workshop.md`  | AWS minimal brownfield tech-env (verbatim)            |

## Greenfield vs brownfield

- The **greenfield** examples (CalcEngine) define the starting point — every stack choice is open.
- The **brownfield** example (a returns module on an existing TypeScript/Node OrderFlow platform) pins the **existing stack as the baseline** and records **what to add, keep unchanged, and not introduce**, with example code pulled from the existing codebase. For a brownfield *production* project, use the Comprehensive format in `../tech-env-structure.md` plus the brownfield sections.

## Detail grows with the timebox

The 1-day, 2-day, and production greenfield examples are the same project (CalcEngine) at three levels of detail:

- **1-day (Minimal):** one short prohibited list, security basics, and one code example — just enough to start building.
- **2-day (Minimal):** the fuller minimal format — more prohibited entries, a property-based testing tool, and an endpoint + function + test example.
- **Production (Comprehensive):** required/permitted/prohibited language and library tables, cloud service allow/disallow lists, architecture and API standards, full security requirements with a compliance framework, a test strategy with CI/CD gates, and multiple code examples.

For a workshop, keep the stack lean and default to the Minimal format. Reserve the Comprehensive format for production projects.

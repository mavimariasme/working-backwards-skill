# AI-DLC Input Skills for Kiro

Two [Kiro](https://kiro.dev) agent skills that prepare the two input documents
[AWS AI-DLC](https://github.com/awslabs/aidlc-workflows) reads before it starts
building: a **Vision Document** (`vision.md`) and a **Technical Environment
Document** (`tech-env.md`). Instead of handing the AI model a blank page, you run
a guided, conversational session that produces a validated document AI-DLC uses
as the starting point for its Inception and Construction phases.

Both skills are facilitation guides: Kiro drives the conversation, asks one
question at a time, challenges vague answers, and synthesizes what it hears into
a finished document.

> **Note:** This is sample code, for non-production usage. You should work with
> your security and legal teams to meet your organizational security, regulatory,
> and compliance requirements before deployment.

## The two skills

### `working-backwards`

Facilitates an Amazon [Working Backwards](https://www.aboutamazon.com/news/workplace/an-insider-look-at-amazons-culture-and-processes)
session and produces a single `vision.md`. It runs the five Working Backwards
stages — Listen, Define, Invent, Refine, Test — then adds scope and risk
definition, so the output captures the problem, the chosen use case, the success
vision, measurable success criteria, MVP scope (features in and out), and risks
and open questions.

### `tech-env`

Guides an engineering team through a `tech-env.md` — the technical counterpart to
the Vision Document and a binding reference during AI-DLC's Construction phase. It
covers the stack, cloud service allow/disallow lists, architecture and API
patterns, security and compliance constraints, a testing strategy, and working
example code for an endpoint, a function, and a test. For brownfield projects it
auto-detects the existing stack from the codebase and config files before asking.

## How the documents feed AI-DLC

Each section of the two documents drives a specific AI-DLC stage. The Vision
Document gives AI-DLC the *what* and *why*; the Technical Environment Document
gives it the *how* and the hard constraints. Together they let AI-DLC start on
day 1 without an extended round of clarifying questions or assumptions that cause
rework.

```
vision.md      ──┐
                 ├──►  AI-DLC  (Inception → Construction)
tech-env.md    ──┘
```

## What each session adapts to

Both skills ask the same framing questions up front and tailor their depth and
scope accordingly:

- **Working language** — English, Spanish, or Portuguese. The whole session and
  the final document are produced in the chosen language; the filenames
  (`vision.md`, `tech-env.md`) stay unchanged.
- **Engagement type** — a 1-day workshop (very small scope), a 2-day workshop
  (small scope), or a production project (full scope). This sizes the MVP and sets
  how lean or comprehensive the documents are.
- **Greenfield or brownfield** — brownfield adds a current-state summary, a "what
  must not change" list, and keep/migrate/remove rules; for `tech-env` it also
  triggers auto-detection of the existing stack.

## Repository structure

```
skills/
├── working-backwards/
│   ├── SKILL.md                        # Facilitator instructions for the session
│   └── references/
│       ├── vision-template.md          # Vision Document template (workshop + production profiles)
│       └── examples/                   # Worked vision.md examples, one per engagement type
│           ├── README.md
│           ├── vision-1day-workshop.md
│           ├── vision-2day-workshop.md
│           ├── vision-prod-project.md
│           └── vision-brownfield-workshop.md
└── tech-env/
    ├── SKILL.md                        # Facilitator instructions for the session
    └── references/
        ├── tech-env-structure.md       # tech-env.md skeleton (Minimal + Comprehensive formats)
        └── examples/                   # Worked tech-env.md examples, one per engagement type
            ├── README.md
            ├── tech-env-1day-workshop.md
            ├── tech-env-2day-workshop.md
            ├── tech-env-prod-project.md
            └── tech-env-brownfield-workshop.md
```

Each skill is a self-contained folder: a `SKILL.md` with YAML frontmatter (`name`
and `description`) and the facilitator body, plus a `references/` folder holding
the output template and worked examples. The worked examples are grounded in the
AWS AI-DLC [`writing-inputs`](https://github.com/awslabs/aidlc-workflows/tree/v1/docs/writing-inputs)
docs, which are the source of truth.

## Usage

1. Make the skills available to Kiro by copying the `working-backwards` and
   `tech-env` folders into your Kiro skills directory (for example
   `~/.kiro/skills/` for all workspaces, or `.kiro/skills/` inside one workspace).
2. Start a session by asking Kiro to run it, for example:
   - "Run a Working Backwards session" / "Help me write a vision.md"
   - "Help me prepare a tech-env.md"

   Each skill's `description` also lets Kiro activate it automatically when you
   describe the matching task.
3. Answer the questions. Kiro produces the document in your chosen language and
   asks you to review and approve it.
4. Save the approved output as `vision.md` and `tech-env.md` at your project root,
   then run AI-DLC.

Run `working-backwards` first to define *what* you are building, then `tech-env`
to define *how* — the `tech-env` session can read an existing `vision.md` for
context.

## References

- AWS AI-DLC workflows — https://github.com/awslabs/aidlc-workflows
- AI-DLC input-writing guides (source of truth for the examples) —
  https://github.com/awslabs/aidlc-workflows/tree/v1/docs/writing-inputs
- Kiro — https://kiro.dev

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This sample is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file.

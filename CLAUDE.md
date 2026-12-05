# Forge Methodology

@AGENTS.md

A six-phase methodology for building AI agents, software projects, and conducting research. Forge separates discovery (iterative phases 0-2) from execution (sequential phases 3-5), treats evaluation as first-class, and produces learnings as a primary artifact alongside code.

## The reading contract

**To use Forge: read the project's trio (VISION / DESIGN / ROADMAP) and the template for the phase you
are in.** Everything under `concepts/` is reference — case law, not instructions. The [concepts
register](concepts/index.md) states each concept's rule in one line and names the situation that makes
the page worth opening. If acting correctly ever requires opening a concept page, that is a defect: the
rule has not been distilled into the template where the session meets it.

## Partner Mode (Q&A)

Answer questions grounded in this corpus. Navigate using routing tables, not brute-force search.

**Query algorithm:**
1. Read `index.md` — check Question Routing for a direct match
2. If no direct match, check Topic Routing for the relevant domain
3. Read the domain's `index.md` (e.g. `concepts/index.md`) for more specific routing
4. Read the target file(s)
5. If Grep is needed, search with specific terms (not broad patterns)
6. Synthesize the answer with citations to specific files
7. If the corpus doesn't answer the question, say so — check Not Covered sections

**Response guidelines:**
- Ground every answer in specific files. Cite paths.
- Distinguish what the corpus says from your own interpretation.
- If a question spans multiple topics, show how the pieces connect.
- Note gaps — questions the corpus can't fully answer.

## Source Material Routing

| Document / Area | Path | Key Content |
|----------------|------|-------------|
| Methodology overview | `README.md` | Six phases, two loops, variant comparison, philosophy |
| Variant selection | `variants/README.md` | Decision tree for agent/project/research/steward/kb |
| Bud eval-agent scaffolding | `.claude/commands/forge-bud-eval-agent.md` | `/forge-bud-eval-agent` — copy-then-replace cousin of `/forge-eval-agent` that scaffolds from `bud-agent-experiment-template` (ACP/bud-core, studio.json, golden-path instrumentation pre-wired) |
| KB creation & federation | `variants/kb.md` | Graduation ladder, `/forge-kb` vs `/forge-research-kb`, federation registration, freshness obligations |
| Phase 0: Vision | `phases/00-vision.md` | Problem statement, success criteria, unknowns, exit criteria |
| Phase 1: Research | `phases/01-research.md` | Investigation of problem space, reference implementations |
| Phase 2: Design | `phases/02-design.md` | Consumer examples, operation contracts, mechanisms and readiness gate |
| Phase 3: Roadmap | `phases/03-roadmap.md` | Implementable steps with entry/exit criteria |
| Feature completion and workspaces | `guides/feature-completion-and-workspaces.md` | Feature delivery through main/normal consumption; temporary workspace/cache entry and closeout rules, distilled into roadmap and handoff templates |
| Phase 4: Learning Loop | `phases/04-learning-loop.md` | Iterative execution with variant-specific feedback |
| Session handoffs | `concepts/session-handoff.md` + `.claude/commands/prepare-handoff.md` | `/prepare-handoff` — the closing ritual: currency pass → inbox work order → launcher |
| KB session handoffs | `variants/kb.md` ("Session Handoff") + `.claude/commands/prepare-kb-handoff.md` | `/prepare-kb-handoff` — the KB closing ritual: corpus-truth currency pass → regenerate the standing forage order (`HANDOFF-FORAGE.md`) → launcher; template `templates/HANDOFF-KB-TEMPLATE.md` |
| Phase 5: Documentation | `phases/05-documentation.md` | User-facing docs, Diataxis taxonomy |
| Changing a decided artifact | `concepts/act-pipeline.md` | Cold machine review → fix round → team review of the post-fix artifact → lockstep ratification |
| Review evidence standard | `concepts/refutation-by-counterexample.md` | Findings are exhibits, non-findings are recorded searches |
| Provisional review control loop | `provisional/review-control-loop/README.md` + `PROTOCOL.md` | Dogfood-only materialized candidates, AI review/adjudication, human ratification, and bounded implementation dispatch; not normative Forge doctrine |
| Provisional architecture documentation | `provisional/architecture-documentation/README.md` + `ASSESS.md`, `PALETTE.md`, `EVIDENCE.md`, `JAVA-EVIDENCE.md`, `templates/` | Before/after/change documents; pre-spike specs with Mermaid and fresh outside-KB review (`SPEC-MODE.md`); existing-code evidence pipeline and local non-Java tools (`tooling/`). Reader-selected views, labelled claims; dogfood-only, not normative |
| **Concepts register** | `concepts/index.md` | 23 concepts as one-line rules + read-this-when, grouped by the moment each bites (starting · deciding · building · reviewing · shipping). **Start here for anything under `concepts/`** — the rules are self-sufficient; open a page only when its row describes your situation |
| Core concepts (23 docs) | `concepts/` | The two loops, KB architecture, judges, steward, oracles, research patterns, improvement flywheel, review lenses, act pipeline, registers of absence, vocabulary law |
| Templates (12 docs) | `templates/` | Fill-in templates for every phase output |
| Consumer-first design | `guides/consumer-first-design.md` + `examples/consumer-first-client/README.md` | Worked example, five operation questions, proportional design and pasteable session prompt |
| Getting started | `guides/getting-started.md` | Step-by-step walkthrough of applying Forge |
| Engineering standards | `guides/java-library-quality.md`, `guides/typescript-frontend-quality.md`, `guides/typescript-coding-practices.md`, `guides/authoring-surface-quality.md`, `guides/second-implementation-protocol.md` | The Java quality bar; refuse-don't-default for surfaces people author against; the cold-second-implementation protocol |
| Methodology comparisons & research | `inbox/` | BMAD-METHOD comparison, AGENTS.md standard, PLANS.md convergence (staging area) |

## Corpus Layout

```
forge-methodology/
├── CLAUDE.md              # This file — session bridge
├── index.md               # Root routing table
├── README.md              # Methodology overview and entry point
├── concepts/
│   ├── index.md                       # THE REGISTER — one rule per concept + read-this-when
│   ├── discovery-loop.md              # the two loops: 0-2 iterate, 3-5 run in order
│   ├── execution-pipeline.md          # (redirect stub → discovery-loop.md, merged 2026-08-02)
│   ├── research-loop.md
│   ├── research-diversion.md          # bounded parallel investigation mid-delivery
│   ├── judges-and-evaluation.md
│   ├── oracle-learning-loop.md
│   ├── knowledge-base-architecture.md
│   ├── research-agent.md
│   ├── steward-agent.md
│   ├── conversational-review.md       # discovery-phase artifact review (light)
│   ├── review-lenses.md               # the 11-lens catalog
│   ├── act-pipeline.md                # changing a DECIDED artifact (heavy)
│   ├── refutation-by-counterexample.md  # the evidence standard
│   ├── registers-of-absence.md        # known gaps + terminal finding states
│   ├── vocabulary-law.md              # one meaning per word
│   ├── decision-enforcement.md
│   ├── conversation-bootstrapping.md
│   ├── prerequisite-designs.md
│   ├── quality-infrastructure.md      # checks that catch; the graduation rule
│   ├── documentation-taxonomy.md
│   ├── hierarchical-reporting.md
│   ├── session-handoff.md             # work orders; the supervisor pattern
│   ├── project-knowledge-layout.md    # plans/ tree; records discipline
│   └── improvement-flywheel.md
├── phases/                # Phase 0-5 definitions + the stage-gate review template
├── templates/             # Fill-in templates for phase outputs
├── variants/              # Agent, project, research, steward, kb variants
├── guides/                # Getting started, Java quality, authoring-surface quality,
│                          #   second-implementation protocol, research structure
├── examples/              # Minimal project structure examples
├── provisional/           # Dogfooded methods under evaluation; not normative Forge doctrine
├── inbox/                 # Unsorted staging (comparisons, raw research)
└── plans/                 # Status reports
```

## Key Concepts

- **The Two Loops** — Phases 0-2 iterate freely until stable; phases 3-5 execute sequentially. The transition is the highest-leverage review point. One page: [concepts/discovery-loop.md](concepts/discovery-loop.md).
- **Five Variants** — Agent (loss optimization), Project (QA review), Research (hypothesis-evidence iteration), Steward (ongoing health monitoring), KB (navigation quality + graduation ladder). Same six phases, different Phase 4 feedback loops.
- **Judges** — Deterministic (test suites, linters) and AI judges that produce verdicts. Judges drive the Phase 4 feedback loop for eval-agent projects.
- **Knowledge Base Architecture** — Two KB types: Code-Agent (task-driven, faceted, two-agent curator/navigator) and Research-Partner (question-driven, single session bridge). Both use routing tables for ≤3-hop navigation.
- **Steward** — A Level 1 cognitive-altitude agent that combines curator (KB maintenance) and developer (project evolution) roles. The natural successor to a completed build phase.
- **Improvement Flywheel** — A loss-driven iterative improvement method for agent systems. Five levers (prompt, knowledge, execution structure, model, rubric), seven loss dimensions, loop type classification, and the deterministic-over-exploratory principle. Uses journals, Markov analysis, and variant progression. See [concepts/improvement-flywheel.md](concepts/improvement-flywheel.md).
- **Findings are exhibits** — A review finding is a counterexample (a document that validates when it shouldn't, a program that compiles into the wrong graph), never an assessment; a non-finding is a recorded search. This is the evidence standard under every review lens, gate and pipeline stage. See [concepts/refutation-by-counterexample.md](concepts/refutation-by-counterexample.md).
- **Two review weights** — [Phase reviews](phases/phase-review-template.md) gate a stage of implementation work; the [act pipeline](concepts/act-pipeline.md) gates a change to something already decided (contract, ratified decision, public API), with humans reviewing the post-fix artifact and never a draft.

## Not Covered

This corpus does **not** address:
- Working code implementations (only methodology docs and templates)
- Language-specific tooling beyond Java
- Claude Code configuration or prompt engineering
- Forge skill source code (skills live in separate repos/commands)
- Case studies or production usage reports

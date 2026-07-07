# Engineering Discipline Skills

**16 model-agnostic skills that make AI coding assistants build production-quality software.**

These are [Agent Skills](https://code.claude.com/docs/en/skills) — markdown instruction files that AI coding tools load automatically when their domain comes up. Together they form one coherent engineering system covering security, deployment, architecture, databases, testing, performance, UX, and AI engineering itself.

They work with **Claude Code** out of the box, and the content is plain markdown — portable to Cursor, Codex, Windsurf, or any tool that reads an `AGENTS.md` / rules file.

## Why these exist

AI models write plausible code fast. Plausible is not the same as correct, secure, or shippable — and the gap shows up exactly where demos don't look: race conditions, tenant isolation, migrations, empty states, rollbacks. These skills encode the disciplines that close that gap, so quality comes from the **process**, not from whichever model you happen to use this month.

Three design principles run through every skill:

1. **Blocking gates** — "do not proceed until X holds", not vague advice. The skill tells the model when to stop.
2. **Failure-mode-first** — each skill catalogs how things actually break (the IDOR, the N+1, the enqueue-inside-a-rollback) and checks for those, not textbook theory.
3. **The evidence rule** — a claim of "secure / tested / deployed / fast" requires command output, a demonstrated behavior, or a test — never "should be fine".

Skills cross-reference each other by name, so invoking one pulls in its neighbors when relevant.

## The skills

### Build
| Skill | What it enforces |
|---|---|
| [architecture-design](architecture-design/SKILL.md) | Boundaries drawn from what changes together, one-way dependencies, modular-monolith default, 5-line ADRs |
| [system-design](system-design/SKILL.md) | Numbers before patterns, a 6-step scaling ladder, honest caching/queue/failure-mode rules |
| [database-design](database-design/SKILL.md) | The schema defends its own invariants; exact decimals for money; append-only financial data; concurrency strategies; safe migrations |
| [api-contract-design](api-contract-design/SKILL.md) | Contract-first endpoints, uniform error envelopes, idempotency keys, evolution without breaking clients |
| [code-quality](code-quality/SKILL.md) | Correct > honest > changeable > consistent > clever; error-handling discipline; the duplication rule; 3-pass reviews |
| [product-ux-quality](product-ux-quality/SKILL.md) | The Five States rule (loading/empty/error/partial/overflow on every screen), forms, mobile, accessibility — the gap between "works" and "product" |

### Verify
| Skill | What it enforces |
|---|---|
| [testing-strategy](testing-strategy/SKILL.md) | Test-budget priority (money → authz → golden paths → regression pins), real-DB integration tests, flaky-test policy |
| [threat-model-security](threat-model-security/SKILL.md) | The "somebody else's data" test, 5 security gates, sink-grepping review procedure, secrets hygiene |
| [performance-improvement](performance-improvement/SKILL.md) | No optimization without a measurement; the N+1/index hunting order; caching as last resort |
| [root-cause-debugging](root-cause-debugging/SKILL.md) | Hypothesis-driven debugging loop; fix the mechanism, not the symptom; incident triage order |

### Ship
| Skill | What it enforces |
|---|---|
| [deployment-safety](deployment-safety/SKILL.md) | Every deploy verifiable and reversible; expand→migrate→contract; mandatory post-deploy verification |
| [observability-readiness](observability-readiness/SKILL.md) | Every incident answerable in 4 questions; structured logs + correlation IDs; the 3 day-one alerts |
| [release-readiness](release-readiness/SKILL.md) | **The umbrella**: a 7-gate go/no-go review orchestrating all other skills before anything reaches real users |

### AI
| Skill | What it enforces |
|---|---|
| [ai-build-quality](ai-build-quality/SKILL.md) | Getting quality out of **any** AI model: spec packaging, blast-radius-calibrated verification, the classic AI failure modes to hunt in review |
| [ai-engineering](ai-engineering/SKILL.md) | Shipping LLM-powered features: structured output + validation, RAG done honestly, evals as non-negotiable, cost/latency budgets, injection-aware design |
| [ai-agent-design](ai-agent-design/SKILL.md) | Building agents: tool design, permission cages tiered by blast radius, context management, multi-agent restraint, agent evals |

## Install

### Claude Code (recommended)

Copy the skill folders into your **global** skills directory so they load in every project:

```bash
git clone https://github.com/05-deepak-patidar/claude-skills.git
cd claude-skills
mkdir -p ~/.claude/skills
cp -R */ ~/.claude/skills/
```

Or install into a **single project** (shared with teammates via git):

```bash
mkdir -p .claude/skills
cp -R path/to/claude-skills/*/ .claude/skills/
```

That's it — no build step, no config. Claude Code discovers them on the next session.

### Other AI tools (Cursor, Codex, Windsurf, …)

The skills are plain markdown. Two options:

- Paste the relevant `SKILL.md` content into the tool's rules file (`.cursorrules`, `AGENTS.md`, custom instructions) for the domains you care about.
- Or reference them on demand: "follow the rules in `claude-skills/database-design/SKILL.md` while designing this schema."

Nothing in the content is tool- or model-specific by design.

## Use

Skills activate two ways:

- **Automatically** — each skill's frontmatter `description` tells the assistant when to load it. Say "design the schema for orders" and `database-design` kicks in; say "is this ready to launch?" and `release-readiness` runs its 7 gates.
- **Explicitly** — invoke by name in Claude Code: `/threat-model-security`, `/release-readiness`, etc.

Suggested habits:

- Run `/release-readiness` before any launch or client handoff — it's the umbrella that sweeps everything else.
- Run `/threat-model-security` after building any auth, payment, or multi-tenant feature.
- Point your AI assistant at `ai-build-quality` when you're *delegating* work to it — it defines how tasks should be packaged and verified.

## Customize

These skills are opinionated defaults, not laws. To adapt them:

- Edit any `SKILL.md` — it's just markdown with a small YAML frontmatter (`name` must match the folder; `description` controls auto-triggering).
- Add project-specific conventions to your project's `CLAUDE.md` / `AGENTS.md` rather than forking a skill — skills carry the universal discipline, the project file carries your local rules.
- Add your own skill: create `<skill-name>/SKILL.md` with the same frontmatter shape. Keep it under ~60 lines of dense, checkable rules — checklists and gates, not essays.

## Skill file format

```markdown
---
name: skill-folder-name
description: What it covers + the trigger phrases that should load it.
---

# Title

Rules, gates, and checklists…
```

## License

MIT — use, share, and adapt freely.

# 🛠️ Engineering Discipline Skills

**24 battle-tested, model-agnostic skills that turn any AI coding assistant into a disciplined senior engineer.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Skills](https://img.shields.io/badge/skills-24-orange.svg)](#the-skills)
[![Works with Claude Code](https://img.shields.io/badge/Claude%20Code-native-8A2BE2)](https://code.claude.com/docs/en/skills)
[![Portable](https://img.shields.io/badge/Cursor%20·%20Codex%20·%20Windsurf-portable-lightgrey)](#other-ai-tools-cursor-codex-windsurf-)

AI models write plausible code fast. **Plausible is not correct, secure, or shippable** — and the gap hides exactly where demos don't look: race conditions, tenant isolation, migrations, refund edge cases, empty states, rollbacks. These skills encode the disciplines that close that gap, so quality comes from your **process**, not from whichever model you're running this month.

```bash
git clone https://github.com/05-deepak-patidar/claude-skills.git
cp -R claude-skills/*/ ~/.claude/skills/        # done — active in every Claude Code session
```

⭐ **If this saves you one production incident, it earned the star.**

## Why this repo is different

Most "best practices" content — and most AI output — is vague advice: *"handle errors properly", "write good tests", "consider security"*. Vague advice doesn't change behavior, human or AI. Every skill here is built on three mechanics instead:

| Mechanic | What it means |
|---|---|
| 🚧 **Blocking gates** | *"Do not proceed until X holds"* — the skill tells the assistant when to **stop**, not just what's nice to have |
| 💥 **Failure-mode-first** | Each skill catalogs how things *actually* break — the IDOR, the N+1, the enqueue-inside-a-rollback, the webhook that arrives twice — and hunts those specifically |
| 🧾 **The evidence rule** | A claim of "secure / tested / deployed / fast" requires command output, a demonstrated behavior, or a test — never *"should be fine"* |

And it covers ground that's thin or missing everywhere else: **multi-tenant isolation as a checklist, money-movement engineering, spec-writing before code, safe legacy changes, privacy as buildable requirements, and getting reliable output from AI models themselves.** The 24 skills cross-reference each other by name — invoke one and it pulls in its neighbors when relevant.

## The skills

### 📐 Define & Design
| Skill | The discipline |
|---|---|
| [requirements-to-spec](requirements-to-spec/SKILL.md) | Vague idea → one-page falsifiable spec. Find the job behind the feature request; slice to a walking skeleton; non-goals prevent scope creep |
| [architecture-design](architecture-design/SKILL.md) | Boundaries drawn from *what changes together*; one-way dependencies; modular-monolith default; 5-line ADRs |
| [system-design](system-design/SKILL.md) | Numbers before patterns; a 6-step scaling ladder; honest caching, queue, and failure-mode rules |
| [database-design](database-design/SKILL.md) | The schema defends its own invariants; exact decimals for money; append-only financial data; concurrency strategies; safe migrations |
| [api-contract-design](api-contract-design/SKILL.md) | Contract-first endpoints; uniform error envelopes; idempotency keys; evolution without breaking clients |

### 🔨 Build
| Skill | The discipline |
|---|---|
| [code-quality](code-quality/SKILL.md) | Correct > honest > changeable > consistent > clever; error-handling rules; the duplication rule; 3-pass reviews |
| [legacy-code-changes](legacy-code-changes/SKILL.md) | Comprehension before modification; characterization tests; Chesterton's Fence; strangler over rewrite; the AI rewrite-bias antidote |
| [saas-multi-tenancy](saas-multi-tenancy/SKILL.md) | Scoping that fails **closed**; the two-tenant test; context leaks in background jobs; tenant lifecycle; noisy neighbors |
| [payments-and-money](payments-and-money/SKILL.md) | Idempotent money movement; append-only ledgers; reconciliation as a scheduled job; webhook chaos; refund state machines |
| [product-ux-quality](product-ux-quality/SKILL.md) | The Five States rule (loading/empty/error/partial/overflow on **every** screen); forms; mobile; accessibility — "works" vs "product" |

### 🔍 Verify
| Skill | The discipline |
|---|---|
| [testing-strategy](testing-strategy/SKILL.md) | Test-budget priority: money → authz → golden paths → regression pins; real-DB integration tests; flaky-test policy |
| [threat-model-security](threat-model-security/SKILL.md) | The "somebody else's data" test; 5 security gates; sink-grepping review procedure; secrets hygiene |
| [performance-improvement](performance-improvement/SKILL.md) | No optimization without a measurement; the N+1/index hunting order; caching as **last** resort |
| [root-cause-debugging](root-cause-debugging/SKILL.md) | Hypothesis-driven debugging loop; fix the mechanism, not the symptom; stabilize-first incident triage |

### 🚀 Ship & Operate
| Skill | The discipline |
|---|---|
| [deployment-safety](deployment-safety/SKILL.md) | Every deploy verifiable **and** reversible; expand→migrate→contract; mandatory post-deploy verification |
| [observability-readiness](observability-readiness/SKILL.md) | Every incident answerable in 4 questions; structured logs + correlation IDs; the 3 day-one alerts |
| [change-hygiene](change-hygiene/SKILL.md) | Commits as units of undo; PRs sized for real review; revert-first culture; AI mega-commit prevention |
| [dependency-discipline](dependency-discipline/SKILL.md) | The adoption review; pin everything; upgrade small-and-often; CVE triage by reachability; supply-chain paranoia |
| [docs-and-runbooks](docs-and-runbooks/SKILL.md) | READMEs measured in clone-to-running minutes; ADRs; runbooks written calm, read panicked; docs as AI leverage |
| [data-privacy-compliance](data-privacy-compliance/SKILL.md) | PII as liability; the data map; deletion as a **built** capability; GDPR/DPDP readiness as engineering requirements |
| [release-readiness](release-readiness/SKILL.md) | 🎯 **The umbrella**: a 7-gate go/no-go review orchestrating every other skill before anything reaches real users |

### 🤖 AI Engineering
| Skill | The discipline |
|---|---|
| [ai-build-quality](ai-build-quality/SKILL.md) | Getting quality out of **any** AI model: spec packaging, blast-radius-calibrated verification, the classic AI failure modes to hunt in review |
| [ai-engineering](ai-engineering/SKILL.md) | Shipping LLM features: structured output + validation, RAG done honestly, evals as non-negotiable, cost/latency budgets, injection-aware design |
| [ai-agent-design](ai-agent-design/SKILL.md) | Building agents: tool design as the real interface, permission cages tiered by blast radius, context management, multi-agent restraint, agent evals |

## Install

### Claude Code (native)

**Global** — active in every project on your machine:

```bash
git clone https://github.com/05-deepak-patidar/claude-skills.git
mkdir -p ~/.claude/skills
cp -R claude-skills/*/ ~/.claude/skills/
```

**Per-project** — committed to the repo, shared with your whole team:

```bash
mkdir -p .claude/skills
cp -R path/to/claude-skills/*/ .claude/skills/
```

No build step, no config. Claude Code discovers them on the next session.

**Pick-and-choose**: each skill is a self-contained folder — copy only the ones you want.

### Other AI tools (Cursor, Codex, Windsurf, …)

Every skill is plain markdown with zero tool-specific syntax — that's deliberate:

- Paste the relevant `SKILL.md` content into your tool's rules file (`.cursorrules`, `AGENTS.md`, custom instructions), or
- Reference on demand: *"follow the rules in `claude-skills/payments-and-money/SKILL.md` while building this checkout flow."*

## Use

Skills activate two ways:

- **Automatically** — each skill's frontmatter `description` tells the assistant when to load it. Say *"design the schema for orders"* → `database-design` kicks in. Say *"is this ready to launch?"* → `release-readiness` runs its 7 gates.
- **Explicitly** — invoke by name in Claude Code: `/threat-model-security`, `/release-readiness`, `/requirements-to-spec` …

**High-leverage habits:**

| When | Run |
|---|---|
| Before writing any code for a new feature | `/requirements-to-spec` |
| After building auth, payments, or anything multi-tenant | `/threat-model-security` |
| Before any launch or client handoff | `/release-readiness` |
| When delegating a task to an AI model | point it at `ai-build-quality` |
| Inheriting a codebase you didn't write | `/legacy-code-changes` |

## Customize

These are opinionated defaults, not laws:

- **Edit freely** — each skill is markdown + tiny YAML frontmatter (`name` must match the folder; `description` controls auto-triggering).
- **Project conventions** go in your project's `CLAUDE.md`/`AGENTS.md`, not in a forked skill — skills carry the universal discipline; the project file carries your local rules.
- **Add your own**: create `<skill-name>/SKILL.md` in the same shape. Keep it dense — gates and checklists, not essays. See [CONTRIBUTING.md](CONTRIBUTING.md) for the quality bar.

```markdown
---
name: skill-folder-name
description: What it covers + the trigger phrases that should load it.
---

# Title

Rules, gates, and checklists…
```

## Contributing

Found a failure mode these skills miss? A gate that's wrong in practice? PRs and issues welcome — the bar is in [CONTRIBUTING.md](CONTRIBUTING.md). The short version: real failure modes over textbook theory, checkable rules over adjectives, and every claim must be something an assistant can actually verify.

## License

[MIT](LICENSE) — use, share, adapt, and ship freely. If it helped, a ⭐ helps others find it.

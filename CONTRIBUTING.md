# Contributing

Contributions are welcome — the goal is for this to be the most useful set of engineering-discipline skills anywhere, and that takes more eyes than one.

## What makes a good contribution

**Improvements to existing skills:**
- A real failure mode a skill misses (best contributions — tell the war story in the PR).
- A gate that's wrong or impractical in real use — with what happened when you followed it.
- Sharper wording: same rule, fewer words, more checkable.

**New skills** must clear a higher bar:
- The domain is **underserved** — not already covered by a existing skill, and not something with excellent, easily-found treatments online.
- It's **universal** — useful across languages/frameworks/models. Tool-specific guidance (a specific cloud, a specific framework) belongs in that tool's own skills, not here.
- It follows the house style (below).

## House style — the three mechanics

Every skill here is built on:

1. **Blocking gates** — "do not proceed until X holds". Tell the assistant when to *stop*, not just what's nice.
2. **Failure-mode-first** — catalog how things actually break, and check for those. Real incidents beat textbook theory.
3. **The evidence rule** — every "done/secure/tested/fast" claim must be verifiable by command output, a test, or a demonstrated behavior.

Writing rules:

- **Dense.** Target 40–60 lines of content. Checklists and rules, not essays. If a paragraph doesn't change what the assistant *does*, cut it.
- **Checkable over adjectival.** "Every list endpoint paginates from day one" — yes. "APIs should be well-designed" — no.
- **Model- and tool-agnostic.** No syntax or claims specific to one AI model, provider, or IDE.
- **Cross-reference siblings by name** (`see deployment-safety`) where disciplines connect.
- Frontmatter: `name` matches the folder; `description` states what it covers **plus the trigger phrases** that should auto-load it — the description is what routing decisions are made on, so write it carefully.

## Skill file shape

```markdown
---
name: skill-folder-name
description: What it covers + trigger phrases ("use when …", quoted keywords).
---

# Title

One-paragraph thesis: the core principle, stated with an opinion.

## Gates / rules / checklists…

## Anti-patterns to refuse
```

## Process

1. Fork, branch, make the change.
2. One skill (or one coherent improvement) per PR — reviewability rules apply to this repo too (`change-hygiene`).
3. In the PR description: what gap this closes, and where the rule comes from (incident, experience, source).
4. Test it: load the skill in an actual AI coding session and confirm it changes behavior the way you intended. Say in the PR that you did.

## What gets declined

- Vague advice ("consider security implications").
- Duplication of an existing skill's territory (improve that skill instead).
- Vendor/tool-specific content.
- Skills that are essays — length without checkability.

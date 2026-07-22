# LLM Council

**A structured second opinion for engineering decisions — before you write the code.**

![Format: SKILL.md](https://img.shields.io/badge/format-SKILL.md-8A2BE2)
![Works with: any LLM](https://img.shields.io/badge/works%20with-any%20LLM-blue)

LLM Council convenes an internal "council" of distinct senior-engineer personas — an Architect, a Pragmatist, a Skeptic, an Operator, and more — that analyze a problem from genuinely different angles, argue with each other, adversarially attack the leading answer, and then synthesize a single, defensible recommendation plus a verifiable implementation plan.

It exists to fix the failure mode of asking one model one question and getting one confident answer with no way to tell if it's any good. Instead of a single perspective, you get the trade-offs made visible, the objections surfaced _before_ they become bugs, and a plan whose every step has a real check.

---

## Not just for Claude

This is a plain-Markdown methodology, not an application. The file happens to be a `SKILL.md` — the native format for [Anthropic's Agent Skills](https://docs.claude.com) — but **the content is model-agnostic and tool-agnostic.** The only Claude-specific part is the YAML frontmatter at the top, which just tells Claude Code _when_ to auto-load the skill. Everywhere else, ignore the frontmatter and use the body as a system prompt, a rules file, or pasted context.

The ideas underneath — proportional effort, multiple adversarial lenses, verify-don't-assert, an honest self-critique pass, and plans with observable checks — transfer to **any capable model or coding agent.**

---

## Why it's useful

Single-model answers have three recurring problems this skill is built to counter:

- **One perspective, no signal.** A lone answer might be great or might be mid, and you can't tell. The council makes reasonable disagreement explicit, so you see _where_ the decision is actually contested.
- **Confident, stale facts.** Models will happily assert a library's current API, a vendor's pricing, or a rate limit from training data that's months out of date. The skill treats any load-bearing external fact as something to **verify against primary sources**, not recall.
- **Rubber-stamped plans.** "Then wire it up and confirm it works" is not a plan. Every step here carries a concrete check — a test that passes, a command whose output you can read, a behavior you can observe.

It's deliberately **proportional**: a small question gets a few sentences; only an expensive, hard-to-reverse decision (a data model, a migration, an auth flow, a build-vs-buy call) earns the full ceremony.

---

## The council

Each member is a lens, not a costume — convene only the ones a given problem needs.

| Lens                  | Owns                                                              | Asks                                                                  |
| --------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------- |
| **Architect**         | Structure & boundaries                                            | What's the smallest design that survives the next three requirements? |
| **Pragmatist**        | Shipping                                                          | What's the 20% that gets 80%, and what can we delete?                 |
| **Skeptic**           | Failure modes                                                     | How does this break in production, and what's the blast radius?       |
| **Operator**          | Life after deploy                                                 | How does whoever's on call debug this at 2am?                         |
| **Domain Specialist** | The specific domain (payments, auth, concurrency, ORM semantics…) | What constraint would the generalists miss?                           |
| **Researcher**        | "What does reality actually say?"                                 | Which of these 'known' facts is actually still true?                  |

You can add a bespoke lens for a given problem (e.g. a _Cost Modeler_ for unit economics).

---

## How it works

The skill runs a checklist — drawn from **proportionally**, not as a rigid march:

1. **Frame** — scan the actual codebase for ground truth, then state the real decision and your assumptions.
2. **Candidate approaches** — 2–4 genuinely distinct options with their core trade-offs.
3. **Research the unknowns** — verify any load-bearing external fact against primary sources.
4. **Deliberation** — the lenses give sharp, load-bearing takes and disagree where they genuinely would.
5. **Adversarial pass** — attack the leading answer: strongest position, biggest hidden flaw, what everyone missed.
6. **Verdict** — one recommendation, why it won, residual risks, deferred scope. On expensive calls, it stops here for your input.
7. **Implementation plan** — ordered steps, each with a real check and rollback notes for anything irreversible.
8. **Persist the decision** _(optional)_ — a terse ADR-style record so the next session builds on it instead of re-litigating.

A full worked example (a caching decision, run end-to-end) lives at the bottom of [`SKILL.md`](./SKILL.md).

---

## Quick start

The whole skill is a single file: [`SKILL.md`](./SKILL.md). Pick the path for your tool.

### Claude Code / Claude apps (native)

Drop the folder into your skills directory and it loads automatically when a decision warrants it:

```bash
# project-scoped
mkdir -p .claude/skills
cp -r llm-council .claude/skills/

# or user-level, to use it everywhere
cp -r llm-council ~/.claude/skills/
```

### Cursor

Add the body of `SKILL.md` (skip the frontmatter) to your project rules — `.cursor/rules/llm-council.md` or a `.cursorrules` file.

### Codex CLI / OpenAI agents

Paste the body into your `AGENTS.md` (or equivalent context file), or hand it to the model at the start of a session.

### Windsurf

Add it to your workspace rules — `.windsurfrules` or the Rules panel.

### GitHub Copilot

Append the body to `.github/copilot-instructions.md`.

### Any chat model (ChatGPT, Gemini, Llama, DeepSeek, …)

Paste the body of `SKILL.md` as a custom/system instruction, or just drop it at the top of a conversation and say: _"Use this council process on the following decision."_

> Only `SKILL.md` is needed to run the skill. This `README.md` is for humans browsing the repo.

---

## When to reach for it

**Good fits** — decisions where being wrong is expensive:

- "Should I put a cache in front of this API, and where?"
- "Optimistic locking or a version column for this concurrent update?"
- "Is this the right data model, or will it fight me in three months?"
- "Build this ourselves or adopt library X?"
- "Here's my planned migration — what am I not seeing?"

**Poor fits** — the skill will (and should) stay out of the way:

- One-line factual lookups.
- Tasks where the approach is already decided and you just want the code written.
- Anything trivial or easily reversible.

---

## Design notes & honest limitations

A word of intellectual honesty, since it affects how much weight to give the output: a single model role-playing several personas has **less genuine diversity than several independent models would.** The lenses share one underlying set of blind spots, and the "adversarial pass" is self-critique, not truly independent review — the skill says so plainly rather than pretending otherwise.

What it _does_ reliably buy you is structured, forced re-examination: it makes trade-offs explicit, drags objections into the open, and refuses to let a plan skate by without checks. That's a real improvement over a single unstructured answer. But if you're facing a genuinely make-or-break call, the honest next step is to actually fan the same prompt out to **separate models** and compare — the personas approximate that, they don't replace it.

---

## Credits

The council concept and the peer-review/adversarial round are adapted from [Andrej Karpathy's LLM Council](https://github.com/karpathy) idea — dispatch a question to multiple advisors, have them critique each other, then synthesize. This project is an **engineering-focused, single-agent adaptation**: tuned for coding and architecture decisions, grounded in live research rather than training-data recall, and honest about what a single reasoner can and can't simulate.

## Contributing

Issues and PRs welcome — especially new lenses, sharper failure-mode prompts, and integration notes for other agents. Because the whole skill is one Markdown file, changes are easy to review and easy to test: run it on a real decision and see if the flow holds.

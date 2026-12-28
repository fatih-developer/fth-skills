---
name: fth-decision-log
description: "Keep a running log of the taste and design decisions made during implementation that the user's prompt did not specify, and report them at the end as a table of Decision, Other options considered, and Why, with the highest-impact decisions first. Use when the user asks to see the choices you made on your own, the decisions that were not in the prompt, or the alternatives you considered; when building a feature, page, API, or document from a loose brief; also for Turkish requests like 'kendi verdiğin kararları listele', 'promptta olmayan kararlar', 'hangi seçenekleri düşündün'."
---

# Decision Log

While implementing, keep a running list of the taste and design decisions that the prompt left open. At the end, give the user a table so they can see what you chose for them and change it cheaply.

Based on this prompt pattern: *"While implementing this, keep a running list of the taste and design decisions you run into that weren't in my prompt. Output them for me at the end, along with the other options you considered for each one."*

## What counts as a decision

Log a decision when **all** hold:

- **Not in the prompt:** the user, the repository rules, or an existing design system did not already decide it.
- **Real alternatives existed:** at least one other option was reasonable, and you can name it.
- **Visible or lasting:** it changes what the user sees, how the thing behaves, or what is hard to change later.

Typical decisions: naming, file and module layout, data shape, API surface, library choice, default values, error and empty-state behavior, copy and tone, visual details (spacing, color use, layout), what to leave out.

Do **not** log: choices dictated by the prompt or by repo conventions, forced choices with no real alternative, mechanical details (variable names inside a function, import order), or decisions you made and then reverted.

## While working

Add an entry the moment you make the choice, while the alternatives are still fresh. Reconstructing them at the end produces invented alternatives.

```
DECISION LOG (running)
- [impact: high] Decision: … | Options: …; … | Why: …
- [impact: low]  Decision: … | Options: … | Why: …
```

Keep it in your working notes, or in the task ledger if `@memory-ledger` is active (one line per decision; do not duplicate it in both). Do not show the running log after every step.

**Impact** is how much the user would care if the choice were wrong:

| Impact | Meaning |
|---|---|
| high | Changes behavior, the public surface, data, or the look a user notices; costly to reverse |
| medium | Noticeable, but easy to change later |
| low | Taste detail; most users would not ask |

If a high-impact decision is genuinely uncertain and expensive to reverse, ask before committing to it instead of only logging it.

## At the end

Report the log with the final result, sorted by impact (high first, then the order they were made):

| Decision | Other options considered | Why |
|---|---|---|
| Paginate the list with a "Load more" button | Infinite scroll; numbered pages | Keeps the footer reachable and the scroll position stable |

Rules for the table:

- **Decision** states what was chosen, specifically enough to find in the result.
- **Other options considered** lists only options you actually weighed, separated by semicolons. Never pad with options you did not consider.
- **Why** is one short reason tied to this project (the audience, an existing pattern, a constraint), not a generic virtue ("cleaner", "best practice").
- Write the table in the user's language.

### Size it to the task

| Logged decisions | Report |
|---|---|
| 0 | One line: "No decisions beyond the prompt." |
| 1-3 | A short list or a small table |
| 4-10 | The full table |
| More than 10 | The 10 highest-impact rows, then one line: "N smaller decisions (…) not listed; ask to see them." |

Never skip the report because it is short; the user asked for it.

## Guardrails

- The log describes choices; it is not a request for approval. Do not stop work to present it unless a decision needs the user (see above).
- Be honest about the reason. If a choice was a guess or a default, say so ("No signal either way; picked the repo's existing pattern").
- Do not log decisions to look thorough. A short honest table is better than a long one.

Worked example: `references/EXAMPLES.md`.

## Scope vs Related Skills

| Need | Skill |
|---|---|
| Keep decisions, status, and failed approaches for handover between instances | `@memory-ledger` |
| Ask the questions that change the outcome before building | `@ask-first-act-later` |
| Surface and verify assumptions before starting | `@assumption-checker` |
| Post-task retrospective across six dimensions | `@agent-reviewer` |

## 🔗 Next Steps & Handoffs

<!-- BEGIN GENERATED: handoffs (generated from the ecosystem workflow map by build_ecosystems.py — do not edit by hand) -->
**Ecosystem:** `@ecosystem-orchestration` — Agent Orchestration.

**Direct handoffs:**
- `@memory-ledger` — The task will be handed to another instance and the decisions must survive.

**Handoff contract:** pass results to the next skill through an inline *Handoff* block in your reply with the fields `skill`, `workflow`, `created_at`, `inputs`, `summary`, and `next` (the handoff contract of `@ecosystem-orchestration`). If a next skill is not installed, continue with its step from the ecosystem map, or install it with `npx skills add fatih-developer/fth-skills --skill <name>` after the user agrees.
<!-- END GENERATED: handoffs -->

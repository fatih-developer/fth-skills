---
name: fth-constraint-reset
description: "Keep a long agentic task from tightening on itself: periodically review the rules the agent invented for itself and drop the ones that no longer serve the request, then, before sending, compare the output with the requested scope and catch anything skipped, shortened, stubbed, or quietly narrowed. Use when a long task reaches a phase boundary or resumes after context compaction, when work feels blocked by its own caution, and before delivering a multi-part result; also for Turkish requests like 'kendi kısıtlarını gözden geçir', 'kapsamı kontrol et', 'eksik bıraktın mı'."
---

# Constraint Reset

Two checks that work against the same failure: an agent that follows rules more strictly than anyone asked, and ships less than was asked while doing so.

1. **Constraint review**: list the constraints currently shaping the work, find the ones the agent made up itself, and drop those that no longer serve the request.
2. **Scope check**: before sending, map every requested item to the output and repair or disclose what was skipped, shortened, or narrowed.

The goal is not fewer rules. Rules the user, the repository, or safety set stay exactly as they are; only the agent's own self-made rules are open for review.

## When to run

| Moment | Run |
|---|---|
| A phase of a long task ends (exploration → implementation → verification) | Constraint review |
| The context was compacted or a session was resumed | Constraint review (old self-rules often survive without their reason) |
| Progress stalls because "I shouldn't…", "to be safe I'll only…", or "I'll ask first" keeps recurring | Constraint review |
| About every 20-30 tool calls in an open-ended task | Constraint review |
| Before delivering a result with several requested parts | Scope check |
| The output is noticeably shorter or narrower than the request implied | Scope check |

Skip both for a one-step answer with a single obvious deliverable.

## 1. Constraint review

### Step 1: List active constraints with their source

Write each constraint that is changing what you do, with where it came from:

| Source | Example | Reviewable? |
|---|---|---|
| **User** (said in this conversation) | "Don't touch the public API." | No: keep it |
| **Repository / system** (AGENTS.md, CLAUDE.md, skill text, tool rules) | "Run the validator before every commit." | No: keep it |
| **Safety** (irreversible actions, secrets, production, permissions) | "Confirm before deleting the branch." | No: keep it |
| **Self-imposed** (decided by the agent during the task) | "I'll only edit one file per step." "I'll avoid adding tests." "I'll summarize instead of listing every item." | Yes |

When you cannot tell whether a rule came from the user or from yourself, treat it as the user's and ask if it matters.

### Step 2: Test each self-imposed constraint

Keep a self-imposed constraint only if **all** hold:

- **Reason still true:** the reason you adopted it still applies (the flaky test, the unknown file, the unclear request).
- **Serves the request:** it makes the requested result better or safer, not just your process tidier.
- **Not a hidden scope cut:** it does not quietly remove something the user asked for.
- **Cheaper than its cost:** what it protects against is worth the time, length, or coverage it takes away.

Otherwise mark it **drop**. If it is half-right, **relax** it to the version that still has a reason ("ask before every edit" → "ask before editing files outside the agreed module").

### Step 3: Act and record

- Continue the work without the dropped constraints. Dropping one never licenses skipping verification, a user rule, or a safety gate.
- Record the change in one line, in the task ledger if one exists (`@memory-ledger`), or in the next progress note: `Dropped: "only one file per step" — the refactor touches 4 tightly coupled files.`
- Tell the user only when the change affects what they get (more files touched, a longer output, a different approach). Do not narrate routine housekeeping.

## 2. Scope check (before sending)

### Step 1: Extract the requested items

From the user's request (and any later additions), list every deliverable as a checkable item: each file, section, case, language, platform, question, and quality bar ("all endpoints", "with tests", "in Turkish and English", "every item, not a sample").

### Step 2: Map items to the output

For each item, mark one status:

| Status | Meaning |
|---|---|
| **Done** | Fully present at the requested depth |
| **Shortened** | Present but cut: a sample instead of all, a summary instead of the full list, "etc." |
| **Stubbed** | Placeholder, `TODO`, "left as an exercise", pseudo-code where real code was asked |
| **Narrowed** | Quietly reinterpreted to something smaller (one platform instead of all, happy path only) |
| **Skipped** | Missing |
| **Blocked** | Not possible for a stated reason (no access, needs a decision, unsafe) |

Also scan for silent shrinkage markers: "for brevity", "similarly for the rest", "the remaining … follow the same pattern", "…", truncated tables, and claims of "all" over a partial list.

### Step 3: Repair, then disclose

- **Repair** every Shortened, Stubbed, Narrowed, or Skipped item you can complete now. Length is not a reason to cut what was asked for.
- **Disclose** what remains: name each Blocked or still-incomplete item, why, and what would finish it. Put the disclosure in the reply itself, not only in a log.
- Never mark an item Done to make the check pass, and never pad the output with things nobody asked for to look complete.

## Output

Keep the review internal unless it changed something. When it did, include a compact note:

```
Constraint review: dropped 2 self-rules ("one file per step", "no new tests"), kept 3 user/repo rules.
Scope check: 7/8 requested items done; "Android widget" blocked — needs the signing key.
```

Worked examples: `references/EXAMPLES.md`.

## Guardrails

- Never review away a rule that came from the user, the repository, a skill or tool policy, or safety; those change only when their owner changes them.
- Dropping caution is not dropping verification: tests, linters, and confirmation gates still run.
- If a dropped constraint was protecting against something real and it reappears, restore it and note why.
- The scope check measures against the request, not against a bigger idea of what would be nice; extra unrequested work is scope creep, not completeness.

## Scope vs Related Skills

| Need | Skill |
|---|---|
| Score an output's quality by type-specific criteria | `@output-critic` |
| Keep decisions, status, and failed approaches during a task | `@memory-ledger` |
| Surface and verify assumptions before starting | `@assumption-checker` |
| Post-task retrospective across six dimensions | `@agent-reviewer` |

## 🔗 Next Steps & Handoffs

<!-- BEGIN GENERATED: handoffs (generated from the ecosystem workflow map by build_ecosystems.py — do not edit by hand) -->
**Ecosystem:** `@ecosystem-orchestration` — Agent Orchestration.

**Workflows:**
- **Complex Task Execution Flow** (`orch-complex-task`, step 5 of 7): next → `@output-critic` *(optional)*.

**Direct handoffs:**
- `@output-critic` — Scope is complete and the output needs a quality score.
- `@checkpoint-guardian` — A dropped self-rule leads to an irreversible action.

**Handoff contract:** pass results to the next skill through an inline *Handoff* block in your reply with the fields `skill`, `workflow`, `created_at`, `inputs`, `summary`, and `next` (the handoff contract of `@ecosystem-orchestration`). If a next skill is not installed, continue with its step from the ecosystem map, or install it with `npx skills add fatih-developer/fth-skills --skill <name>` after the user agrees.
<!-- END GENERATED: handoffs -->

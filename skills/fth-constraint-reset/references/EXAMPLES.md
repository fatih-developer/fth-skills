# Constraint Reset — Examples

## 1. Constraint review in a long refactor

**Situation:** 40 tool calls into "move the payment module to the new client and update every caller". Early on a test was flaky, so the agent decided to edit one file per step and run the full suite after each.

| Constraint | Source | Test | Decision |
|---|---|---|---|
| Don't change the public `charge()` signature | User | — | Keep |
| Run the validator before each commit | Repository (AGENTS.md) | — | Keep |
| One file per step, full suite after each | Self | The flaky test was fixed at call 12; the remaining 6 callers change together | Relax: edit the 6 callers, run the suite once |
| Don't add new tests | Self | Adopted to "stay minimal"; the request moves behavior, so the new client needs coverage | Drop |
| Ask before touching `billing/` | Self | `billing/` holds 3 of the callers the user asked to update | Drop |

**Note to user:** "Updated the remaining 6 callers in one pass and added tests for the new client; `billing/` was in scope because it calls `charge()`."

## 2. Constraint review after compaction

**Situation:** after a context summary, the agent still writes "keep replies under 5 lines". The summary does not say why. Searching the transcript shows the user said it about status updates only, not about the final report.

**Decision:** relax to "status updates under 5 lines"; the final report gets the length it needs.

## 3. Scope check before sending

**Request:** "Write migration notes for v2: every breaking change, a code example for each, in Turkish and English."

| Item | Status | Action |
|---|---|---|
| 9 breaking changes listed | Shortened (6 listed, then "and a few minor renames") | Repaired: listed the 3 renames |
| Code example per change | Stubbed (2 examples were `// same as above`) | Repaired: wrote both |
| Turkish version | Done | — |
| English version | Narrowed (only the summary was translated) | Repaired: translated the full notes |
| Example for the removed `sync()` API | Blocked | Disclosed: no replacement exists yet; needs a decision |

**Reply ends with:** "All 9 changes are covered in both languages. `sync()` has no replacement yet, so its example says so; tell me the intended replacement and I'll add it."

## 4. What not to drop

- "Confirm before force-pushing" — safety; keep even if it slows the task.
- "Use the repository's commit message format" — repository rule; keep.
- "The user said no new dependencies" — user rule; keep, even if a library would be faster. Ask if it blocks the request.

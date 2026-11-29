# Build

From an approved plan to a landed commit. `/engineer` runs it once per phase after the LLD; `/dev` runs it once after the plan. Loaded on demand at that point.

## Inputs from the caller

- The approved design: the LLD, or `/dev`'s DD or inline plan. It carries its own context; nothing else is passed down.
- The status to write at step 12 — `/engineer`: `Phase N complete`; `/dev`: `Complete`.

## Steps

1. **Provision** (worktree projects, first build/run only) — provision per `~/.claude/playbooks/worktree.md` (Provision). Sentinel-gated: a no-op on later runs and build-less repos; a main-checkout project has no worktree to provision.
2. **Implement** — `~/.claude/commands/implement.md`. Dispatches main-thread or subagent (with model) based on plan shape. Pass the design + mode `implement`.
3. **Reviewer** — Task, `subagent_type: "reviewer"`, model + effort per `~/.claude/playbooks/agent-pick.md`. Pass the whole design, ops steps included.
4. **Fix loop** — triage findings (must-fix, suggestion, nit) and fix them by value/effort. Don't take triage to the human mid-loop.
   - **Written rules.** A finding that cites a written rule (`CLAUDE.md`, `conventions.md`, `prose.md`, a workspace convention) is fixed unless you quote a clause that permits the text as written; the surrounding code, an earlier violation and the size of the fix are never grounds. The fix may land as its own commit in the same run.
   - **Claims.** Check each claim a finding makes about the existing code, config, or environment against the current code (the config file, the named test) before you fix it or write it into a doc, never against your memory of a context doc. Re-read a context file before citing it to overrule a finding; on a synced repo it can change mid-session.
   - **Doc claims.** When a finding shows that a doc sentence is wrong or too broad, cut the sentence; don't qualify it. Keep a corrected sentence only where a runbook step depends on it.
   - **Fix passes.** For a subagent fix pass, invoke `/implement` with mode `fix`, reusing the implementer's pick.
   - **Re-review.** Re-run the reviewer until a review returns no findings beyond your skips. A round whose every finding is a nit or touches only comments, docstrings, or whitespace also ends the loop once you fix those findings yourself. Use a **fresh** reviewer subagent each time (new Task invocation, not a SendMessage continuation), at the first reviewer's model + effort. Pass it a short log of prior findings and their disposition (fixed / rejected, with the reason and the round that raised it), plus what the last fix pass added (a branch, a call, an output), your own edits included, to review as new work. When the diff touches more than 30 files, every round after the first reviews only the last fix pass's diff, without fan-out: before each fix pass, run `git add -A && git write-tree` and pass the next reviewer the tree hash. Once one of those rounds would end the loop, a full fan-out round confirms convergence.
   - **Full suite.** Then run the **full** declared test suite (`capabilities.md`), not just the directly-touched suites — the change isn't done until full-suite green.
   - **Final pass.** Once the loop converges, *offer* one final pass by a fresh reviewer on Fable, effort per `~/.claude/playbooks/agent-pick.md`, with a Codex one per `~/.claude/playbooks/codex.md`; always ask, never auto-run. The final pass gets the design alone, without the log. If you fix any of its findings, run the fresh-reviewer loop again until it converges, then the full suite again. When every finding it returns is a nit or touches only comments, docstrings, or whitespace, fix them and rerun only the full suite. Don't offer a second final pass. Wait for her answer: the mutation check starts once she declines or the pass she accepted has converged.
   - **Mutation check.** Dispatch the mutation-checker (Task, `subagent_type: "mutation-checker"`) with the design. Each surviving mutation is a `test-coverage` finding. Fix the survivors via `/implement` mode `fix`, then dispatch a fresh checker on them alone and run the full suite.
5. **Orchestrator review** — review the full diff yourself against `~/.claude/agents/reviewer.md`'s axes before presenting; fix findings via `/implement`. Check every sentence the diff adds to a `CLAUDE.md` against `~/.claude/CLAUDE.md` §Docs. Move mechanics to the doc they describe and leave a pointer.
6. **Comment review** — `~/.claude/playbooks/comment-review.md`. Never dispatched alongside a review round; re-run after any later change.
7. **Visual review prep** — if the change is user-visible at runtime: (a) offer to restart/reload the apps listed in `.claude/context/capabilities.md`; (b) if `.claude/playbooks/ux-review.md` exists in the project, invoke `/ux-review` against the affected screens with target/scope/goal pre-filled from the change. Skip silently if not user-visible.
8. **Changelog and user guide** — if `capabilities.md` declares `changelog` or `user_guide` and the change is user-facing, write the entry under `## Unreleased` and the guide edits.
   - `Fix:` lines describe behavior present in a previous release that's now corrected. Bugs introduced and fixed *during* a feature build don't belong. Audit: "would a user upgrading from the previous release notice this difference?"
9. **Report** — present the **skipped** findings (intentionally unfixed) + relevant implementer observations. Fixed findings aren't re-listed — they're in the diff she reviews at step 10. Quote step 8's changelog entry, if it wrote one. Nits are triaged/fixed by the orchestrator without surfacing them. Explicitly ask the human to approve the skips. Each skip names the round that raised it and your reason; a skip for cost also names the existing code you checked for reuse and why it doesn't fit. Only reviewer findings are skips: fix or drop your own observations. Triage disagreements → the workflow-lessons list (`~/.claude/playbooks/workflow-lessons.md`). On approval, skipped findings → that list too.
10. **Human reviews code** — ask the human to review. For user-visible changes, also visually review the running app and play with the feature to find edge cases. Findings: fix if warranted *and* add to the workflow-lessons list.
11. **Human approval** — clear yes → proceed.
12. **Status update** — if a design doc exists, edit its `Status` to the caller's value.
13. **Commit** — `~/.claude/commands/commit.md`; the subject rule lives there.
14. **Integrate to main** — per `~/.claude/playbooks/worktree.md` (Integrate); guarded (a no-op for a main-checkout project).

# rudolph

A personal build conductor (`/rudolph`) that drives one feature from idea to review-ready PR through seven phases, keeping the main context thin by delegating mechanical work to fresh subagents and pausing at human gates. Sibling to `frosty`.

## The pipeline

| # | Name | Phase | How |
|---|------|-------|-----|
| 1 | **Plan** | Shared understanding | `/interactive-grilling` (gate) |
| 2 | **Architect** | Architecture review + PR boundaries | `craft-architect` loop (gate) |
| 3 | **Build** | Implement + TDD (Red→Green) | `developer` agent + `react-`/`mamba-` testing patterns |
| 4 | **Quality** | Test audit → de-slop → two-lens self-review | `/quality-pass` (separate skill) |
| 5 | **Ship** | Size check → PR from the diff | subagents |
| 6 | **Exercise** | Cursor cloud E2E | `bin/rudolph-cursor-e2e` over the Cursor API |
| 7 | **Verify** | CI green + self-review | gate |
| — | **Review** | Work incoming review comments, once per round | `/phase-9` (separate skill) |

Review carries no number because it repeats until the PR merges. Rudolph ends when the PR opens green; it does not run review cycles.

Two phases are their own skills so they can be re-run standalone. `/quality-pass` is the one that matters: `/phase-9` invokes it per PR after every rebase, which is why it can't live inside rudolph.

State for each feature lives in `~/development/workdiary/PIPELINE/<ticket>/`: a `README.md` that is authoritative over everything else, a `state.json` mirror, a `TICKETS.md` of follow-ups, and one artifact per phase. The pipeline is resumable — `/clear` at any gate and re-run `/rudolph <ticket>`. `/rudolph handoff` generates a handoff prompt from the ledger.

## Why it stays thin

Running all seven phases in one window degrades quality by the end. rudolph holds only the state ledger; phases 3–5 run in subagents whose heavy context is discarded, handing off through on-disk artifacts. Phase 5 sees **only** `git diff` — so the PR description can't be polluted by the grilling/architecture context, which is exactly the goal.

## Rules with scars on them

- **Never post to GitHub as the user.** No review comments, approvals, change-requests, thread replies or resolutions — ever. Rudolph may push and may open/update the PR it built. Commentary is voice; code is work product.
- **Production lines ≤ 400, total ≤ 1000**, or phase 5 produces a costed split analysis and gates on it. A +2034/−115 PR once had to be closed unreviewed and re-cut into five.
- **The prose audit counts docstrings.** Two comment-only passes on one feature cut zero lines; a pass that enumerated docstrings found 763 docstring lines and cut 633 in total.
- **`Redundant` test verdicts are mutation-backed or labelled as guesses.** The two must never look alike — only one justifies deleting a test.
- **One lens reads the diff; one reads what the diff touches.** A confirmed auth defect survived a test audit, two de-slop passes, a bugbot loop and two human approvals, all of which stopped at the call site.
- **After a rebase, sweep for semantic conflicts.** Git merges text; it cannot see that a cleanly-merged hunk is now wrong.

## Worktree lifecycle

As a background job, rudolph works in a git worktree. It keeps that worktree on a throwaway branch and **never checks out the canonical feature branch** there — so the canonical name is never locked, and you can `git checkout <branch>` in your primary clone any time, even mid-run. Commits land on the canonical branch at push time (`git push origin HEAD:refs/heads/<branch>`); that branch is the single source of truth you review and open the PR from. On completion rudolph removes the worktree (the commits are safely on the canonical branch), so directories don't pile up. See the skill's *Worktree lifecycle* section for the full contract.

## Setup

```bash
ln -s ~/development/rudolph/skills/rudolph ~/.claude/skills/rudolph   # if not already
cp .env.example .env        # then add CURSOR_API_KEY for phase 6
```

`CURSOR_API_KEY` comes from https://cursor.com/dashboard/api. Phase 6 also needs a paid Cursor plan and the Cursor GitHub App installed on the repo. Without the key, phase 6 falls back to "run `/agent-e2e-testing` in Cursor yourself."

## Helpers

- `bin/rudolph-cursor-e2e launch <branch> [prompt-file]` — launch the E2E cloud agent.
- `bin/rudolph-cursor-e2e status <agent-id> <run-id>` — poll the run.

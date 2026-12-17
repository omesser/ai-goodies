---
name: housekeeping
description: Review a repo for coding-standards, design, and architecture violations, fix 1 to 3 small ones in separate PRs, and report the bigger ones.
disable-model-invocation: true
compatibility: Requires git, the gh CLI with push access to the target repo, and Matt Pocock's codebase-design, code-review, and pr skills (https://github.com/mattpocock/skills).
metadata:
  requires-skills: "codebase-design, code-review, pr"
  requires-skills-source: "https://github.com/mattpocock/skills"
  optional-skills: "improve-codebase-architecture"
---

# Housekeeping

Review one repository through three lenses, fix 1 to 3 small violations in separate PRs, and report everything bigger. A housekeeping PR is one a reviewer approves in five minutes and reverts with one `git revert`.

## Required skills

Load these before Phase 1. If one is missing, stop and tell the user to install [mattpocock/skills](https://github.com/mattpocock/skills).

- `codebase-design` gives the vocabulary (module, interface, depth, seam, adapter, leverage, locality) and the deletion test. Use its terms exactly in findings.
- `code-review` step 3 lists where standards live and carries the Fowler smell baseline. Reuse both. Don't run its diff-based process.
- `pr` gives the PR body template.

## Phase 0: Resolve the target

The argument is optional.

| Argument | Target |
|---|---|
| None | The repo containing the current directory (`git rev-parse --show-toplevel`). |
| A local path | That path. Confirm it is a git repo. |
| `owner/repo` or a GitHub URL | The current repo if its `origin` points there. Otherwise, run `gh repo clone owner/repo "${TMPDIR:-/tmp}/housekeeping-<repo>"` and work in the clone. |

Run the preflight checks. Stop and report on any failure.

- `gh repo view <owner/repo> --json viewerPermission,defaultBranchRef` shows `WRITE`, `MAINTAIN`, or `ADMIN`. Some tokens return an empty value; treat that as unknown and let the first push decide. Without push access, skip Phase 4 and deliver the report only.
- The working tree is clean. Never stash or discard the user's changes.
- Read the target's `AGENTS.md`, `CLAUDE.md`, and `CONTRIBUTING.md`. Their rules beat this skill. If they forbid pushing or opening PRs without approval, ask before Phase 4.

Find the verification commands. Look in `.github/workflows/` first, then the `Makefile`, `package.json` scripts, `noxfile.py`, and `.pre-commit-config.yaml`. Run them once on the default branch and record the result as the baseline. If the baseline already fails, list the failing checks. A fix must not add to that list.

## Phase 1: Scope

Don't review the whole repo. Decide where to look first.

- If the user named an area, review only that.
- Otherwise, find the hot spots in recent history and weight files that change often:

```bash
git log --since="6 months ago" --name-only --format= | sort | uniq -c | sort -rn | head -20
```

If history is thin or scattered, widen to the main entry points.

Read the settled context for that scope:

- `GLOSSARY.md` holds the domain terms. Use them in findings and PRs.
- `docs/adr/` holds decisions you must not re-litigate. Surface an ADR conflict only when the friction is real, and mark it as a conflict.
- The standards sources from `code-review` step 3. `CODING_STANDARDS.md` and `CONTRIBUTING.md` are on the list whenever they exist.
- Open PRs and issues (`gh pr list`, `gh issue list`). Don't duplicate work in flight.

## Phase 2: Review through three lenses

Run each lens as its own sub-agent with a fresh context, in parallel, scoped to the Phase 1 files. Paste in everything a lens needs, because sub-agents can't see your context. Without sub-agents, run the lenses in sequence and keep their findings separate.

| Lens | Looks for | Feed it |
|---|---|---|
| Coding standards | Breaches of a documented rule, citing the file and rule. Baseline smells, labelled as judgement calls. | The standards files and the smell baseline |
| Code design | Shallow modules, leaky seams, lost locality, and code that is hard to test through its interface. Apply the deletion test. | The `codebase-design` vocabulary and principles |
| Architecture | Dependency direction, layering, modules in the wrong place, and drift from the ADRs and glossary. | `GLOSSARY.md`, the ADR decisions, and the hot-spot list |

Each finding carries its lens, `path:line`, the rule or principle it breaks, quoted code as evidence, and a proposed fix with its estimated size. Skip anything a linter or formatter already enforces. A documented repo standard overrides the smell baseline.

## Phase 3: Triage

Sort every finding into fix-now or report. A finding is fix-now only when every box holds:

- [ ] One concern. The PR description fits in one sentence.
- [ ] Roughly 150 changed lines or fewer, across 5 files or fewer, not counting tests.
- [ ] No change to a public interface, persisted data, config format, or dependency set.
- [ ] Behavior stays the same, or the change fixes a bug and a test proves it.
- [ ] Existing tests cover the touched code, or the PR adds one.
- [ ] No ADR conflict, and no open PR touches the same files.

Pick 1 to 3 fix-now findings with the best value per minute of review. Prefer different lenses and non-overlapping files, so the PRs merge in any order. Everything else goes to the report. If no finding qualifies, open no PRs and say why. A stretched housekeeping PR costs more than none.

## Phase 4: Fix, one PR each

For each picked finding:

1. Branch from a fresh default branch: `git fetch origin && git switch -c housekeeping/<slug> origin/<default>`. Use the repo's branch convention if it documents one.
2. Make the smallest change that fixes the finding. Add neighbors you notice to the report instead of fixing them.
3. Run the Phase 0 verification commands. Every check that passed at baseline must still pass. If a check fails and the cause isn't obvious, drop the fix and move the finding to the report.
4. Commit in the repo's style. Check `git log --oneline -20`, and default to Conventional Commits. The body says why the change exists.
5. Push and open the PR with the `pr` template. If the repo has its own PR template, fill that and fold the evidence and merge danger into it. Evidence is the real before and after output from step 3. The door is two-way. If it isn't, the finding belongs in the report.
6. Open the PR ready for review unless the repo asks for drafts. Never merge, and never enable auto-merge.

## Phase 5: Report

End with one reply in this shape:

```markdown
## PRs opened

- <PR link>: <one sentence on what changed and why> (<lens>)

## Bigger issues

### <short title>

<paths>. <2 to 4 sentences: what's wrong, what it costs, and why it's too big for housekeeping.>
Suggested issue: "<issue title>". <One line of direction. Name `/improve-codebase-architecture` when it's a deepening opportunity.>
```

Order bigger issues by impact. Suggest opening a GitHub issue for each, but don't open issues unless the user asks. If no PRs opened, say why in one line.

## Don't

- Don't reformat, rename across the codebase, bump dependencies, or modernize code for its own sake.
- Don't stack housekeeping PRs on each other.
- Don't fix anything that contradicts an ADR. Report the tension instead.
- Don't pad the report with theoretical smells. Every finding quotes real code.

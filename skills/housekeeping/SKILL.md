---
name: housekeeping
description: Review a repo for coding-standards, design, and architecture violations, fix 1 to 3 small ones in separate PRs, and report the bigger ones.
disable-model-invocation: true
compatibility: Requires git and Matt Pocock's codebase-design, code-review, and pr skills (https://github.com/mattpocock/skills). For issues and PRs, prefers the gh CLI when installed and falls back to another forge tool or connector. Opening PRs needs push access to the target repo. Without it, the skill reports only.
metadata:
  requires-skills: "codebase-design, code-review, pr"
  requires-skills-source: "https://github.com/mattpocock/skills"
  optional-skills: "improve-codebase-architecture"
---

# Housekeeping

`/housekeeping [owner/repo | local-repo-path]` reviews one repo, fixes 1 to 3 small violations in separate PRs, and reports everything bigger. Omit the argument to use the current repo. A housekeeping PR is one a reviewer approves in five minutes and reverts with one `git revert`.

## Before you look

- The target's `AGENTS.md`, `CLAUDE.md`, and `CONTRIBUTING.md` beat this skill. If they require approval to push or open PRs, ask before opening any.
- Never stash or discard uncommitted work. If the tree is dirty or you lack push access, open no PRs and deliver the report only.
- Run the repo's checks on the default branch and keep the result as the baseline.
- Review the whole repo, unless the user named an area. Then review only that area.
- Read `GLOSSARY.md` for domain terms and `docs/adr/` for decisions you must not re-litigate. Check open PRs so you don't duplicate work in flight, and check open issues for ones that cover a finding.

## Review

Review through three lenses, in parallel sub-agents with fresh contexts when you can:

- **Coding standards.** Reuse `code-review` step 3 for the repo's standards docs and the Fowler smell baseline, but don't run its diff-based workflow. A documented standard overrides a smell. Skip what tooling already enforces.
- **Code design.** Depth, seams, locality, and testability, in `codebase-design` vocabulary.
- **Architecture.** Dependency direction, misplaced modules, and drift from the ADRs and glossary.

Every finding quotes real code at `path:line`.

## Triage

Fix a finding only if it is one concern, about 150 changed lines or fewer, changes no public interface or persisted data, keeps behavior the same (or fixes a clear bug that a test proves), conflicts with no ADR, and is covered by tests (existing or added in the PR). Everything else goes to the report. Pick at most 3, from non-overlapping files, so the PRs merge in any order. If nothing qualifies, open no PRs and say why.

```text
FIX     src/cli/args.ts:42  Standards. CONTRIBUTING.md bans `any`; parseFlags returns `any` to 3 callers.
        Type the return value: ~20 lines, covered by args.test.ts.
REPORT  src/store/          Design. Store re-exports every SQL helper, so callers bypass its invariants.
        Deepening it changes the persistence interface across 14 files.
```

## Fix

One branch and one PR per finding, off the latest default branch. If an open issue covers the finding, follow its guidelines where they fit this skill, and reference it with `Refs #<n>`, not a closing keyword. If the issue asks for something this skill or the repo's rules forbid, or for more than the triage bar allows, move the finding to the report and say why. Make the smallest change that fixes it, and add any neighbors you spot to the report. Every check that passed at baseline must still pass; if one fails and the cause isn't obvious, move the finding to the report. Write the PR body with the `pr` skill, using the real before and after check output as evidence. Open it ready for review unless the repo asks for drafts. Never merge or enable auto-merge.

## Report

```markdown
## PRs opened

- <PR link>: Type parseFlags' return value instead of `any` (standards). Refs #<n>, following its guidelines.

## Bigger issues

### Store leaks its SQL helpers

`src/store/`. Callers import SQL helpers directly and skip Store's validation, so one invariant lives in 14 places. Fixing it changes the persistence interface, which is too big for housekeeping.
Suggested issue: "Deepen Store behind a single interface". Run `/improve-codebase-architecture` on `src/store/` first.
```

Order bigger issues by impact. Name the matching open issue for any PR or bigger issue that has one. Suggest an issue for each bigger issue without one, but don't open it unless the user asks.

---
name: pre-pr-review
description: Use when work is finished and the user is about to open a PR, merge, release, or end a session, or asks for a final pass, last pass, cleanup, sanity check, doc harmonization, or a review of everything since branching.
---

# Pre-PR Review

Last-pass review before a PR: report verified findings, pause, fix and re-review until clean. Project and user rules (CONTRIBUTING, AGENTS.md, CLAUDE.md, saved preferences) override these defaults.

## 1. Scope

Run `git status` and `git log` first; never assume state. Default scope: `git merge-base HEAD <default-branch>` through the working tree (committed, staged, unstaged, untracked). Arguments override: `uncommitted`, `last-commit`, paths, extra repos for cross-repo docs.

## 2. Inventory

List changed files. Add in-scope docs: README*, CHANGELOG, ROADMAP, CONTRIBUTING, AGENTS.md, CLAUDE.md, docs/, help text, example configs, and any file that mentions a changed identifier, flag, env var, or path (grep them). Read the project's conventions: CONTRIBUTING, linter configs, CI workflows, sibling files.

**Coverage ledger.** Before reviewing, write the ledger to a scratch file outside the repo or git-ignored: one row per file in scope, and per function for changed code, with the columns `item | check done | evidence | result`. Fill a row only after doing its check. For a function, that means trying every input it takes (argument, setting, file field) as empty, zero, negative, the wrong type, and with special characters, and naming the values tried in `check done`. A row without evidence stays `not checked`. The review is done when every row has evidence, or is marked `not checked` with a reason, not when enough findings have turned up. Do not sample, and do not shorten the scope to save time or tokens.

## 3. Tools

Run the project's own lint, format, and test commands first (CI config, Makefile, Taskfile, package scripts, pre-commit). Then fill gaps per [checklist.md](checklist.md#tools), always including a cyclomatic complexity tool. Missing tool: install it in a container; on a host, or if unsure, ask first.

## 4. Review

Apply every section of [checklist.md](checklist.md) to the scope. For large scopes, subagents (one per repo or per doc) and installed review skills (ponytail-review, code-review, security-review) may help; none are required. Verify each finding against the code, docs, or official upstream sources before reporting. Drop anything speculative.

## 5. Report, then stop

Make no edits before the user approves. This includes one-character fixes and reverts that look obviously correct.

The report is exactly:

1. One line: scope reviewed (base commit, file count).
2. Findings table, highest severity first:
   `| # | Severity | File:line | Finding | Evidence | Proposed fix |`
   Severity is `bug`, `cleanup`, or `nit`. Evidence is a command output, a quoted line, or a source URL.
3. **Decisions needed**: findings with more than one valid fix, each with options.
4. **Pre-existing / out of scope**: issues not introduced by this change.
5. **Coverage**: rows checked out of the total, the path of the ledger, and every `not checked` row with its reason.
6. **Tools**: what ran, and what could not run and why.
7. "Which items should I apply?"

## 6. Fix loop

Apply only approved items, in the project's style. Reset the ledger rows of every file a fix touched to `not checked`, add rows for new files and functions, and re-run steps 3 and 4 on them. Repeat until there are no findings and the ledger is done. Then `git add` the changes and print a commit message in the project's convention (Conventional Commits if none), with any attribution trailer the user or harness requires. Commit or push only if the user asks.

## Red flags

| Thought | Reality |
| --- | --- |
| "This fix is trivial, I'll just apply it" | Report it. The user approves every edit. |
| "Code reads fine, skip the complexity tool" | Run it. CC > 10 is a reported finding. |
| "That's best practice" (from memory) | Cite a current official source or drop it. |
| "Docs probably still match" | Grep every changed identifier across all docs. |
| "I have enough findings" | Findings are not the finish line. Every row needs a result. |
| "Lots of nits make a thorough review" | Report nits only if few; signal over volume. |

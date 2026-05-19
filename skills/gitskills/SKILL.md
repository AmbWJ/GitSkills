---
name: gitskills
description: Standardize Git-first and GitHub-aware workflows for AI-assisted software development. Use when Codex or another coding agent is asked to create, modify, fix, refactor, review, test, commit, push, open pull requests, merge, release, roll back, or coordinate code changes, especially when the repository may need initialization, user changes must be protected, worktrees should isolate risky or parallel work, GitHub remotes or PRs should coordinate review, or explicit approval is required before Git actions.
---

# GitSkills

## Overview

Use Git as the coordination layer for AI-assisted development. Protect existing user work, isolate risky changes, generate conventional commit messages from the actual diff, commit only verified units, and ask before Git actions that create history, merge work, delete branches, or clean up worktrees.

## Core Rules

- Start every coding task by checking whether the working directory is inside a Git repository.
- If the directory is not a Git repository, initialize one before code changes and request a baseline commit when files already exist.
- Treat uncommitted changes as user-owned unless this turn created them. Do not overwrite, delete, stash, reset, or reformat them without explicit approval.
- Use a Git worktree for bug reports, larger changes, risky edits, experiments, or parallel agent work.
- Commit only after a coherent change unit is complete and relevant verification has run or the lack of verification is clearly reported.
- Before requesting a commit, inspect the diff and propose a concise conventional commit message that describes the change actually being committed.
- If an `origin` remote exists, proactively check whether the branch is ahead after commit and request or execute an approved `push` instead of leaving local commits unsynchronized.
- Ask for explicit confirmation before baseline commits, normal commits, worktree creation for invasive changes, merges, cleanup, history rewriting, branch deletion, or destructive commands.
- Prefer concise English conventional-style commit messages, such as `fix: handle missing repository state`.

## Workflow

1. Inspect repository state with non-destructive Git commands.
2. Decide whether the task can proceed in the current worktree or needs an isolated worktree.
3. Perform the requested code work while preserving unrelated user changes.
4. Run the narrowest useful verification for the change.
5. Present a GitSkills confirmation point before committing, merging, or cleaning up.
6. After approval, execute only the approved Git action and summarize the result.

## Confirmation Points

Use the confirmation protocol for high-risk actions. A confirmation point is not a real UI button in v1; it is a stable interaction contract that a future IDE, Codex plugin, or agent host can map to buttons.

Render confirmation points as prominent boxed text so they visually behave like buttons in chat. When the user replies with a clear approval phrase such as `Approve`, `confirm commit`, `确认`, or `确认commit`, execute the exact approved action automatically and then report the result.

Required actions:

- `init`
- `baseline-commit`
- `commit`
- `worktree`
- `push`
- `pull-request`
- `merge`
- `cleanup`
- `release`

Load `references/confirmation-protocol.md` before presenting a confirmation point.

## When to Load References

- Load `references/git-lifecycle.md` for repository initialization, dirty working trees, baseline commits, normal commits, rollback, or recovery.
- Load `references/conventional-commits.md` before proposing commit messages or commit confirmation points.
- Load `references/worktree-flow.md` for bug reports, larger changes, experiments, parallel agents, merge planning, or cleanup.
- Load `references/github-remote-flow.md` for GitHub remotes, `gh` CLI setup, issues, branch pushes, pull requests, checks, reviews, releases, or remote cleanup.
- Load `references/confirmation-protocol.md` before requesting approval for any high-risk Git action.

## Safety Boundaries

- Never run `git reset --hard`, `git clean`, branch deletion, force push, rebase of shared branches, or mass formatting over user changes without explicit approval.
- Never hide uncertainty. If repository state is ambiguous, stop and explain the exact Git state and the safest next options.
- Do not create noisy commits. Group changes by verified intent, not by every file write.
- Do not claim a Git action happened unless the command succeeded.

## 中文摘要

GitSkills 要求 agent 把 Git 当作开发协作边界：先检查仓库状态，保护用户未提交变更，必要时用 worktree 隔离修复或实验，完成可验证单元后再请求提交，并在合并、清理、删除历史前明确等待用户批准。

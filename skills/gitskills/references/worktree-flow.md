# Worktree Flow

Use this reference for bug reports, risky changes, larger refactors, experiments, or multi-agent parallel work.

## Default Naming

Use deterministic, readable names:

- Branch: `agent/<task-slug>`
- Worktree path: `../<repo>-agent-<task-slug>`

Create `<task-slug>` from the user request using lowercase words, digits, and hyphens. Keep it short, for example `fix-login-timeout` or `add-export-docs`.

## When to Use a Worktree

Prefer a worktree when:

- The user reports a bug and the current tree may contain unrelated work.
- The change touches several files or shared behavior.
- Multiple agents or threads may work at once.
- The task is experimental or may be abandoned.
- The user asks to compare alternatives.

Small, clearly scoped edits may stay in the current worktree only when the Git state is clean or unrelated user changes can be safely avoided.

## Create Flow

Before creating a worktree, inspect:

```powershell
git status --short --branch
git branch --show-current
git worktree list
```

Then request a `worktree` confirmation when the action is invasive or when user changes are present.

Typical command:

```powershell
git worktree add -b agent/<task-slug> ../<repo>-agent-<task-slug>
```

If the branch already exists, use:

```powershell
git worktree add ../<repo>-agent-<task-slug> agent/<task-slug>
```

## Work Flow

Inside the worktree:

1. Re-check branch and status.
2. Make the requested change.
3. Run targeted verification.
4. Request a `commit` confirmation for the worktree branch.

Never silently mix the worktree branch into the original workspace.

## Merge Flow

After verification passes or limitations are reported, request a `merge` confirmation that states:

- Source branch and target branch.
- Worktree path.
- Verification results.
- Expected conflict risk.
- Whether cleanup is recommended after merge.

Typical merge:

```powershell
git switch <target-branch>
git merge --no-ff agent/<task-slug>
```

If conflicts occur, stop, summarize the conflict files, and ask before resolving if the correct resolution is not obvious.

## Cleanup Flow

After merge, request a separate `cleanup` confirmation before removing the worktree or deleting the branch:

```powershell
git worktree remove ../<repo>-agent-<task-slug>
git branch -d agent/<task-slug>
```

Do not delete an unmerged branch unless the user explicitly approves.

## 中文摘要

用户报告问题、较大改动、实验或多 agent 并行时，默认用 worktree 隔离。worktree 修复完成后先验证并提交，再请求合并；合并后清理 worktree 和分支必须单独确认。

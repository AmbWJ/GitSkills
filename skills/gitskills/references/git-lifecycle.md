# Git Lifecycle

Use this reference when a task touches repository setup, dirty state, commits, rollback, or recovery.

## Start of Task

Inspect state with non-destructive commands:

```powershell
git rev-parse --is-inside-work-tree
git status --short --branch
git branch --show-current
```

If the directory is not a Git repository:

1. Explain that GitSkills requires a repository boundary.
2. Run `git init` before code changes.
3. If existing files are present, request a `baseline-commit` confirmation before committing them.

## Existing Changes

Treat pre-existing uncommitted changes as user-owned:

- Do not overwrite, delete, reset, stash, or reformat them without approval.
- If the task needs the same files, explain the overlap and ask how to proceed.
- If unrelated, work around them and mention that they were preserved.

## Baseline Commit

Request a baseline commit when adopting an existing project into Git:

```yaml
gitskills_confirmation:
  action: "baseline-commit"
  reason: "Existing files need a stable rollback point before AI-assisted edits."
  commands:
    - "git add <files>"
    - "git commit -m \"chore: establish baseline\""
  affected_files:
    - "<summary>"
  verification:
    - "Repository state inspected."
  choices:
    - "Approve"
    - "Adjust"
    - "Reject"
```

## Normal Commit

Ask for a `commit` confirmation after a coherent change unit is complete and verified. Before asking, inspect the staged diff with `git diff --staged`; if nothing is staged yet, inspect `git diff` and `git status --short` to identify the intended files.

Generate one proposed commit message from the actual change. Load `conventional-commits.md` for the message rules.

Commit messages should be short, English, and conventional-style:

- `feat: add worktree confirmation protocol`
- `fix: protect dirty working tree`
- `docs: explain gitskills installation`
- `chore: establish baseline`

Include `proposed_commit_message` in the confirmation payload so the user can approve or adjust it before execution.

Do not commit unrelated files. If generated or cache files appear, leave them out unless they are part of the task.

## Rollback and Recovery

Prefer non-destructive recovery:

- Use `git diff`, `git show`, and `git restore --source=<commit> -- <path>` only after explaining the target.
- Avoid `git reset --hard`, `git clean`, force push, and history rewriting unless the user explicitly approves the exact action.
- If a command fails, report the failure and preserve the current state.

## 中文摘要

每个任务开始时先检查 Git 状态；已有未提交变更默认属于用户；已有项目第一次接入 Git 时先请求 baseline commit；每次完成可验证单元后再请求 commit；回滚优先用非破坏性方式。

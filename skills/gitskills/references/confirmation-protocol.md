# Confirmation Protocol

Use this reference before asking the user to approve high-risk Git actions.

## Purpose

A GitSkills confirmation point is a stable interaction contract. In v1 it is plain text, not a real UI button. Make the text visually prominent so it behaves like a button in chat. Future IDEs, Codex plugins, or agent hosts can map the same fields to buttons or review panels.

## Required Visual Format

Wrap the machine-readable confirmation payload in an obvious ASCII box. Keep the box short enough to scan, and put the user choices at the bottom like button labels.

```text
╔════════════════ GITSKILLS ACTION REQUIRED ════════════════╗
║ Action: commit                                             ║
║ Reason: A verified change unit is complete.                ║
║ Reply: Approve / Adjust / Reject                           ║
╚═════════════════════════════════════════════════════════════╝
```

Then include the structured payload:

```yaml
gitskills_confirmation:
  action: "<init|baseline-commit|commit|worktree|push|pull-request|merge|cleanup|release>"
  reason: "<why this Git action is needed>"
  commands:
    - "<exact command>"
  proposed_commit_message: "<required for commit and baseline-commit actions>"
  affected_files:
    - "<file or summary>"
  verification:
    - "<completed check or planned check>"
  choices:
    - "Approve"
    - "Adjust"
    - "Reject"
```

Use exact commands whenever possible. If a command depends on the user's choice, write the placeholder clearly, such as `<target-branch>`.

For `commit` and `baseline-commit`, include `proposed_commit_message`. The message must match the command that will be executed.

## Actions

- `init`: Create a Git repository boundary with `git init`.
- `baseline-commit`: Capture existing files before AI-assisted edits.
- `commit`: Commit a verified change unit.
- `worktree`: Create an isolated worktree or branch for risky or parallel work.
- `push`: Push a local branch or tags to a remote.
- `pull-request`: Create, update, or mark a pull request ready for review.
- `merge`: Merge an isolated branch back into the target branch.
- `cleanup`: Remove worktrees, delete branches, prune metadata, or discard temporary state.
- `release`: Create tags, release notes, or GitHub Releases.

## Approval Rules

- Do not execute the listed action until the user approves.
- Treat clear approval phrases as approval, including `Approve`, `approved`, `confirm`, `confirm commit`, `确认`, `确认提交`, and `确认commit`.
- After approval, execute the exact approved commands automatically. Do not ask a second time unless the repository state changed or the requested approval is ambiguous.
- If the user chooses `Adjust`, update the command list and ask again.
- If the user chooses `Reject`, preserve the current state and continue only with non-mutating alternatives.
- For destructive commands, include the exact paths, branches, or commits affected.
- Keep the explanation brief; the confirmation point should be easy to scan.

## Example

```yaml
gitskills_confirmation:
  action: "merge"
  reason: "The bug fix is committed and verification passed in the isolated worktree."
  commands:
    - "git switch main"
    - "git merge --no-ff agent/fix-login-timeout"
  affected_files:
    - "src/auth/session.ts"
    - "tests/session.test.ts"
  verification:
    - "npm test -- session.test.ts passed."
  choices:
    - "Approve"
    - "Adjust"
    - "Reject"
```

Button-like display:

```text
╔════════════════ GITSKILLS ACTION REQUIRED ════════════════╗
║ Action: merge                                              ║
║ Reason: The bug fix is committed and verification passed.  ║
║ Choices: [Approve] [Adjust] [Reject]                       ║
╚═════════════════════════════════════════════════════════════╝
```

## 中文摘要

确认点用于替代 v1 中还不存在的真实按钮。提交、合并、worktree、清理等高风险动作必须先展示 action、reason、commands、affected_files、verification 和 choices，等待用户批准后再执行。

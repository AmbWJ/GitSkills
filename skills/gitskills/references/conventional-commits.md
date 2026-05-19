# Conventional Commits

Use this reference before proposing commit messages or presenting a `commit` confirmation point.

## Goal

Generate a clear, concise commit message from the actual diff. GitSkills includes conventional commit generation, but it must stay tied to the broader workflow: protect user changes, commit verified units, and ask before execution.

## Inspect the Change

Prefer staged content:

```powershell
git diff --staged --stat
git diff --staged
```

If nothing is staged, inspect the working tree:

```powershell
git status --short
git diff --stat
git diff
```

Do not infer a message from the user's request alone. The proposed message must describe the files and behavior actually changing.

## Message Format

Use:

```text
<type>[optional scope]: <short imperative summary>
```

Default types:

- `feat`: new user-facing capability or workflow.
- `fix`: bug fix or broken behavior correction.
- `docs`: documentation-only change.
- `refactor`: internal restructuring without behavior change.
- `test`: tests only.
- `chore`: maintenance, metadata, dependency, or setup work.
- `ci`: CI, checks, or automation configuration.

Keep the subject:

- English.
- Lowercase after the type unless a proper noun is needed.
- Under 72 characters when practical.
- Specific enough to distinguish the change from adjacent commits.

## Body

Use a body only when the subject cannot capture risk, migration, or motivation. Keep it brief:

```text
feat: add github pull request workflow

Document gh-based remote setup, PR creation, check inspection, and release flow.
```

## Confirmation Payload

Include the message in the confirmation point:

```yaml
gitskills_confirmation:
  action: "commit"
  reason: "A verified documentation change is complete."
  commands:
    - "git add README.md skills/gitskills/references/conventional-commits.md"
    - "git commit -m \"docs: explain conventional commit generation\""
  proposed_commit_message: "docs: explain conventional commit generation"
  affected_files:
    - "README.md"
    - "skills/gitskills/references/conventional-commits.md"
  verification:
    - "Skill validation passed."
  choices:
    - "Approve"
    - "Adjust"
    - "Reject"
```

If the user approves, execute the exact command. If the user adjusts the message, update both `proposed_commit_message` and the `git commit -m` command before executing.

## 中文摘要

GitSkills 应在每次请求提交前根据真实 diff 生成规范提交信息，而不是只根据用户描述猜测。提交确认点必须展示 `proposed_commit_message`，用户确认后 agent 自动执行对应 commit。

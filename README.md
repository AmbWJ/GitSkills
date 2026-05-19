# GitSkills

GitSkills is an open workflow skill for Git-first AI-assisted development.

GitSkills 是一套面向 AI 编程协作的 Git 优先工作流规范。它帮助 Codex、其他 coding agents 和人类开发者在开发、修复、重构、多 agent 并行时保持清晰的版本边界、确认点和可回滚历史。

## Why

AI agents can edit code quickly, but they often skip the collaboration hygiene that makes software work safe: initializing repositories, protecting existing user changes, creating isolated branches, committing verified units, and asking before merging or deleting history.

GitSkills turns those habits into reusable agent instructions:

- Start every coding task by checking the Git state.
- Initialize a repository when needed and request a baseline commit.
- Treat existing uncommitted changes as user-owned until proven otherwise.
- Use Git worktrees for bug fixes, larger changes, and multi-agent parallel work.
- Ask for explicit approval before commits, merges, cleanup, or other high-risk Git actions.

## 理念

Git 不只是代码存档工具，它也是多人协作、多线程开发和多 agent 并行工作的安全边界。GitSkills 的目标不是让小白先学完所有 Git 命令，而是让 AI 在开发过程中主动承担 Git 流程设计，把关键操作变成可确认、可审计、可回滚的步骤。

第一版不实现真实 UI button，而是定义稳定的确认语义，并用醒目的文字框模拟 button 的视觉强调。未来 IDE、Codex 插件或其他 agent 宿主可以把这些确认点映射为按钮，例如 Commit、Merge、Cleanup。

## Repository Layout

```text
skills/
  gitskills/
    SKILL.md
    agents/openai.yaml
    references/
      confirmation-protocol.md
      github-remote-flow.md
      git-lifecycle.md
      worktree-flow.md
```

## Install for Codex

Copy or symlink the skill folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\skills\gitskills "$HOME\.codex\skills\gitskills"
```

Then invoke it explicitly in a coding task:

```text
Use $gitskills to manage this coding task with a Git-first workflow.
```

## Use with Other AI Agents

Other coding agents can use the same workflow by reading `skills/gitskills/SKILL.md` first and loading the referenced files when the task involves repository setup, worktrees, commits, merges, cleanup, or recovery.

Recommended instruction:

```text
Follow the GitSkills workflow in skills/gitskills/SKILL.md. Protect existing user changes, use worktrees for risky or parallel work, and ask for explicit approval before commit, merge, or cleanup actions.
```

## GitHub Dependency

GitSkills v2 adds a GitHub remote workflow. Install GitHub CLI when the agent needs to create repositories, push branches, open pull requests, inspect checks, or publish releases:

```powershell
winget install --id GitHub.cli -e --accept-package-agreements --accept-source-agreements
gh auth login
```

After authentication, agents should prefer pull requests over direct merges to protected branches.

## Confirmation Point Example

```text
╔════════════════ GITSKILLS ACTION REQUIRED ════════════════╗
║ Action: commit                                             ║
║ Reason: A verified change unit is complete.                ║
║ Choices: [Approve] [Adjust] [Reject]                       ║
╚═════════════════════════════════════════════════════════════╝
```

```yaml
gitskills_confirmation:
  action: "commit"
  reason: "A verified change unit is complete."
  commands:
    - "git add README.md skills/gitskills/SKILL.md"
    - "git commit -m \"docs: add gitskills workflow\""
  affected_files:
    - "README.md"
    - "skills/gitskills/SKILL.md"
  verification:
    - "Skill validation passed."
  choices:
    - "Approve"
    - "Adjust"
    - "Reject"
```

When the user replies with a clear approval phrase, such as `Approve`, `confirm commit`, `确认`, or `确认commit`, the agent should execute the approved commands automatically and summarize the result.

## License

MIT

# GitSkills

Let AI coding agents actively manage Git instead of waiting for you to say "commit".

GitSkills 是一套面向 AI-first 开发的 Git 工作流 skill：让 Codex、Cursor、Copilot Agent、Claude Code 等编程助手主动检测变更、保护本地修改、生成规范 commit、隔离 worktree，并把代码同步到 GitHub PR 流程中。

## The Pain

AI coding tools are excellent at writing code, but their Git behavior is usually passive:

- They wait until you say "commit" before looking at version control.
- Temporary edits pile up and can be lost or mixed together.
- Bug fixes, refactors, and experiments often happen on the same branch.
- Commit messages may be guessed from the prompt instead of generated from the real diff.
- Local development, Git, and GitHub stay split across chat, terminal, and source-control panels.

GitSkills closes that workflow gap. It gives agents a reusable protocol for treating Git as the coordination layer of AI-assisted development.

## What GitSkills Adds

| Traditional AI coding agent | GitSkills workflow |
| --- | --- |
| Waits until you ask for a commit | Proactively detects coherent change units and asks to commit |
| Lets unrelated edits pile up on one branch | Uses worktrees for bug fixes, refactors, experiments, and multi-agent tasks |
| Generates uneven commit messages | Generates Conventional Commit messages from `git diff` / `git diff --staged` |
| May overwrite or mix with local changes | Treats existing uncommitted changes as user-owned and protected |
| Stops after a local commit | Checks `origin` and offers or executes approved push |
| Leaves GitHub review as a separate manual step | Supports GitHub remote, issue, PR, checks, review, and release flow |

## Quick Start

Install for Codex:

```powershell
Copy-Item -Recurse .\skills\gitskills "$HOME\.codex\skills\gitskills"
```

Use it in a coding task:

```text
Use $gitskills to manage this task with a Git-first workflow.
```

Use it with other agents by pointing them at the workflow:

```text
Follow the GitSkills workflow in skills/gitskills/SKILL.md. Protect existing user changes, use worktrees for risky work, generate commit messages from the real diff, and ask before commit, push, merge, or cleanup.
```

Codex can install the skill directly. Other AI coding tools can reuse the same protocol as portable instructions.

## Button-Like Confirmations

GitSkills v1 does not add real UI buttons. Instead, it uses prominent confirmation blocks that behave like button moments in chat:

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
  proposed_commit_message: "docs: add gitskills workflow"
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

When the user replies with a clear approval phrase, such as `Approve`, `confirm commit`, `确认`, or `确认commit`, the agent executes the approved commands automatically and summarizes the result.

## GitHub Workflow

GitSkills can extend local Git into GitHub collaboration. Install GitHub CLI when the agent needs to create repositories, push branches, open pull requests, inspect checks, or publish releases:

```powershell
winget install --id GitHub.cli -e --accept-package-agreements --accept-source-agreements
gh auth login
```

After authentication, agents should prefer pull requests over direct merges to protected branches.

## Repository Layout

```text
skills/
  gitskills/
    SKILL.md
    agents/openai.yaml
    references/
      confirmation-protocol.md
      conventional-commits.md
      github-remote-flow.md
      git-lifecycle.md
      worktree-flow.md
```

## 中文简介

Git 不只是代码存档工具，它也是多人协作、多线程开发和多 agent 并行工作的安全边界。GitSkills 的目标不是让小白先学完所有 Git 命令，而是让 AI 在开发过程中主动承担 Git 流程设计，把关键操作变成可确认、可审计、可回滚的步骤。

核心痛点是：Copilot Agent 等工具通常对 Git 被动响应，等用户说“提交”才动；它们不会主动检测变更、提醒提交、建议分支、创建 worktree 或推送到远程。这会造成临时改动丢失、忘记遵循团队规范，以及在 AI 对话、本地终端和源码控制面板之间频繁切换的体验断层。

GitSkills 让 agent 主动管理 Git：检测完整变更单元、基于真实 diff 生成 Conventional Commit、保护用户本地变更、使用 worktree 隔离高风险工作，并把本地提交同步到 GitHub PR / Review / Release 流程。

## License

MIT

# GitHub Remote Flow

Use this reference when a task involves GitHub remotes, issues, branch pushes, pull requests, CI checks, reviews, releases, or remote cleanup.

## Dependency

Prefer GitHub CLI for deterministic GitHub operations:

```powershell
gh --version
gh auth status
```

If `gh` is missing on Windows, install it with:

```powershell
winget install --id GitHub.cli -e --accept-package-agreements --accept-source-agreements
```

If the user is not authenticated, stop and ask them to run or approve an interactive login:

```powershell
gh auth login
```

Do not invent credentials, tokens, repository owners, or organization names.

## Remote Repository Setup

Inspect remote state:

```powershell
git remote -v
git branch --show-current
gh repo view
```

If no `origin` exists, request a `push` confirmation before creating a remote or pushing code. Prefer private visibility unless the user explicitly asked for public open source.

Typical first-publish flow:

```powershell
gh repo create <owner>/<repo> --public --source . --remote origin --push
```

For an existing remote:

```powershell
git push -u origin <branch>
```

## Proactive Push After Commit

If `origin` exists, do not leave a verified local commit stranded without mentioning remote sync.

After every approved local commit:

1. Run `git status --short --branch`.
2. If the branch is ahead of its upstream, request a `push` confirmation.
3. If the user already approved commit and push in the same response, execute the push immediately after the commit.
4. Summarize the pushed branch and remote URL.

Typical commands:

```powershell
git status --short --branch
git push
```

If no upstream is configured:

```powershell
git push -u origin <branch>
```

## Issue-Driven Work

When the user references a GitHub issue, bind the local work to it:

- Branch: `agent/issue-<number>-<slug>`
- Worktree: `../<repo>-agent-issue-<number>-<slug>`
- PR title: start with the issue number when useful, such as `Fix login timeout (#42)`.

Read issue context with:

```powershell
gh issue view <number> --comments
```

Do not close issues automatically unless the user approves the PR body or release note language that closes them.

## Pull Request Flow

Prefer PRs over direct merges to protected or shared branches.

After local verification and commit:

1. Request a `push` confirmation.
2. Push the branch.
3. Request a `pull-request` confirmation.
4. Create the PR with a concise title, summary, verification section, and linked issue when applicable.

Typical commands:

```powershell
git push -u origin agent/<task-slug>
gh pr create --base main --head agent/<task-slug> --title "<title>" --body "<summary>"
```

## Checks and Review

Before merge:

```powershell
gh pr checks <number>
gh pr view <number> --comments
```

If checks fail, summarize the failing jobs and create a new fix commit on the same branch. If review comments request changes, address them in the same PR branch unless the user asks for a new branch.

## Merge Policy

Only request `merge` confirmation after:

- Local verification has run or limitations are reported.
- GitHub checks are passing, skipped with explanation, or unavailable.
- Review comments are addressed or explicitly deferred.

Prefer GitHub PR merge commands for remote collaboration:

```powershell
gh pr merge <number> --squash --delete-branch
```

Use the repository's established merge style when visible. If no preference exists, prefer squash merge for agent branches because it keeps main history readable.

## Release Flow

Request `release` confirmation before tags or GitHub Releases:

```powershell
git tag v<version>
git push origin v<version>
gh release create v<version> --title "v<version>" --notes "<notes>"
```

Never publish a release from an unverified dirty working tree.

## 中文摘要

GitSkills v2 把本地 Git 流程扩展到 GitHub：用 `gh` 管理远程仓库、Issue、PR、CI 检查、Review 和 Release。已有 `origin` 时，commit 后应主动检查是否需要 push；默认通过 PR 合并共享分支；push、PR、merge、release 都必须先展示确认点并等待用户批准。

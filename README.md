# dotfiles

## Agent skills

`agents/skills/` holds skills in the [Agent Skills](https://agentskills.io) format.
Each harness reads the same `SKILL.md` files.

| Skill | Purpose |
| --- | --- |
| `pick-up-issue` | Read and explain an Azure DevOps task, plan, and develop locally on a user-prepared branch; also supports Jira and GitHub. |
| `create-pr` | Open an Azure Repos or GitHub PR whose description explains intent, follows the repo template, and links the work item or issue. |
| `anti-surrender` | Check human understanding before code changes and before handoff: light by default, deeper on risk or novelty. |
| `explain-from-basics` | Explain Azure tasks, systems, or concepts plainly in the conversation, with read-only access; supplies context to `pick-up-issue` and brief explanations to `anti-surrender`. |

`agents/openai.yaml` files hold Codex UI metadata. Other harnesses ignore them.

For Azure DevOps, use available Azure tools or Azure CLI with the `azure-devops`
extension and existing authenticated access. `pick-up-issue` verifies the
organization, project, and repository, but reads the tracker without changing
assignment, status, comments, working time, or task contents. It asks the user
to prepare a branch from `develop`, then explains, plans, and develops locally.
It does not create branches, stage changes, commit, push, or open PRs.
`explain-from-basics` uses the same read-only boundaries; explanation alone
does not require a prepared branch or authorize planning and development.
`create-pr` remains a separate skill for explicit PR requests.

Install with the [`skills` CLI](https://github.com/vercel-labs/skills).
It puts one copy in `~/.agents/skills/` (Codex reads it there) and symlinks it for Claude Code:

```bash
npx skills add rossilor95/dotfiles -g -s '*' -a claude-code -a codex -y
```

After you push a change, get it with `npx skills update -g`.
First remove any real folder with the same skill name in `~/.claude/skills` or `~/.codex/skills`.
An old copy there can hide the installed skill.

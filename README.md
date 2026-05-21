# superpowers

Core skills library for Claude Code: TDD, debugging, collaboration patterns, and proven techniques for disciplined AI-assisted development.

## Skills (14)

| Skill | Description |
|-------|-------------|
| `brainstorming` | Explore intent and requirements before any creative work or feature building |
| `dispatching-parallel-agents` | Use when facing 2+ independent tasks that can run without shared state |
| `executing-plans` | Execute a written implementation plan in a separate session with checkpoints |
| `finishing-a-development-branch` | Complete development work — merge, PR, or cleanup after all tests pass |
| `receiving-code-review` | Process code review feedback with rigor, not blind agreement |
| `requesting-code-review` | Verify work meets requirements before completing tasks or merging |
| `subagent-driven-development` | Execute implementation plans with independent tasks in current session |
| `systematic-debugging` | Reproduce, isolate, diagnose, and fix any bug or test failure |
| `test-driven-development` | Write tests before implementation code — always |
| `using-git-worktrees` | Isolate feature work via git worktrees before touching code |
| `using-superpowers` | Entry skill — establishes how to find and use all other skills |
| `verification-before-completion` | Run verification commands before claiming work is complete |
| `writing-plans` | Create implementation plans from specs before touching code |
| `writing-skills` | Create, edit, and verify skills before deployment |

## Installation

```bash
git clone https://github.com/samineni1269/superpowers
cd superpowers
zip -r superpowers.plugin .claude-plugin skills
claude plugin install ./superpowers.plugin
```

## Author

Built by Sai · [github.com/samineni1269](https://github.com/samineni1269)

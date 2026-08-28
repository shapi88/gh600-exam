# Topic 7: Agent Runtime Hooks vs GitHub Workflows

## Key Concepts and Sub-Topics

- **Runtime hooks** — callbacks executed *inside* the agent session at well-defined moments (before/after a tool call, before/after a file write, before a command runs).
- **GitHub workflow triggers** — event-driven automation that runs *after* the agent has already pushed work to the repository (on `push`, `pull_request`, etc.).
- **Repository guardrails** — platform controls (branch protection, CODEOWNERS, environment gates) that enforce policy regardless of how code arrives.
- **Layered safety** — runtime hooks and repository controls are complementary, not interchangeable; both layers are needed for robust governance.

---

## Why GitHub Actions Are Not Agent Hooks

A question raised during this course was: *"Can I use a GitHub Actions workflow as a runtime hook to intercept the agent before it writes a file?"*

The answer is **no**, and the distinction matters.

**Runtime hooks** (as described by Claude Code and similar agent frameworks) are callbacks that the *agent runtime itself* fires during an active coding session:

| Moment | Example hook |
| --- | --- |
| Before the agent calls a tool | `BeforeToolCall` |
| After the agent calls a tool | `AfterToolCall` |
| Before the agent writes a file | `BeforeFileWrite` |
| After the agent edits a file | `AfterFileEdit` |
| Before the agent runs a shell command | `BeforeCommandExecution` |

These hooks run *in-process*, before any code leaves the developer's machine. They can block, log, or modify the action before it happens.

**GitHub Actions workflows**, by contrast, are triggered by *repository events* — events that only occur after the agent has already completed its work and pushed a commit:

| Trigger | When it fires |
| --- | --- |
| `push` | After `git push` completes |
| `pull_request` | After a PR is opened or updated |
| `schedule` | On a cron schedule, independent of agent activity |

There is no GitHub Actions trigger that fires *before* a file is written, *before* a tool is called, or *during* an active coding session. By the time any workflow runs, the agent session is over.

> **Key takeaway:** Runtime hooks operate inside the agent session. GitHub workflows operate on repository events after the agent has already performed work. They solve different problems.

---

## Comparison Table

| Capability | Runtime Hook | GitHub Workflow |
| --- | :---: | :---: |
| Before tool execution | ✅ Yes | ❌ No |
| After file modification | ✅ Yes | ❌ No |
| Block a command before it runs | ✅ Yes | ❌ No |
| After PR creation | ❌ No | ✅ Yes |
| After push to repository | ❌ No | ✅ Yes |
| Branch protection enforcement | ❌ No | ✅ Yes |
| Required code review | ❌ No | ✅ Yes |
| Environment approval gate | ❌ No | ✅ Yes |
| Runs without a commit | ✅ Yes | ❌ No |
| Enforced by GitHub platform | ❌ No | ✅ Yes |

---

## Runtime Agent Controls

Runtime hooks are defined in the agent framework configuration (for example, Claude Code's `settings.json` or an MCP server). They execute synchronously within the agent process.

**Common hook types:**

- `BeforeToolCall` — inspect or block a tool invocation before it runs (e.g., prevent deletion of protected files).
- `AfterToolCall` — log or validate the result of a tool call.
- `BeforeFileWrite` — scan content for secrets or policy violations before writing to disk.
- `AfterFileEdit` — run a linter or formatter immediately after a file is changed.
- `BeforeCommandExecution` — allow-list or block shell commands before they execute.

**Use cases:**

- Prevent the agent from writing credentials to disk.
- Automatically format code after every file edit.
- Emit structured audit logs for every tool call.
- Block destructive commands (`rm -rf`, `git push --force`) in real time.

---

## GitHub Repository Controls

GitHub controls activate on repository events and are enforced by the GitHub platform, independent of any agent or developer.

**Common controls:**

- **Push trigger** — run CI (tests, lint, security scans) on every pushed commit.
- **Pull Request trigger** — enforce review workflows, run checks, and block merge until all requirements are met.
- **Required status checks** — block merge if a workflow fails.
- **CODEOWNERS** — automatically request review from designated owners when protected files change.
- **Environment approvals** — require a human to approve before a deployment reaches a sensitive environment.

**Use cases:**

- Block a PR from merging if tests fail or secrets are detected in the diff.
- Require two approvals before any change to `.github/workflows/`.
- Gate production deployments behind a named team approval.

---

## How Both Layers Complement Each Other

```
Agent Session                      Repository
─────────────────────────────      ─────────────────────────────
BeforeToolCall hook           →    (nothing yet)
  └─ block if tool is unsafe

AfterFileEdit hook            →    (nothing yet)
  └─ run linter in-process

BeforeCommandExecution hook   →    (nothing yet)
  └─ block rm -rf

git push                      →    Push trigger fires
                                     └─ secrets scan
                                     └─ unit tests

PR opened                     →    PR trigger fires
                                     └─ CODEOWNERS review
                                     └─ required checks

Merge approved                →    Environment gate fires
                                     └─ production approval
```

Runtime hooks catch problems **before** code reaches the repository.  
GitHub controls catch problems **after** code reaches the repository.  
Together they provide defence in depth.

---

## See Also

- [Topic 6: Guardrails and Accountability](06-guardrails-and-accountability.md)
- [Lab 07: Runtime Controls](../tutorials/07-runtime-controls-lab.md)
- [Diagram: Runtime Hooks Comparison](diagrams/runtime-hooks-comparison.mmd)

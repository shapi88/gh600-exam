# Topic 7: Agent Hooks & Lifecycle Controls

## Key Concepts and Sub-Topics

- **Agent lifecycle hooks** — callback points fired during an agent's execution cycle (before a tool call, after a file write, before a shell command, etc.)
- **Hook-based governance** — policy checks executed inside the agent runtime, before the agent takes an action
- **Platform governance** — policy checks enforced by GitHub outside the agent (branch protection, CODEOWNERS, environment approvals, required status checks)
- **Hook vs. guardrail** — hooks are advisory by default and depend on the agent respecting them; platform controls are enforced independently
- **Hybrid governance model** — combining fast hook-level feedback with authoritative platform enforcement

---

## Common Pitfalls / Anti-Patterns

- Treating hooks as a substitute for platform controls — hooks can be bypassed if the agent is replaced or misconfigured.
- Missing audit trails for hook decisions — hook outcomes must be logged or surfaced in a PR comment to be auditable.
- Relying on a single control layer — safety requires hooks (speed), workflow triggers (automation), and branch protection (authority) working together.
- Applying the same hook to every action regardless of risk level — over-hooking creates friction without adding safety.

---

## Step-by-Step Tutorial

**Goal:** Understand when to use hooks, when to rely on platform controls, and how to design a hybrid model.

1. **Identify the agent lifecycle events relevant to your workflow:**

   | Event | Example action |
   | --- | --- |
   | Before tool execution | Agent is about to call an external API |
   | After tool execution | Agent receives a tool result |
   | Before file write | Agent is about to modify a file |
   | After file modification | Agent has written to disk |
   | Before command execution | Agent is about to run a shell command |
   | Before deployment | Agent is about to trigger a deploy |

2. **Classify each event by risk:**

   | Risk level | Characteristic | Example |
   | --- | --- | --- |
   | Low | Reversible, internal, no external effect | Read a file |
   | Medium | Persistent, limited blast radius | Write to a feature branch |
   | High | Irreversible or externally visible | Deploy to production, modify `CODEOWNERS` |

3. **Map each risk level to a governance layer:**

   | Risk level | Governance layer | Rationale |
   | --- | --- | --- |
   | Low | Hook only | Fast feedback, no platform overhead |
   | Medium | Hook + workflow trigger | Hook blocks locally; workflow validates on GitHub |
   | High | Hook + branch protection + environment approval | Platform enforcement is the authoritative layer |

4. **Understand the authoritative chain for high-risk actions:**

   ```
   Agent
     ↓
   Hook Validation  (advisory — agent runtime)
     ↓
   Pull Request     (required — GitHub platform)
     ↓
   GitHub Actions   (required status check)
     ↓
   Branch Protection (required review + status check)
     ↓
   Environment Approval (required reviewer gate)
     ↓
   Production
   ```

5. **Apply the mapping table — GitHub equivalents for common hook events:**

   | Agent Hook | GitHub Alternative | Control type |
   | --- | --- | --- |
   | Before deployment | Environment approval | Preventive |
   | Before merge | Branch protection rule | Preventive |
   | After PR creation | GitHub Actions `pull_request` trigger | Detective + Advisory |
   | After code change | Required status check (validation workflow) | Detective + Preventive |
   | Policy validation | Required status check | Preventive |
   | Before file write to protected path | CODEOWNERS + required review | Preventive |

---

## Control Classification

Every governance control belongs to one of four categories:

| Category | Meaning | Examples |
| --- | --- | --- |
| **Advisory** | Guides behavior; agent can override | Hook instruction, `copilot-instructions.md` policy |
| **Preventive** | Blocks the action before it happens | Branch protection, environment approval gate |
| **Detective** | Detects the action after it happens | Audit log, workflow run record, PR comment |
| **Auditable** | Leaves a permanent, tamper-evident record | Workflow log, PR history, environment deployment record |

---

## Governance Comparison

### Hook-based governance

- Executes inside the agent runtime
- Fastest feedback loop — the agent knows immediately
- Local to the agent instance — not enforced if the agent is replaced or the hook is disabled
- Harder to audit unless the agent explicitly logs the decision
- Appropriate for: fast validation, low-to-medium risk checks, advisory policy

### Platform governance

- Executes outside the agent on GitHub infrastructure
- Enforced regardless of which agent or user triggers the action
- Centrally auditable through GitHub's audit log, workflow logs, and PR history
- Appropriate for: high-risk actions, compliance requirements, authoritative enforcement

---

## Practical Scenarios

### Scenario 1 — Preventing edits to protected files

**Situation:** An agent attempts to edit `.github/workflows/guardrails-check.yml`.

| Layer | Control | Effect |
| --- | --- | --- |
| Hook | Agent checks `copilot-instructions.md` stop conditions | Advisory stop |
| Platform | CODEOWNERS requires human review for `.github/workflows/**` | Preventive — PR cannot merge without required reviewer |
| Platform | Branch protection requires status checks | Preventive — CI must pass |

**Key point:** If the hook is ignored, CODEOWNERS and branch protection still block the merge.

### Scenario 2 — Preventing unsafe deployments

**Situation:** An agent triggers a deployment workflow targeting the `production` environment.

| Layer | Control | Effect |
| --- | --- | --- |
| Hook | Agent checks stop condition: "Stop before any action that targets `production`" | Advisory stop |
| Platform | Environment protection rule requires a named reviewer | Preventive — deployment paused until human approves |
| Platform | Workflow log records the deployment trigger, approver, and timestamp | Auditable |

**Key point:** The environment approval gate is enforced by GitHub regardless of agent instructions.

### Scenario 3 — Detecting policy violations

**Situation:** An agent commits a change that adds a hardcoded credential.

| Layer | Control | Effect |
| --- | --- | --- |
| Hook | Agent is instructed never to store secrets in source code | Advisory — depends on agent compliance |
| Platform | `guardrails-check.yml` secret-scan step runs on every push | Detective — flags the violation |
| Platform | Required status check blocks the PR from merging if the scan fails | Preventive |
| Platform | PR history records which commit introduced the credential | Auditable |

**Key point:** The platform detects and blocks even when the agent-level instruction was not followed.

---

## Exam-Style Practice Questions

**Q1.** An agent has a hook that checks for policy violations before writing a file. A reviewer asks whether this is sufficient to prevent unauthorised changes to `CODEOWNERS`. What is the correct answer?

> **A.** No. Hooks execute inside the agent runtime and are advisory. CODEOWNERS enforcement is a platform-level control that applies regardless of the hook. Both layers are needed.

---

**Q2.** Which control type prevents an agent from deploying to production without a human approval, even if the agent ignores its stop conditions?

> **A.** A GitHub Environment protection rule with a required reviewer. This is a **preventive** platform control that operates independently of agent instructions.

---

**Q3.** A workflow is configured to run on `pull_request` and validates agent-produced code. Which control category does this represent?

> **A.** **Detective** (it detects issues after the PR is created) and **preventive** if it is configured as a required status check (it blocks merging until it passes).

---

**Q4.** An organisation stores all its agent governance policy exclusively in `copilot-instructions.md`. What is the main risk?

> **A.** `copilot-instructions.md` is advisory — it guides agent behavior but is not enforced by GitHub. Any policy that must be authoritative requires a platform control (branch protection, CODEOWNERS, environment rule, or required status check).

---

**Q5.** Rank the following controls from most to least authoritative for preventing an unsafe merge to `main`:

1. A stop condition in `copilot-instructions.md`
2. A required status check in branch protection
3. A hook that validates the diff before the agent opens a PR
4. A CODEOWNERS rule requiring human review

> **A.** Most authoritative → least authoritative: **2 (required status check), 4 (CODEOWNERS required review), 3 (hook — advisory but runs before PR), 1 (prompt instruction — advisory only)**. Controls 2 and 4 are platform-enforced and cannot be bypassed by the agent.

---

**Q6.** What is the primary advantage of hook-based governance over platform governance?

> **A.** Speed. Hooks provide immediate feedback inside the agent runtime before a PR is even opened, reducing the round-trip time for catching low-risk policy violations.

---

**Q7.** A deployment pipeline uses the following sequence: agent → hook validation → pull request → GitHub Actions → branch protection → environment approval → production. At which point does platform authority begin?

> **A.** At the **pull request** stage. Everything from the pull request onward is enforced by GitHub's platform controls and is auditable in the GitHub audit log.

---

## Complete Working Example

### Hook-equivalent GitHub Actions workflow (conceptual YAML)

The following is a reference example of how hook-like validation is implemented as a GitHub Actions required status check. **This pattern is the platform-enforcement equivalent of a pre-action hook.**

```yaml
# Conceptual example — validates agent PRs before merge
# Mirrors the "before merge" hook event using a required status check

name: validate-agent-pr

on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  pull-requests: write

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Scope control — check for protected path edits
        run: |
          CHANGED=$(git diff --name-only origin/main...HEAD)
          echo "$CHANGED" | grep -E '^\.github/workflows/' && \
            echo "::error::Agent PR touches protected workflow files." && exit 1 || true

      - name: Secret scan
        run: |
          if grep -rE '(password|secret|token)\s*=\s*["\x27][^"]+["\x27]' --include='*.yml' --include='*.md' .; then
            echo "::error::Potential secret detected in diff."
            exit 1
          fi

      - name: Attribution check
        env:
          PR_BODY: ${{ github.event.pull_request.body }}
        run: |
          echo "$PR_BODY" | grep -qi "rationale" || \
            echo "::warning::PR description does not include a rationale section."
```

> **Exam note:** This workflow is a **detective + preventive** control. It is a required status check, so failing it blocks the merge (preventive). It runs after the PR is opened (detective). It is the platform-enforced equivalent of a "before merge" hook.

---

## Summary

| Concept | One-line definition |
| --- | --- |
| Agent hook | Callback inside the agent runtime — advisory by default |
| Workflow trigger | GitHub Actions event — detective or preventive depending on configuration |
| Branch protection | Platform rule — preventive, bypasses no one |
| CODEOWNERS | Required human review — preventive for sensitive paths |
| Environment approval | Human gate before deploy — preventive |
| Hybrid model | Hooks for speed, platform controls for authority |

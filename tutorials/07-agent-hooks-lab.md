# Lab 07: Agent Hooks & Lifecycle Controls — Hands-On Setup

## Goal

Understand agent lifecycle hooks, map them to equivalent GitHub platform controls, and build a governance model that combines hook-level feedback with platform-enforced authority. Verify that platform controls remain the authoritative enforcement layer even when hooks are present.

---

## Prerequisites

Complete [Lab 06](06-guardrails-lab.md). Confirm you are on the `main` branch.

```bash
cd gh600-practice
git checkout main && git pull
```

---

## Step 1 — Define the hook points for your agent

Agent hooks fire at specific points in the agent's execution cycle. The table below maps each hook event to the GitHub platform control that enforces the same boundary.

| Hook event | When it fires | GitHub platform equivalent |
| --- | --- | --- |
| Before tool execution | Agent is about to call an external tool | Required status check in CI |
| After tool execution | Agent received a tool result | Workflow log entry |
| Before file write | Agent is about to modify a file | CODEOWNERS + required review |
| After file modification | Agent has written to disk | `pull_request` workflow trigger |
| Before command execution | Agent is about to run a shell command | Workflow `run:` step with guard |
| Before deployment | Agent is about to trigger a deploy | Environment protection rule |

**Add hook stop conditions to `copilot-instructions.md`:**

```bash
git checkout -b feat/hook-stop-conditions
cat >> .github/copilot-instructions.md << 'EOF'

## Agent hook stop conditions
- Stop before writing to any file matched by CODEOWNERS.
- Stop before executing any shell command that modifies the environment outside the repository.
- Stop before triggering any workflow that targets the `production` environment.
- Stop before calling any MCP server not listed in `.github/mcp-config.json`.
- Log the rationale for every tool call in the PR description.
EOF

git add .github/copilot-instructions.md
git commit -m "Add hook stop conditions to copilot-instructions.md (Lab 07)"
git push origin feat/hook-stop-conditions
```

Open a PR from `feat/hook-stop-conditions` into `main`. Merge after human review.

---

## Step 2 — Create a PR validation workflow (platform equivalent of a before-merge hook)

This workflow runs on every pull request and acts as the platform-enforced equivalent of a "before merge" agent hook. It checks for protected path edits, potential secrets, and missing attribution.

```bash
cat > .github/workflows/validate-agent-pr.yml << 'EOF'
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
        with:
          fetch-depth: 0

      - name: Scope control — protected paths
        run: |
          CHANGED=$(git diff --name-only origin/main...HEAD)
          echo "Changed files:"
          echo "$CHANGED"
          if echo "$CHANGED" | grep -E '^\.github/workflows/'; then
            echo "::error::PR touches protected workflow files. Human review required."
            exit 1
          fi

      - name: Secret scan
        run: |
          if grep -rE '(password|secret|api_key)\s*[:=]\s*["'"'"'][^"'"'"']{8,}["'"'"']' \
               --include='*.yml' --include='*.md' --include='*.json' .; then
            echo "::error::Potential secret detected."
            exit 1
          fi

      - name: Attribution check
        env:
          PR_BODY: ${{ github.event.pull_request.body }}
        run: |
          if ! echo "$PR_BODY" | grep -qi "rationale\|what changed\|why"; then
            echo "::warning::PR body does not include a rationale. Add a description explaining what changed and why."
          fi
EOF

git add .github/workflows/validate-agent-pr.yml
git commit -m "Add validate-agent-pr workflow (Lab 07)"
git push origin feat/validate-agent-pr
```

Open a PR from `feat/validate-agent-pr` into `main`.

> **Important:** Adding this workflow file requires human review per the CODEOWNERS rule for `.github/workflows/**`. Open a PR and have a human approve it before merging. This is intentional — it demonstrates that even adding new governance controls requires platform-enforced oversight.

---

## Step 3 — Add a pre-merge guardrail workflow

This workflow fires before a merge is allowed and acts as the authoritative "before merge" platform control.

```bash
cat > .github/workflows/pre-merge-guardrail.yml << 'EOF'
name: pre-merge-guardrail

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  statuses: write

jobs:
  guardrail:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Verify agent attribution
        run: |
          COMMIT_MSG=$(git log -1 --pretty=%B)
          echo "Last commit message: $COMMIT_MSG"
          if echo "$COMMIT_MSG" | grep -qi "wip\|do not merge\|temp\|fixme"; then
            echo "::error::Commit message indicates work in progress. Do not merge."
            exit 1
          fi

      - name: Check diff size
        run: |
          FILES=$(git diff --name-only origin/main...HEAD | wc -l)
          echo "Files changed: $FILES"
          if [ "$FILES" -gt 10 ]; then
            echo "::warning::Large diff ($FILES files). Consider splitting into smaller PRs."
          fi
EOF

git add .github/workflows/pre-merge-guardrail.yml
git commit -m "Add pre-merge-guardrail workflow (Lab 07)"
git push origin feat/pre-merge-guardrail
```

Open a PR from `feat/pre-merge-guardrail` into `main` and have a human approve it before merging.

---

## Step 4 — Add a post-validation audit workflow

This workflow fires after a PR is merged and produces an audit record of every agent-assisted change.

```bash
cat > .github/workflows/post-validation-audit.yml << 'EOF'
name: post-validation-audit

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 2

      - name: Record audit entry
        run: |
          echo "=== Audit Entry ===" >> /tmp/audit.log
          echo "Timestamp: $(date -u +%Y-%m-%dT%H:%M:%SZ)" >> /tmp/audit.log
          echo "Commit: $GITHUB_SHA" >> /tmp/audit.log
          echo "Actor: $GITHUB_ACTOR" >> /tmp/audit.log
          echo "Changed files:" >> /tmp/audit.log
          git diff --name-only HEAD~1 HEAD >> /tmp/audit.log
          cat /tmp/audit.log

      - name: Upload audit artifact
        uses: actions/upload-artifact@v4
        with:
          name: audit-${{ github.sha }}
          path: /tmp/audit.log
          retention-days: 90
EOF

git add .github/workflows/post-validation-audit.yml
git commit -m "Add post-validation-audit workflow (Lab 07)"
git push origin feat/post-validation-audit
```

Open a PR from `feat/post-validation-audit` into `main` and have a human approve it before merging.

---

## Step 5 — Make the validation workflow a required status check

Configure `validate-agent-pr` as a required status check so that it acts as a genuine preventive control.

**Via GitHub UI:**

1. Go to **Settings** → **Branches** → click **Edit** on the `main` rule.
2. Under **Require status checks to pass before merging**, search for `validate` and add `validate-agent-pr / validate`.
3. Also add `pre-merge-guardrail / guardrail`.
4. Click **Save changes**.

After this step, no PR can be merged into `main` unless both workflow jobs pass. This is the platform-enforced equivalent of a "before merge" hook — but it cannot be bypassed by the agent.

---

## Step 6 — Test the governance chain

### Test 1 — Attempt to edit a protected path

```bash
git checkout -b test/protected-path-edit
# guardrails-check.yml was created in Lab 06; use it to trigger the protected-path check
echo "# unauthorized edit" >> .github/workflows/guardrails-check.yml
git add .github/workflows/guardrails-check.yml
git commit -m "Test: edit protected workflow file"
git push origin test/protected-path-edit
```

> **Prerequisite:** `guardrails-check.yml` must exist from Lab 06. If it does not, substitute any existing file under `.github/workflows/`.

Open a PR from this branch. Observe:

- [ ] `validate-agent-pr` fails with "PR touches protected workflow files"
- [ ] CODEOWNERS blocks merge until a required reviewer approves
- [ ] The PR is auditable in GitHub's PR history

Clean up:

```bash
git checkout main
git push origin --delete test/protected-path-edit
```

### Test 2 — Attempt an unattributed change

```bash
git checkout -b test/no-attribution
echo "some change" >> topics/agent-hooks.md
git add topics/agent-hooks.md
git commit -m "fix"
git push origin test/no-attribution
```

Open a PR with an empty description. Observe:

- [ ] `validate-agent-pr` posts a warning about missing rationale
- [ ] The PR cannot merge without a required review (branch protection)

Clean up:

```bash
git checkout main
git push origin --delete test/no-attribution
```

### Test 3 — Verify audit artifact is produced after merge

After merging any PR:

1. Go to **Actions** → **post-validation-audit** → select the latest run.
2. Download the `audit-<sha>` artifact.
3. Confirm the artifact lists the changed files, actor, and timestamp.

---

## Step 7 — Diagram the complete control chain

The architecture diagram for this lab lives at [`topics/diagrams/hooks-vs-guardrails.mmd`](../topics/diagrams/hooks-vs-guardrails.mmd). It shows the full flow from agent action through hook validation, PR, GitHub Actions, branch protection, CODEOWNERS, environment approval, and production.

To render it locally:

```bash
npx @mermaid-js/mermaid-cli -i topics/diagrams/hooks-vs-guardrails.mmd -o /tmp/hooks-vs-guardrails.png
open /tmp/hooks-vs-guardrails.png
```

---

## Summary Table

| Control | Layer | Type | Enforced by |
| --- | --- | --- | --- |
| Hook stop condition in `copilot-instructions.md` | Agent runtime | Advisory | Agent (can be bypassed) |
| `validate-agent-pr` required status check | GitHub Actions | Detective + Preventive | GitHub platform |
| `pre-merge-guardrail` required status check | GitHub Actions | Preventive | GitHub platform |
| CODEOWNERS required review | Branch protection | Preventive | GitHub platform |
| Environment approval gate | Environment protection | Preventive | GitHub platform |
| `post-validation-audit` artifact | GitHub Actions | Auditable | GitHub platform |

**Key principle:** Hooks provide fast, local feedback. Platform controls provide authority. Neither replaces the other. A complete governance model uses both.

---

## Lab 07 Checklist

- [ ] Hook stop conditions added to `copilot-instructions.md`
- [ ] `validate-agent-pr.yml` workflow added (requires human approval via CODEOWNERS)
- [ ] `pre-merge-guardrail.yml` workflow added (requires human approval via CODEOWNERS)
- [ ] `post-validation-audit.yml` workflow added (requires human approval via CODEOWNERS)
- [ ] Both validation workflows set as required status checks for `main`
- [ ] Protected-path edit test passed (PR blocked by status check + CODEOWNERS)
- [ ] Unattributed change test passed (warning posted, PR blocked pending review)
- [ ] Audit artifact produced and downloaded after a merged PR
- [ ] Architecture diagram reviewed at `topics/diagrams/hooks-vs-guardrails.mmd`

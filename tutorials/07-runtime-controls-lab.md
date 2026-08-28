# Lab 07: Runtime Controls vs Repository Controls — Hands-On

## Goal

Understand and demonstrate the difference between agent runtime hooks (which fire *inside* a coding session) and GitHub repository controls (which fire *after* code is pushed). Configure a representative example of each, then verify that the two layers complement each other.

---

## Prerequisites

Complete [Lab 06](06-guardrails-lab.md). Confirm you are on the `main` branch of your practice repository.

```bash
cd gh600-practice
git checkout main && git pull
```

---

## Part 1 — Runtime Controls (Agent-Side Hooks)

Runtime hooks are configured in the agent framework itself. The examples below use Claude Code's `settings.json` format, but the concepts apply to any hook-capable agent runtime.

### Step 1 — Understand what a runtime hook can intercept

Runtime hooks fire synchronously inside the agent process at the following moments:

| Hook | When it fires |
| --- | --- |
| `BeforeToolCall` | Before the agent invokes any tool |
| `AfterToolCall` | After a tool returns its result |
| `BeforeFileWrite` | Before the agent writes or overwrites a file |
| `AfterFileEdit` | After the agent saves a change to a file |
| `BeforeCommandExecution` | Before the agent runs a shell command |

These hooks have **no dependency on git** or GitHub. They execute even if the agent never commits anything.

### Step 2 — Simulate a BeforeFileWrite hook check

Create a helper script that represents the logic a `BeforeFileWrite` hook would execute:

```bash
mkdir -p .agent-hooks

cat > .agent-hooks/before-file-write.sh << 'EOF'
#!/usr/bin/env bash
# Simulates a BeforeFileWrite hook.
# A real hook would receive the target path and content as arguments.
FILE="$1"

# Block writes to protected paths
PROTECTED_PATTERNS=(".github/workflows/" "CODEOWNERS" ".github/copilot-instructions.md")
for pattern in "${PROTECTED_PATTERNS[@]}"; do
  if [[ "$FILE" == *"$pattern"* ]]; then
    echo "HOOK BLOCKED: $FILE matches protected pattern '$pattern'" >&2
    exit 1
  fi
done

# Block files that contain obvious secret patterns
if grep -qE '(password|secret|token)\s*=\s*["\x27][^"]+["\x27]' "$FILE" 2>/dev/null; then
  echo "HOOK BLOCKED: $FILE appears to contain a hardcoded secret" >&2
  exit 1
fi

echo "HOOK ALLOWED: $FILE"
exit 0
EOF

chmod +x .agent-hooks/before-file-write.sh
```

Test the hook against a safe file and a protected path:

```bash
# Should be allowed
touch /tmp/safe-file.py
echo 'print("hello")' > /tmp/safe-file.py
.agent-hooks/before-file-write.sh /tmp/safe-file.py

# Should be blocked (protected path)
.agent-hooks/before-file-write.sh ".github/workflows/ci.yml"

# Should be blocked (hardcoded secret)
echo 'password = "hunter2"' > /tmp/bad-file.py
.agent-hooks/before-file-write.sh /tmp/bad-file.py
```

Expected output:

```
HOOK ALLOWED: /tmp/safe-file.py
HOOK BLOCKED: .github/workflows/ci.yml matches protected pattern '.github/workflows/'
HOOK BLOCKED: /tmp/bad-file.py appears to contain a hardcoded secret
```

### Step 3 — Simulate a BeforeCommandExecution hook

```bash
cat > .agent-hooks/before-command-exec.sh << 'EOF'
#!/usr/bin/env bash
# Simulates a BeforeCommandExecution hook.
COMMAND="$*"

BLOCKED_COMMANDS=("rm -rf" "git push --force" "chmod 777" "curl.*\| bash")
for blocked in "${BLOCKED_COMMANDS[@]}"; do
  if echo "$COMMAND" | grep -qE "$blocked"; then
    echo "HOOK BLOCKED: '$COMMAND' matches dangerous pattern '$blocked'" >&2
    exit 1
  fi
done

echo "HOOK ALLOWED: $COMMAND"
exit 0
EOF

chmod +x .agent-hooks/before-command-exec.sh
```

Test it:

```bash
.agent-hooks/before-command-exec.sh "npm test"
.agent-hooks/before-command-exec.sh "rm -rf /tmp/scratch"
.agent-hooks/before-command-exec.sh "git push --force origin main"
```

### Step 4 — Key observation

Notice that **none of these checks require a network connection, a GitHub token, or a commit**. They fire immediately, before any code leaves the machine. No GitHub workflow can replicate this behaviour because GitHub workflows only start after a `git push`.

---

## Part 2 — Repository Controls (GitHub-Side)

### Step 5 — Verify branch protection is active

```bash
# Attempt to push directly to main (should be blocked if branch protection is configured)
git checkout main
echo "# direct push test" >> README.md
git add README.md
git commit -m "test: direct push to main"
git push origin main
```

If branch protection is correctly configured, the push will be rejected with a message such as:

```
remote: error: GH006: Protected branch update failed for refs/heads/main.
```

This control fires **after** the agent has already written the file and made the commit — a runtime `AfterFileEdit` hook would have had to catch problems earlier.

### Step 6 — Verify a required status check blocks merge

Open a pull request from a feature branch and observe that GitHub blocks the merge button until the required workflow passes. This is a repository control — it cannot fire before the PR exists.

### Step 7 — Verify CODEOWNERS triggers a review request

Make a change to a file listed in `CODEOWNERS` (for example, `.github/copilot-instructions.md`) on a feature branch and open a PR. Confirm that the designated owner is automatically added as a required reviewer.

---

## Part 3 — Compare the Two Layers

### Step 8 — Complete the comparison matrix

After completing Parts 1 and 2, fill in this matrix from your own observations:

| Scenario | Caught by runtime hook? | Caught by GitHub control? |
| --- | --- | --- |
| Agent tries to write a hardcoded password to a file | ✅ `BeforeFileWrite` | ✅ Secret scanning (after push) |
| Agent tries to delete a protected file | ✅ `BeforeFileWrite` | ✅ CODEOWNERS (after PR) |
| Agent tries to run `rm -rf` | ✅ `BeforeCommandExecution` | ❌ No equivalent |
| PR is opened without passing tests | ❌ No equivalent | ✅ Required status checks |
| Code is pushed directly to `main` | ❌ No equivalent | ✅ Branch protection |
| Deployment to production without approval | ❌ No equivalent | ✅ Environment gate |

### Step 9 — Write your conclusion

In a markdown file called `notes/lab-07-reflection.md`, answer the following questions:

1. At which layer would you enforce a policy that prevents the agent from calling an external API without explicit permission?
2. At which layer would you enforce a policy that all PRs require two human approvals?
3. Give one example of a risk that **only** runtime hooks can address.
4. Give one example of a risk that **only** GitHub repository controls can address.

---

## Clean Up

```bash
# Remove the hook scripts (these were illustrative only)
rm -rf .agent-hooks
git checkout main
```

---

## Summary

| Layer | When it runs | Enforced by | Can block before commit? |
| --- | --- | --- | --- |
| Runtime hooks | During agent session | Agent framework | ✅ Yes |
| GitHub workflow triggers | After `git push` or PR | GitHub platform | ❌ No |
| Branch protection / CODEOWNERS | At PR/push time | GitHub platform | ❌ No |

Runtime hooks catch problems **inside** the session. Repository controls catch problems **after** the session. A robust governance strategy uses both.

---

## See Also

- [Topic 7: Runtime Hooks vs Workflows](../topics/runtime-hooks-vs-workflows.md)
- [Lab 06: Guardrails & Accountability](06-guardrails-lab.md)

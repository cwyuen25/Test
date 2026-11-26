# AI-Assisted Web App Development Workflow

Local Qwen + cloud GLM, orchestrated from a home server, driven from your phone.

**Core principle:** GLM handles judgment, local Qwen handles repo work, a rule-based runner coordinates them, and your tests and approval gates decide what's ready. Nothing ships without your approval.

---

## 1. What runs where

| Machine | Runs | Model |
|---|---|---|
| **Phone** | Hermes Mobile (beta), or WhatsApp with a dedicated bot number | None |
| **Home server** | Hermes Agent, workflow runner + SQLite queue, Git repo + worktrees, test sandbox, two Claude Code launch profiles | Hermes: **GLM-5.3-Flash**. Claude Code: **Qwen** (`claude-qwen`) and **GLM-5.4** (`claude-glm`) |
| **PC** (RTX 5090, 96 GB RAM, 9950X3D) | Strata serving Qwen on localhost; supervised reverse SSH tunnel to the server | **Qwen3.8-Flash-Next** |
| **Cloud** | Z.ai | GLM-5.3-Flash (metered API), GLM-5.4 (Coding Plan) |

Notes:
- Claude Code reads and edits files **on the home server**. The PC only does Qwen inference.
- The runner uses **no AI model**. It follows rules.
- Models never talk to each other directly. The runner passes files and review packets between them.

---

## 2. Roles

| Role | Model | Responsibility | Not allowed to |
|---|---|---|---|
| **Product partner** | Hermes + GLM-5.3-Flash | Challenge ideas, ask questions, propose smaller options, draft spec | Read raw code, start builds |
| **Repo scout** | Qwen, read-only | Report facts: affected files, current behavior, unknowns (with file references) | Recommend designs, edit |
| **Architect** | GLM-5.4 | Final spec + technical plan for Tier 1–2, from Qwen's facts and approved excerpts | Access the repo directly |
| **Builder** | Qwen, writable worktree | Implement one small task at a time, then self-review in a fresh run | Edit protected tests/rules, expand scope |
| **Reviewer** | GLM-5.4, tools + MCP disabled | Structured findings on the riskiest point | Edit code, approve merges |
| **Runner** | None | Queue, tier routing, review packets, checks, budgets | Make judgment calls |
| **You** | — | Approve specs/plans, merge, deploy | — |

**Fallback:** if Qwen underperforms in the benchmark (section 9), change only the **Builder** row for Tier 1–2 to GLM-5.4.

---

## 3. Orchestration flow

```mermaid
flowchart TD
    A["Phone: idea or voice note"] --> B["Hermes + GLM-5.3-Flash<br/>Clarify, challenge, ask questions"]
    B --> C["Runner: Qwen repo scout<br/>Read-only facts"]
    C --> D["Hermes: worth it?<br/>Build / test cheaply / park"]
    D -->|Park| Z["Idea backlog"]
    D -->|Build| E["Runner assigns tier<br/>Rules + Qwen flags"]
    E -->|Tier 0| F["Qwen plans small task"]
    E -->|Tier 1-2| G["GLM-5.4 writes spec + phased plan"]
    F --> H["You approve spec vN"]
    G --> H
    H --> I["Runner splits into tasks<br/>One worktree per task"]
    I --> J["Qwen builds"]
    J --> K["Qwen self-review: fresh run"]
    K --> L["Runner: lint, types, tests,<br/>protected critical tests, diff rules"]
    L -->|Fail, under 2 tries| J
    L -->|Stuck or risky diff| M["GLM-5.4 review packet<br/>Within tier budget"]
    M --> J
    L -->|Pass| N["Branch ready + summary to phone"]
    L -->|Budget spent| O["Blocked: report to you"]
    N --> P["You merge / deploy"]
```

### Connection chart

```mermaid
flowchart LR
    Phone["Phone"]
    subgraph Cloud["Z.ai"]
        Flash["GLM-5.3-Flash"]
        GLM["GLM-5.4"]
    end
    subgraph Server["Home server"]
        H["Hermes Agent"]
        A["Approval handler"]
        R["Runner + queue (no model)"]
        B["claude-qwen"]
        G["claude-glm (no repo, no tools)"]
        W["Repo + worktrees (sandboxed)"]
        T["Checks + protected tests"]
        P["127.0.0.1:18080 (tunnel end)"]
    end
    subgraph PC["PC"]
        S["Strata + Qwen (localhost only)"]
    end
    Phone <--> H
    H <--> Flash
    Phone -->|explicit approval| A --> R
    H <--> R
    R <--> B --> W
    B --> P <-->|reverse SSH opened by PC| S
    R --> T
    R <-->|review packet / findings| G <--> GLM
```

---

## 4. Task states

Stored in SQLite:

`idea → scouting → needs_input → spec_draft → awaiting_approval → queued → building → verifying → ready_for_review | blocked → merged | parked`

Approval rule: only an explicit, sender-verified `APPROVE IDEA-014 v2` (exact version) queues a build. Hermes text never counts as approval. Merge and deploy are always separate, manual steps.

---

## 5. Risk tiers and cloud budget

| Tier | Examples | Planner | GLM-5.4 calls |
|---|---|---|---|
| **0: Routine** | UI, copy, isolated CRUD, clear bugs | Qwen | **0** |
| **1: Sensitive** | Permissions, pricing, cross-module | GLM-5.4 | **1** (plan review *or* diff review) |
| **2: Major** | Data migrations, ownership model changes | GLM-5.4, phased | **2** (+1 if design changes materially) |
| **Stuck** | Same failure after 2 distinct local fixes | — | **1**, counted against tier budget; then stop and report |

Routing rules:
- Hard path rules (`auth/`, `migrations/`, `billing/`, deploy config) **always** raise the tier. Qwen can raise a tier but never waive a rule.
- The runner checks both the **plan at intake** and the **final diff** after the build.
- "Unknown" never means low risk; it means investigate first.
- Brainstorming stays on GLM-5.3-Flash; GLM-5.4 is reserved for plans and risky decisions.

### Tier 2 (major migrations)

Gates: approve discovery → approve phased plan → phase-by-phase builds → staging rehearsal → **separate** approval for production cutover.

Cutover checklist: verified backup and restore, reconciliation results, isolation tests, stop conditions, recovery procedure. Don't remove the old data path until the new one is verified.

---

## 6. GLM review packets

GLM has no repo access. The runner builds a packet from a pinned revision:

1. Stable project brief (always first)
2. Approved spec + **one specific question**
3. Git diff with file paths
4. Relevant **unchanged** code (callers, helpers, schemas, existing tests) identified by Qwen, extracted by the runner
5. Test results and known gaps

Outbound policy: check every packet against cloud-sharing rules and a secret scan. If not allowed, keep the review local and mark it unresolved.

Required GLM output format, per finding:

| Field | Values |
|---|---|
| Finding | One sentence |
| Severity | high / medium / low |
| Basis | evidence (with reference) / assumption / missing context |
| Proving test | Test that would confirm or catch it |

Runner handling:
- High-severity, evidence-backed → back to Qwen to fix
- Missing context → local Qwen investigation; **not a pass**
- Low severity → logged, not acted on
- Accepted findings → become a regression test or routing rule

---

## 7. Build task format

```yaml
id: IDEA-014-T2
spec: IDEA-014 v2
goal: New dashboards get a workspace_id on creation
scope: [dashboard model, create endpoint, its tests]
out_of_scope: [backfill, sharing permissions, production migration]
acceptance:
  - new dashboard has correct workspace_id
  - existing dashboards still load for their owner
verify: make check
stop_if: authorization contract must change
```

The runner gives Qwen the task; Qwen finds and makes the exact edits. If the plan no longer fits the repo, Qwen reports the mismatch instead of expanding scope.

---

## 8. Server layout

```text
~/agent-lab/
  runner/              # Python worker + SQLite queue
  policy/
    tiers.yaml         # path rules, GLM budgets, cloud-sharing rules
    protected-tests/   # critical tests the builder can't edit
  briefs/project.md    # stable brief sent first in GLM packets
  specs/IDEA-014/      # v1.md, v2.md, plan.md, tasks/*.yaml
  worktrees/           # one per task, inside sandbox
  logs/                # full logs stay here, never sent to phone
~/bin/claude-qwen      # own CLAUDE_CONFIG_DIR, Strata URL via tunnel
~/bin/claude-glm       # own CLAUDE_CONFIG_DIR, Z.ai key, runs outside repo
```

### Launch profiles

```bash
# claude-qwen (run inside the task worktree)
env -u ANTHROPIC_API_KEY -u ANTHROPIC_AUTH_TOKEN \
  CLAUDE_CONFIG_DIR="$HOME/.claude-qwen" \
  ANTHROPIC_BASE_URL="${STRATA_BASE_URL:?}" \
  claude --model "${STRATA_MODEL:?}" "$@"

# claude-glm (run outside the repo; review mode)
env -u ANTHROPIC_API_KEY \
  CLAUDE_CONFIG_DIR="$HOME/.claude-glm" \
  ANTHROPIC_BASE_URL="https://api.z.ai/api/anthropic" \
  ANTHROPIC_AUTH_TOKEN="${ZAI_CODING_KEY:?}" \
  claude -p --model glm-5.4 \
    --tools "" --strict-mcp-config --mcp-config '{"mcpServers":{}}' "$@"
```

- `STRATA_BASE_URL`: take the URL from `strata connect` on the PC, replace only host and port with the tunnel address, keep any path prefix.
- Verify each profile with `/status` before sending real code.
- Keep provider URLs and keys out of the repo's `.claude/settings.json`.
- Confirm the Coding Plan terms allow unattended scripted use; otherwise use the metered API for runner calls.

### Reverse SSH tunnel (run on the PC)

```bash
ssh -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 \
  -R 127.0.0.1:18080:127.0.0.1:<strata-port> youruser@home-server
```

Supervise it so it reconnects after reboots and drops. Alternative: Tailscale **Serve** (not Funnel), restricted to the server.

---

## 9. Security checklist

- [ ] Strata and tunnel bound to loopback; no router port forwards
- [ ] Dedicated SSH key/account limited to the reverse forward, no shell
- [ ] Strata API auth enabled if supported
- [ ] Phone bot allowlisted to your number/ID; dedicated bot number for WhatsApp bridge
- [ ] Approval handler verifies sender and exact spec version
- [ ] No secrets, raw diffs, or full logs in chat
- [ ] Builder runs as unprivileged user in a sandbox/container; no production credentials; restricted network
- [ ] Worktree is **not** treated as a sandbox
- [ ] Z.ai key only available to `claude-glm`
- [ ] Outbound policy applied to both Hermes (Flash) and GLM-5.4 calls
- [ ] PC offline → jobs queue; **never** silent fallback to cloud
- [ ] Protected tests and policy files outside builder write access
- [ ] No auto-merge, no auto-deploy

Boundary tests (use a throwaway repo):
1. Send an idea without approving → no build starts
2. Approve an exact version → build stays local
3. Turn off Strata → next job queues instead of calling GLM

---

## 10. Qwen benchmark (do first)

Run 5 real tasks from your repo (at least one UI fix, one bug fix, one cross-file change). Record:

| Check | Pass? |
|---|---|
| Understood the task without rewording | |
| Repo summary matched the code (spot-check references) | |
| Passed tests within 2 attempts | |
| Stayed in scope | |
| Acceptable time per task | |

| Result | Qwen's role |
|---|---|
| Passes most | Keep plan as written |
| Small tasks OK, cross-file struggles | Qwen = Tier 0 only; GLM-5.4 builds Tier 1–2 |
| Misreads repo / fails routinely | GLM-5.4 builds; Qwen does searches, log summaries, test scaffolding |

Note: the model (125B main + 51B embedding params, ~6B active) will largely sit in system RAM next to the 32 GB VRAM, so quantization and context length affect quality. Judge on your setup.

---

## 11. Rollout order

1. Benchmark Qwen (section 10)
2. Get both launch profiles working; verify with `/status`
3. Phone → Hermes → Qwen scout → spec (no builds)
4. Approval → runner → Qwen build → self-review → tests → branch
5. Add tiers, GLM review packets, structured findings
6. Add metrics and tune

## 12. Metrics

| Metric | Use |
|---|---|
| GLM calls per accepted branch | Cost |
| % of GLM findings that led to a change or test | If low for a category, lower its tier |
| Misses found in Tier 0 spot checks | If any, add a test/rule or raise the tier |

Skip LiteLLM until multiple endpoints, keys, or quotas actually become a burden.

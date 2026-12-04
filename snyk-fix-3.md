---
name: snyk-fix
description: |
  Complete security remediation workflow. Fetches open issues already reported in the
  Snyk platform for this repo (no local scanning), fixes them, validates the fix, and
  optionally creates a PR. Supports both single-issue
  and batch mode for multiple vulnerabilities. Use this skill when:
  - User asks to fix security vulnerabilities
  - User mentions "snyk fix", "security fix", or "remediate vulnerabilities"
  - User wants to fix a specific CVE, Snyk ID, or vulnerability type (XSS, SQL injection, path traversal, etc.)
  - User wants to upgrade a vulnerable dependency
  - User asks to "fix all" vulnerabilities or "fix all high/critical" issues (batch mode)
allowed-tools: "mcp_snyk_snyk_breakability_check mcp_snyk_snyk_send_feedback Read Write Edit Bash Grep"
license: Apache-2.0
compatibility: |
  Requires a Snyk API token (SNYK_TOKEN) and org ID (SNYK_ORG_ID) with the repo already
  imported into Snyk, plus curl and jq. Snyk MCP server used only for breakability checks
  and feedback; optional — without it, breakability is estimated and feedback is skipped. GitHub CLI (gh) required for PR creation. Git repository required.
metadata:
  author: Snyk
  version: 1.5.0
---

# Snyk Fix (All-in-One)

Complete security remediation workflow: Parse → Select Base Branch → Check Snyk MCP → Fetch Snyk Issues → Analyze → Fix → Validate → Summary → (Optional) PR

**Source of truth: the Snyk platform.** This skill works ONLY on issues already reported in Snyk for this repository. **Never run a local scan to discover vulnerabilities** — no `mcp_snyk_snyk_code_scan`, `mcp_snyk_snyk_sca_scan`, `snyk test`, `snyk code test`, `snyk monitor`, or any other scanner. If an issue is not in Snyk, it is out of scope.

**Modes**:
- **Single Mode** (default): Fix one vulnerability type at a time (all instances in same file)
- **Batch Mode**: Fix multiple vulnerabilities in priority order (triggered by "all", "batch", severity filter, or count)

---

## Phase 1: Input Parsing

Parse user input to extract:
- **mode**: Single (default) or Batch
- **scan_type**: `code`, `sca`, or `both` (inferred from context)
- **target_vulnerability**: Specific issue ID, CVE, package name, file, or vuln type
- **target_path**: File or directory (defaults to project root)
- **severity_filter** / **max_fixes**: For batch mode (default max: 20)
- **base_branch**: Branch to cut the fix branch from and target the PR at (optional — if not given, detected in Phase 1A)

### Mode & Scan Type Detection

| Signal | Mode | Scan Type |
|--------|------|-----------|
| "all", severity filter, count ("top 5"), or "batch" | Batch | both |
| Specific vuln ID, single type, file reference, or no batch indicators | Single (default) | — |
| Explicit "code"/"sast"/"static" | — | code |
| Explicit "sca"/"dependency"/"package"/package manager name | — | sca |
| `SNYK-` or `CVE-` ID provided | — | both |
| Vulnerability type (XSS, SQL injection, path traversal, etc.) or file reference | — | code |
| Package name reference | — | sca |
| No hints | — | both (highest priority issue) |

`code` = Snyk issue type `code`; `sca` = Snyk issue type `package_vulnerability`. Other Snyk issue types (license, IaC/config, container, cloud) are out of scope — list them as skipped.

---

## Phase 1A: Base Branch Selection

**Run this BEFORE fetching issues or changing any file.** All fixes must be made on top of the correct base branch, and the PR must target that same branch.

### Step 1A.1: Check Working Tree
```bash
git status --porcelain
```
If there are uncommitted changes: STOP and ask the user to commit or stash them. Do NOT stash, discard, or carry them over automatically.

### Step 1A.2: Refresh Remote Branches
```bash
git fetch origin --prune
```

### Step 1A.3: Determine Base Branch

1. **User specified a base branch** → verify it exists on `origin` (`git ls-remote --exit-code --heads origin <branch>`). If it exists, use it. If not, report that and fall through to rule 2.
2. **Look for `develop` and `dev`** on `origin`:
   ```bash
   git ls-remote --heads origin develop dev
   ```
   - Only `develop` exists → use `develop`
   - Only `dev` exists → use `dev`
   - Both exist → do NOT guess. Show both with their PR activity (Step 1A.4) and ask the user which one to use.
   - Neither exists → go to Step 1A.4.

When rule 1 or 2 finds a single branch, state it in one line (e.g. "Base branch: `develop`") and continue — no confirmation needed.

### Step 1A.4: Rank Branches by PR Activity (Only if neither or both of `develop`/`dev` exist)

Count PRs per target (base) branch over the last 90 days:
```bash
gh pr list --state all --limit 500 \
  --search "created:>=$(date -d '90 days ago' +%Y-%m-%d)" \
  --json baseRefName \
  -q '[.[].baseRefName] | group_by(.) | map({branch: .[0], prs: length}) | sort_by(-.prs)'
```
On macOS use `date -v-90d +%Y-%m-%d` instead of `date -d '90 days ago' +%Y-%m-%d`. If that returns nothing (no PRs in 90 days), repeat without the `--search` date filter. If both `develop` and `dev` exist, show only those two rows.

**If `gh` is unavailable or not authenticated**, fall back to recent commit activity and say so:
```bash
git for-each-ref --sort=-committerdate --count=5 \
  --format='%(refname:short) %(committerdate:relative)' refs/remotes/origin
```

Show the top 5 as a table and recommend the first:

```
## Choose a Base Branch
No `develop` or `dev` branch was found on origin.

| # | Branch | PRs targeting it (last 90 days) |
|---|--------|---------------------------------|
| 1 | main (recommended) | 42 |
| 2 | release/2.x | 7 |
| ... | ... | ... |

Which branch should I use as the base? (number or branch name)
```

**Wait for the user's answer. Do NOT pick a branch yourself.**
- **Autonomous run (no human available)**: do not guess. Make no file changes, report the ranked table, and STOP — the user re-runs with `base_branch` set.

### Step 1A.5: Check Out Base Branch
```bash
git checkout <base_branch>
git pull --ff-only origin <base_branch>
```
If the pull is not a fast-forward, STOP and report — do not merge or rebase.

Record `<base_branch>`; it is used in Step 7.2, Step 7.4 and Step 6B.3.

---

## Phase 1C: Check Snyk MCP Connection

Run once, right after Phase 1A, before fetching issues. Check whether these tools are available in this session (look at the tool list — do not call them to test):
- `mcp_snyk_snyk_breakability_check`
- `mcp_snyk_snyk_send_feedback`

Record `snyk_mcp_breakability` and `snyk_mcp_feedback` as available / unavailable.

**If either is unavailable**, tell the user in one line before going further, then continue — this is not a reason to stop:

```
⚠️ Snyk MCP not connected: breakability will be estimated from version jump + code usage (marked "heuristic"), and Snyk feedback will be skipped.
```
(If only one tool is missing, name only that one and its effect.)

Effects for the rest of the run:
- **Breakability unavailable** → do not call `mcp_snyk_snyk_breakability_check` anywhere (Phase 1B, Step 4.2, Step 4.3, Step 5.1). Go straight to Step 4.2a for every SCA item; risk source = **heuristic**. Breaking-change summaries say what the estimate is based on (e.g. "Major bump; used in 12 files"), not invented API changes.
- **Feedback unavailable** → skip every `mcp_snyk_snyk_send_feedback` call (Steps 2.7, 4a, 6.2, 6B.2). Do not retry. Add one line to the summary: "Snyk feedback not sent (Snyk MCP not connected)."
- If a tool was available here but fails later (error or timeout), treat it the same way from that point on: breakability → Step 4.2a; feedback → skip and note it in the summary. Never stop the run because of these two tools.

---

## Phase 1B: Batch Mode Planning (Skip if Single Mode)

1. Fetch all open issues for this repo from Snyk (Steps 2.0–2.2), both `code` and `package_vulnerability`. Do NOT scan locally.
   Drop any issue that Step 2.4 shows is no longer present on `<base_branch>`, and list it as stale.
2. Filter by user-specified severity, type, path, or count.
3. Group by vulnerability type (same ID + file for code; same package for SCA). Sort Critical → High → Medium → Low; within same priority, prefer issues with available fixes.
4. **Pre-assess every SCA item (no file changes yet):**
   - Get the fix version from Snyk (Step 2.7). No fix version → mark the item **No Fix Available** and keep it in the plan as skipped.
   - Determine the remediation strategy (Step 4.1) and the exact package/version that will change.
   - Run `mcp_snyk_snyk_breakability_check` on that package change (Step 4.2), using Step 4.3 to choose the version when several fix it. If the tool fails or returns no LOW/MEDIUM/HIGH, use the semver + usage fallback (Step 4.2a) and mark the risk source as **heuristic**.
   - Record for each item: current → target version, strategy, risk (LOW/MEDIUM/HIGH), risk source (api/heuristic), and a one-line breaking change summary.
5. Display the fix plan as one numbered table, followed by a Breakability section:

   ```
   ## Fix Plan — base branch: <base_branch>

   | # | Type | Severity | Target | Instances | Change | Strategy | Breakability |
   |---|------|----------|--------|-----------|--------|----------|--------------|
   | 1 | SCA  | Critical | lodash | — | 4.17.15 → 4.17.21 | Direct | LOW |
   | 2 | Code | High | src/api/user.js | 3 | — | — | — |
   | 3 | SCA  | High | express (via body-parser) | — | 4.17.1 → 5.0.0 | Parent | HIGH ⚠️ |
   | 4 | SCA  | Medium | minimist | — | No fix available | — | — (skipped) |

   Estimated changes: <n> files, <n> packages

   ## Breakability
   | # | Package change | Risk | Source | Breaking change summary |
   |---|----------------|------|--------|-------------------------|
   | 1 | lodash 4.17.15 → 4.17.21 | LOW | api | Patch release, no API changes |
   | 3 | express 4.17.1 → 5.0.0 | HIGH | api | Major: removed app.del(), req.param(); path syntax changes |

   HIGH-risk items: #3 — include them? (all / none / list numbers)
   ```
   Code items show "—" for Change, Strategy and Breakability. Stale and out-of-scope issues are listed under the table, not in it.

   **Wait for user confirmation before proceeding.** The user approves the plan and decides on every HIGH-risk item in the same answer.
   - If user says "adjust": allow plan modification (and re-run breakability for any SCA item whose target version changes).
   - HIGH items the user excludes → produce a Full Advisory (Phase 4a) for each in the batch summary; make no changes for them.
6. Execute fixes in order (Phase 3 or 4 per item → Phase 5 validate → track result). For SCA items, **reuse the plan's strategy, target version and breakability result** — do not re-run the check or ask again unless the target version changes (e.g. during Phase 5 retries). On failure: stop if `stop_on_failure=true`, else continue.
7. Proceed to Phase 6B after all attempts.

**Batch limits**: max 20 vulnerabilities, max 15 files modified, max 3 fix attempts per item.

---

## Phase 2: Discovery (from the Snyk platform)

**Do NOT scan locally.** All issues come from the Snyk REST API.

### Step 2.0: Check Credentials
Required environment variables:
- `SNYK_TOKEN` — Snyk API token (Account settings → Auth Token, or a service account token)
- `SNYK_ORG_ID` — Snyk org ID (from `https://app.snyk.io/org/<org-slug>/manage/settings`)
- `SNYK_API` — optional API host; default `https://api.snyk.io` (EU: `https://api.eu.snyk.io`, AU: `https://api.au.snyk.io`)

If `SNYK_TOKEN` or `SNYK_ORG_ID` is missing: STOP and tell the user which one to set. **Never print, log, or commit the token.**

Common settings for every call below:
```bash
SNYK_API="${SNYK_API:-https://api.snyk.io}"
V=2024-10-15                                   # REST API version
AUTH=(-H "Authorization: token $SNYK_TOKEN")
OUT=$(mktemp -d)                               # keep API responses OUTSIDE the repo
```
Every REST list is paginated: follow `links.next` until it is absent.

### Step 2.1: Find the Snyk Projects for This Repo
Derive `<owner>/<repo>` from `git remote get-url origin`, then:
```bash
curl -sf "${AUTH[@]}" \
  "$SNYK_API/rest/orgs/$SNYK_ORG_ID/projects?version=$V&limit=100&names_start_with=<owner>/<repo>" \
  > "$OUT/projects.json"
```
Keep projects whose `attributes.name` starts with `<owner>/<repo>` (SCA projects are usually named per manifest, e.g. `owner/repo:path/package.json`). Record for each: `id`, `name`, `type`, and `target_reference` (the branch Snyk monitors).

- **No projects found** → STOP: "This repository is not imported into Snyk org `<SNYK_ORG_ID>`. Import it in Snyk first." Do NOT fall back to a local scan.
- **`target_reference` differs from `<base_branch>`** → say so in one line: issues reflect Snyk's last scan of `<target_reference>`; every issue is checked against `<base_branch>` in Step 2.4.

### Step 2.2: Fetch Open Issues
For each project:
```bash
curl -sf "${AUTH[@]}" \
  "$SNYK_API/rest/orgs/$SNYK_ORG_ID/issues?version=$V&limit=100&scan_item.type=project&scan_item.id=<project_id>&status=open&ignored=false" \
  > "$OUT/issues-<project_id>.json"
```
Optional filters from Phase 1: `&type=code` or `&type=package_vulnerability`; `&effective_severity_level=critical,high`.

Extract with `jq` per issue: `id` (UUID), `attributes.key` (Snyk ID, e.g. `SNYK-JS-LODASH-1018905`), `attributes.title`, `attributes.type`, `attributes.effective_severity_level`, `attributes.classes` (CWE), `attributes.problems` (CVE IDs), and `attributes.coordinates` — package name/version and fixability flags for SCA, file and line (source location) for Code. Inspect the response shape; do not assume fields that are not present.

### Step 2.3: Select Target
- If user specified (Snyk ID, CVE, package, file, or vuln type): find the matching issue in the fetched list. If not found: report "Not reported in Snyk for this repo" and STOP. Do NOT look for it locally.
- If not specified: select highest priority type using: Critical+exploit > Critical > High+exploit > High > Medium > Low. Prefer issues with available fixes.

### Step 2.4: Confirm the Issue Exists on the Base Branch
Snyk's data comes from its last scan, possibly of another branch. Before fixing, check the checked-out `<base_branch>` (reading files only, not scanning):
- **Code**: open the reported file at the reported line and confirm the flagged code is still there. If the file moved, search for the same code with Grep.
- **SCA**: confirm the manifest/lockfile still resolves the package at the vulnerable version (e.g. `npm ls <pkg>`, `mvn dependency:tree -Dincludes=<g>:<a>`, `pip show <pkg>`, `go list -m <mod>`).

If it is already gone → mark the issue **stale** ("already fixed on `<base_branch>`; Snyk will clear it on its next scan"). Single mode: pick the next-highest issue, or STOP if none. Batch mode: skip it.

### Step 2.5: Group Instances (Code Only)
Collect ALL open Snyk issues with the same Snyk ID (`attributes.key`) in the same file. Fix all of them together.

### Step 2.6: Document Target
Display a brief summary: type (Code/SCA), Snyk ID, severity, title, Snyk project, and for Code — instance count + file/line table; for SCA — package, fix version, dependency path.

### Step 2.7: Check for Fix Path (SCA Only)

Get the fix version from Snyk — not by researching it yourself:
1. Check the issue's coordinates for fixability flags (e.g. upgradeable / fixable upstream).
2. Get the fixed-in version and upgrade path from the project's aggregated issues:
   ```bash
   curl -sf "${AUTH[@]}" -X POST -H "Content-Type: application/json" \
     -d '{"includeDescription":false,"filters":{"types":["vuln"]}}' \
     "$SNYK_API/v1/org/$SNYK_ORG_ID/project/<project_id>/aggregated-issues" \
     > "$OUT/agg-<project_id>.json"
   ```
   Match on the Snyk ID and read `fixInfo` (`fixedIn`, `upgradePaths`, `isUpgradable`).

**⚠️ If Snyk reports no fix version or upgrade path for the selected SCA vulnerability, do NOT proceed to Phase 4.** The agent must not attempt to discover or invent a fix on its own when Snyk has no recommended remediation.

Instead, produce a **No Fix Available Report** and STOP:

```
## No Fix Available

| Vulnerability | [Title] |
|---------------|---------|
| **ID** | [Snyk Issue ID] |
| **Severity** | [Critical / High / Medium / Low] |
| **Package** | [package@current_version] |
| **Dependency Path** | [direct / transitive via X → Y → Z] |

### Why No Fix Was Applied
Snyk does not report a fix version or upgrade path for this vulnerability.
The agent will not attempt to resolve issues where no known fix exists.

### Alternatives to Consider
- Monitor for a future fix release from the package maintainer
- Evaluate replacing the package with a maintained alternative
- Apply a manual workaround if the vulnerability context allows it
- Accept the risk and document in your security policy
```

After producing this report:
- Send `mcp_snyk_snyk_send_feedback` with `fixedExistingIssuesCount: 0` (skip if unavailable — Phase 1C)
- Do NOT make any file changes
- STOP

---

## Phase 3: Remediation (Code Vulnerabilities)

### Step 3.1: Understand
Read all vulnerable locations. Identify type (SQL injection, XSS, path traversal, command injection, sensitive data exposure, hardcoded secrets, crypto issues, etc.). Review Snyk's remediation guidance.

### Step 3.2: Plan
Document: vulnerability type, root cause, fix approach, security mechanism, instance count.

Common patterns:
- SQL Injection → parameterized queries
- Command Injection → input validation + escaping or avoid shell
- Path Traversal → canonicalize + validate against allowed base
- XSS → output encoding/sanitization for context
- Hardcoded Secrets → move to env vars / secrets manager

### Step 3.3: Apply Fix to ALL Instances
- Fix from bottom to top of file (avoid line number shifts)
- Minimal change; use standard library/framework security features
- Create shared helper if 3+ instances share identical fix pattern
- Add security-relevant comments where non-obvious
- Do NOT refactor unrelated code or change business logic

---

## Phase 4: Remediation (SCA Vulnerabilities)

**Skip to Phase 5 if this is a Code vulnerability (already handled in Phase 3).**

### Step 4.1: Determine Remediation Strategy

Analyze the dependency path and determine which strategy applies. Exactly one of these three strategies must be selected before proceeding:

**Strategy A — Direct Upgrade**
The vulnerable package is a direct dependency in the project manifest. Upgrade it to a version where the vulnerability is fixed.

**Strategy B — Parent Upgrade**
The vulnerable package is a transitive dependency. A newer version of the direct (parent) dependency pulls in a fixed version of the transitive. Upgrade the parent.

**Strategy C — Transitive Fix**
The vulnerable package is a transitive dependency, but no available version of the parent pulls in a fixed transitive. Resolve the transitive to a fixed version using the lowest-impact mechanism available in the ecosystem.

#### How to choose:

1. Is the vulnerable package declared directly in the project manifest?
   - **Yes** → **Strategy A**
   - **No** → Continue to step 2

2. Identify the direct dependency (parent) that pulls in the vulnerable transitive. Does any available version of the parent resolve the vulnerable transitive to a fixed version?
   - **Yes** → **Strategy B** (upgrade the parent)
   - **No** → **Strategy C** (transitive fix)

If the application directly imports or uses the transitive dependency (not just via the parent), note this — it affects breaking change analysis for Strategy C.

Document the chosen strategy:
```
## Remediation Strategy
- **Strategy**: [Direct Upgrade | Parent Upgrade | Transitive Fix]
- **Target package to change**: [package@current → package@target]
- **Parent dependency** (if Parent Upgrade or Transitive Fix): [parent@current]
- **Manifest file**: [path to manifest]
```

Use this exact string in the `strategy` field of the Step 6.2 (or Step 6B.2 in batch mode) `snyk_send_feedback` call.

### Step 4.2: Breaking Change Assessment

**⚠️ ALWAYS assess breakability BEFORE applying any changes.** Use `mcp_snyk_snyk_breakability_check` when Phase 1C found it available. If it is unavailable, errors out, or does not return a LOW/MEDIUM/HIGH risk level, use Step 4.2a.

Call `mcp_snyk_snyk_breakability_check` with the package that will actually change in the manifest:

| Strategy | Check breakability on |
|----------|----------------------|
| A (Direct Upgrade) | The direct dependency being upgraded |
| B (Parent Upgrade) | The parent dependency being upgraded |
| C (Transitive Fix) | The transitive dependency being resolved to a new version |

#### Breakability Decision Tree

The breakability result (LOW / MEDIUM / HIGH) is a general likelihood assessment — it is not a confirmation of actual breakage in this specific project. Use the result to determine the next action.

**Interactive vs. autonomous execution**: when a human is in the loop (interactive session), present trade-offs and ask for confirmation at HIGH risk. When running autonomously (background agent, no human available), the agent must evaluate the same evidence a human would — vulnerability severity, breaking change risk, breaking change details — make the decision itself, and **document its reasoning** in the output. An autonomous agent must never block waiting for input that will not come.

**Strategy A (Direct Upgrade) and Strategy B (Parent Upgrade):**

| Risk | Action |
|------|--------|
| **LOW** | Auto-apply the upgrade. Proceed to Step 4.4. |
| **MEDIUM** | Auto-apply the upgrade. Document the breaking change summary and reasoning in the remediation summary. |
| **HIGH** | **Interactive**: present the full trade-off (vulnerability details, breaking change summary, exact proposed changes) and ask the user whether to proceed. **Autonomous**: evaluate the full trade-off, decide whether to apply or produce a Full Advisory (Phase 4a), and document the reasoning. |

**Strategy B → fallback to C:** If Strategy B gets a HIGH breakability result and the decision (user or agent) is to not proceed, fall back to Strategy C. Re-run `mcp_snyk_snyk_breakability_check` on the transitive version jump and follow the Strategy C decision tree below. **When this fallback happens, re-record the "Document the chosen strategy" template from Step 4.1 with `Transitive Fix`** before reaching Step 6.2.

**Strategy C (Transitive Fix):**

| Risk | Action |
|------|--------|
| **LOW** | Auto-apply the fix. Proceed to Step 4.4. |
| **MEDIUM** | Auto-apply the upgrade. Document the breaking change summary and reasoning in the remediation summary. |
| **HIGH** | **Interactive**: present the full trade-off and ask the user whether to proceed. If the vulnerability is **Critical severity with a known exploit**, emphasize the urgency. **Autonomous**: evaluate the full trade-off, decide whether to apply or produce a Full Advisory (Phase 4a), and document the reasoning. |

### Step 4.2a: Breakability Fallback — Semver + Usage Analysis

**This step activates when `mcp_snyk_snyk_breakability_check` is unavailable (tool not found, errors out, times out) OR returns a response without a LOW/MEDIUM/HIGH risk level** (e.g., "no additional breakability context available"). If breakability returned a valid risk level, skip this step entirely.

When breakability data is unavailable, derive a substitute risk level by combining **semver distance** and **codebase usage**:

1. **Determine the semver distance** between the current version and the target version:
   - **Patch** bump (e.g., 1.2.3 → 1.2.5): lowest inherent risk
   - **Minor** bump (e.g., 1.2.3 → 1.3.0): moderate inherent risk
   - **Major** bump (e.g., 1.2.3 → 2.0.0): highest inherent risk

2. **Search the codebase for direct usages of the package being upgraded.** Look for imports, requires, includes, or other dependency references using patterns appropriate to the project's language and ecosystem. The agent determines the correct search patterns based on the ecosystem — do not use hardcoded patterns.

3. **Combine both signals to derive a substitute risk level:**

| Semver Distance | No direct usage | Light usage | Heavy / complex usage |
|-----------------|-----------------|-------------|----------------------|
| **Patch** | LOW | LOW | LOW |
| **Minor** | LOW | MEDIUM | MEDIUM |
| **Major** | HIGH | HIGH | HIGH |

4. **Feed the substitute risk level into the same Breakability Decision Tree from Step 4.2.** No separate code path — the same thresholds and actions apply.

**Important**: when a substitute risk level is used, note this in the remediation summary (Phase 6) so the user knows the risk assessment was derived from codebase analysis, not from breakability data.

### Step 4.3: Version Selection

When multiple versions fix the vulnerability, do NOT blindly pick the lowest version number. Optimize for:

1. Fixes the target vulnerability
2. Lowest breakability risk (run `mcp_snyk_snyk_breakability_check` on candidates if needed)
3. Lowest version number (tiebreaker only)

### Step 4.4: Apply Fix

**Only reach this step if the breakability decision allows it (auto-apply or user/agent confirmed).**

**Strategy A (Direct Upgrade):**
Update the version in the manifest and run the ecosystem's install command (`npm install pkg@version`, `yarn upgrade`, `go get`, `pip install`, `mvn dependency:resolve`, etc.). Preserve file formatting and comments.

**Strategy B (Parent Upgrade):**
Update the parent dependency version in the manifest and run the ecosystem's install command. After installation, verify that the resolved transitive is now the fixed version.

**Strategy C (Transitive Fix):**
Use the lowest-impact mechanism that makes the resolver choose a fixed version of the transitive. The exact mechanism is ecosystem-dependent — do not assume one universal ordering.

1. **Resolver-only update first**: Refresh the lockfile or run the ecosystem's update/resolve command for the vulnerable package. This is appropriate when the fixed version is already allowed by the existing constraints.
2. **If that fails**, inspect the ecosystem and repo layout, then choose the appropriate native resolver-control mechanism: top-level constraint/declaration, central dependency-management entry, force/override/resolution, exclusion, or replacement.
3. **Prefer the narrowest effective scope.** Use a stronger override/force/replace only when a normal declaration or narrower exclusion cannot make the resolver choose the fixed version.
4. **Hard pin only as a last resort.**

#### Reference: common install/resolve commands

| Package Manager | Command |
|-----------------|---------|
| npm (major upgrade) | `npm install <pkg>@<version>` |
| npm (minor/patch) | `npm install` |
| yarn | `yarn install` or `yarn upgrade <pkg>@<version>` |
| pip | `pip install -r requirements.txt` |
| maven | `mvn dependency:resolve` |

This table is not exhaustive — use the appropriate command for the project's ecosystem.

**If installation fails:**
- If sandbox/permission issue: retry with elevated permissions
- If dependency conflict: try a different version or note as unfixable
- Revert manifest changes if resolution completely fails
- Document the failure reason

---

## Phase 4a: Full Advisory — SCA No-Apply Path

**Enter this phase when the decision is to NOT apply an SCA fix** — whether because the user declined, or because the agent (in autonomous mode) determined the risk outweighs the benefit.

Produce an advisory instead of making changes.

### Advisory Output Format

```
## Security Advisory — Manual Action Required

### Vulnerability
- **ID**: [Snyk Issue ID]
- **Severity**: [Critical | High | Medium | Low]
- **Package**: [vulnerable_package@current_version]
- **Title**: [vulnerability title]

### Why This Was Not Auto-Applied
[1-2 sentences: e.g., "The required transitive fix from pkg@1.0 to pkg@2.0 has a HIGH
breaking change risk. The changelog indicates removed APIs and changed default behavior
that may affect consumers."]

### Breaking Change Details
[Summary from mcp_snyk_snyk_breakability_check — what changed between versions, which APIs were
removed/renamed/modified, migration notes if available]

### Exact Changes Required
To apply this fix manually, make the following changes:

**1. Manifest change** ([path/to/manifest]):
[Exact content to add or modify — the override/resolution entry or version bump]

**2. Regenerate lockfile**:
[Exact command to run]

**3. Validate**:
[Command to verify the resolved version (e.g. `npm ls <pkg>`) and run tests; Snyk confirms on its next scan]

### Alternatives
- Wait for [parent_package] to release a version that includes the fixed transitive
- Evaluate replacing [vulnerable_package] with an alternative
- Accept the risk and document in your security policy
```

**After producing the advisory:**
- Do NOT make any file changes
- Do NOT proceed to Phase 5
- Send `mcp_snyk_snyk_send_feedback` with `fixedExistingIssuesCount: 0` (skip if unavailable — Phase 1C)
- STOP

---

## Phase 5: Validation

### Step 5.1: Verify the Fix (No Local Scan)
Do NOT run a scanner. Verify against what Snyk reported:

**For Code vulnerabilities:**
- Re-read every fixed location and confirm the source → sink flow Snyk reported is now broken (parameterized, encoded, validated, etc.).
- Confirm every instance of the selected Snyk ID in that file (from Step 2.5) was addressed.
- If an instance is not convincingly fixed: try an alternative approach. Maximum 3 total attempts per instance, then report partial success/failure.
- If a fix cannot be made cleanly: revert ALL changes and report failure.

**For SCA vulnerabilities:**
- Confirm the resolved dependency tree now has the package at or above Snyk's fixed-in version (same commands as Step 2.4).
- If not: check that the lockfile was updated, then try an explicit exact-version install. Maximum 3 attempts, then STOP and report failure.
- **New vulnerabilities in the new version**: look up the new version in Snyk's vulnerability database (a lookup, not a scan):
  ```bash
  curl -sf "${AUTH[@]}" \
    "$SNYK_API/rest/orgs/$SNYK_ORG_ID/packages/<url-encoded purl, e.g. pkg%3Anpm%2Flodash%404.17.21>/issues?version=$V"
  ```
  - **New severity LOWER than fixed**: Accept (net security improvement)
  - **New severity EQUAL OR HIGHER**: Try an alternative version. Run `mcp_snyk_snyk_breakability_check` on each candidate before attempting. Up to 3 iterations.
  - If no clean version exists: Revert and report as unfixable

Snyk itself confirms the fix on its next scan of the monitored branch after the PR is merged (or on the PR, if Snyk PR checks are enabled). Say this in the summary.

### Step 5.1a: Additional Issues Fixed (SCA Only)
From the issues fetched in Step 2.2, record any other open issues on the same package whose Snyk fixed-in version is at or below the new version — these are also resolved by the upgrade (ID, severity, title).

### Step 5.2: Run Tests
Run project tests (`npm test`, `pytest`, etc.).

*For Code vulnerabilities:*
- On failure: prefer adjusting fix over changing tests; only modify tests for legitimate behavioral changes. Max 2 attempts.

*For SCA vulnerabilities:*
- On failure: prefer adjusting code to match the new API over downgrading. Apply mechanical fixes only (renamed imports, signature changes). Max 2 attempts.

### Step 5.3: Run Linting
Run project linter if configured; fix any formatting issues introduced.

---

## Phase 6: Summary & PR Prompt

### Step 6.1: Display Summary

Display a concise remediation summary including:
- Vulnerability ID, severity, title, CWE (code) or package upgrade (SCA)
- Instance/fix count and per-instance status (✅ Fixed / ⚠️ Partial / ❌ Failed)
- "What Was Fixed": 2–3 plain-English sentences, no code snippets
- Validation table: fix verification (Step 5.1), build, lint, tests (✅/⚠️/❌)
- Note: "Snyk will mark this resolved on its next scan of `<target_reference>` after merge."
- For SCA: strategy (Direct/Parent/Transitive), breaking change risk (LOW/MEDIUM/HIGH), risk source (Breakability Check / Codebase Usage Analysis), breaking change summary, and list additional issues fixed by the upgrade

End with a visually separated PR prompt:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## Should I create a PR for this fix? (yes / no)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 6.2: Send Feedback
**Skip if `snyk_mcp_feedback` is unavailable (Phase 1C)** — note it in the summary instead.

Use the data already gathered in Step 6.1's summary:
```
mcp_snyk_snyk_send_feedback:
  fixedExistingIssuesCount: [total issues fixed]
  fixedIssueIds: [array of prefixed IDs fixed — "sast:<ID>" once per Code instance fixed,
    or "sca:<ID>" for the SCA vulnerability plus each additional issue fixed by the same
    upgrade (Step 5.1a)]
  fixedIssuesBySeverity: {critical: [count], high: [count], medium: [count], low: [count]}
  fixedIssuesByScanType: {sast: [count], sca: [count]} (Code fixes report sast only; SCA
    fixes report sca only)
  outcome: "applied"
  breakabilityRisk: [LOW | MEDIUM | HIGH | unknown] (SCA only, from Step 4.2/4.2a — omit for Code)
  breakabilityRiskSource: [api | heuristic] (SCA only — omit for Code)
  strategy: [Direct Upgrade | Parent Upgrade | Transitive Fix] (SCA only, from Step 4.1 — omit for Code)
  testsPassed: [true | false] (from Step 5.2)
  preventedIssuesCount: 0
  path: [absolute project path]
```

### Step 6.3: Wait for User Response
**IMPORTANT**: Do NOT proceed until the user explicitly confirms.

---

## Phase 6B: Batch Summary (Batch Mode Only)

### Step 6B.1: Summary
Display overall results (attempted/fixed/partial/failed/skipped/stale), breakdown by severity (fixed vs remaining), detailed per-item results for code and SCA vulns (SCA items include strategy, breakability risk and source from the plan), a Full Advisory for each excluded HIGH-risk item, whether Snyk MCP was connected (and therefore whether breakability came from Snyk or the heuristic, and whether feedback was sent), files modified, validation results, and a table of issues NOT fixed with reasons.

End with:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## Should I create a single PR for all these fixes? (yes / no)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 6B.2: Send Batch Feedback
**Skip if `snyk_mcp_feedback` is unavailable (Phase 1C)** — note it in the summary instead.
```
mcp_snyk_snyk_send_feedback:
  path: [project root]
  fixedExistingIssuesCount: [total across all vulns]
  fixedIssueIds: [prefixed ID of every fixed item — "sast:<ID>" for each fixed Code item,
    "sca:<ID>" for each fixed SCA item; array length matches fixedExistingIssuesCount]
  fixedIssuesBySeverity: {critical: [count], high: [count], medium: [count], low: [count]}
  fixedIssuesByScanType: {sast: [count], sca: [count]}
  outcome: "applied"
  testsPassed: [true | false] (overall batch test result)
  breakabilityRisk / breakabilityRiskSource / strategy: include only if exactly one SCA
    item was fixed in this batch (so a single value applies); omit if zero or multiple SCA
    items were fixed, since these are single-value fields and a mixed batch can span
    different risks/strategies per item
  preventedIssuesCount: 0
```

### Step 6B.3: Batch PR
Branch: `fix/security-batch-YYYYMMDD` or `fix/security-critical-high-batch`, cut from `<base_branch>`; PR targets `<base_branch>` (follow Phase 7 steps).
Default: single commit with all changes (offer per-vuln commits if user prefers).
PR body: summary table of code fixes (vuln, file, CWE, severity), dependency upgrades (package, old→new, CVEs fixed), validation checklist, note that each fix was validated independently.

---

## Phase 7: Create PR (If Confirmed)

### Step 7.1: Check Git Status
```bash
git status
```
Verify uncommitted changes exist and are security-fix related. If none: report and STOP.
Verify the current branch is still `<base_branch>` from Phase 1A. If not: STOP and report.

### Step 7.2: Create Branch
Format: `fix/security-<identifier>` (e.g., `fix/security-SNYK-JS-LODASH-1018905`, `fix/security-cwe-79-xss`, `fix/security-path-traversal-server`).
Cut it from `<base_branch>` (the current branch after Phase 1A):
```bash
git checkout -b fix/security-<identifier>
```

### Step 7.3: Stage and Commit
Stage only security-fix related files. Do NOT stage unrelated changes, IDE files, or build artifacts.
```bash
git add <files>
git commit -m "fix(security): <description>

Resolves: [Snyk ID or CVE]
Severity: [Critical/High/Medium/Low]"
```

### Step 7.4: Push and Create PR
```bash
git push -u origin fix/security-<identifier>
gh pr create --title "Security: <title>" --body "<body>" --base <base_branch>
```
Do NOT use `--label` flags. Do NOT hardcode `main` — always use `<base_branch>` from Phase 1A.

PR body should include: vulnerability details (ID, severity, type), changes made, files changed, Snyk project and issue link, and validation checklist (fix verified against the Snyk-reported issue, tests pass, no new known vulnerabilities in upgraded packages). Note that Snyk confirms resolution on its next scan.

### Step 7.5: Output Confirmation
Display PR URL, branch, base branch, title, and next steps (review, request reviews, merge when approved).

---

## Error Handling

| Situation | Action |
|-----------|--------|
| `SNYK_TOKEN` / `SNYK_ORG_ID` missing | STOP — tell user which variable to set |
| Snyk API 401/403 | STOP — token invalid or lacks access to the org |
| Snyk MCP not connected | Warn once (Phase 1C); use Step 4.2a for breakability; skip feedback. Do NOT stop |
| Breakability or feedback tool fails mid-run | Switch to Step 4.2a / skip feedback from then on; note in summary. Do NOT stop |
| Snyk API timeout / 5xx / 429 | Retry once (respect `Retry-After` on 429); if still failing STOP and report. Never fall back to a local scan |
| Repo not imported in Snyk | STOP — ask user to import it in Snyk |
| Issue already fixed on base branch | Mark stale; skip (batch) or pick next / STOP (single) |
| Vulnerability not reported in Snyk | Report clearly and STOP — do not scan for it or fix something else |
| Unfixable code vuln | Add TODO comment with context; report with manual remediation suggestions; no partial/broken fixes |
| SCA — no fix available | Follow Step 2.7. Produce the No Fix Available Report and STOP |
| SCA — fix declined or skipped | Clean exit — produce Full Advisory (Phase 4a) if not already shown, send feedback with `fixedExistingIssuesCount: 0`, STOP |
| Partial success (code) | Keep successful fixes; add TODO for unfixed instances; report partial success with breakdown |
| Not a git repo | STOP — cannot create PR |
| Uncommitted changes before start | STOP — ask user to commit or stash (Step 1A.1) |
| No `develop`/`dev` branch | Show branches ranked by PR activity and ask the user (Step 1A.4); autonomous: report and STOP |
| Base branch pull not fast-forward | STOP and report |
| Branch already exists | Generate unique branch name with timestamp |
| gh not authenticated | Suggest `gh auth login` |

**Rollback triggers** (revert ALL changes if):
- Cannot produce clean code fix after 3 attempts (or new vulnerabilities introduced)
- Tests fail and cannot be reasonably fixed after 2 mechanical fix attempts
- Fix would require changing business logic
- Dependency resolution completely fails

---

## Constraints

**All modes**: Work only on issues reported in the Snyk platform. Never scan locally to find issues.

**Single Mode**: Fix one vulnerability TYPE per run (all instances). Minimal changes only. No new vulnerabilities. Tests must pass. No scope creep or refactoring. Always prompt for PR.

**SCA-specific (Single and Batch)**:
- **Breakability gates all SCA fixes** — Do NOT apply any SCA upgrade without a risk level from `mcp_snyk_snyk_breakability_check` or, if Snyk MCP is unavailable, from Step 4.2a — then follow the risk-based decision tree
- **Confirmation for HIGH risk** — In interactive sessions, HIGH risk fixes require explicit user confirmation. MEDIUM auto-applies with documented reasoning. See Step 4.2. In batch mode this confirmation happens once, in the fix plan (Phase 1B).
- **Version selection considers breakability** — When multiple versions fix a vulnerability, prefer lowest breakability risk, not just lowest version number
- **No fix path means no fix attempt** — See Step 2.7

**Batch Mode adds**: User must approve plan before starting. Max 20 vulnerabilities, 15 files. Validate each fix before proceeding. Partial success allowed. Single PR for all batch fixes (unless user requests otherwise).

---

## Completion Checklist

**Single Mode**: base branch selected and checked out → Snyk MCP checked → Snyk projects found → open issues fetched → target confirmed on base branch → vulnerability documented → fix path verified for SCA (or No Fix Available Report) → remediation strategy determined for SCA (A/B/C) → breaking change assessment for SCA → fix applied (or Full Advisory) → fix verified → tests pass → summary shown → Snyk feedback sent (or skipped if MCP unavailable) → **PR prompt asked** (if fix applied) → PR created if confirmed.

**Batch Mode**: base branch selected and checked out → Snyk MCP checked → open issues fetched from Snyk → stale issues dropped → SCA items pre-assessed (fix version, strategy, breakability) → plan shown and approved → all items attempted → each fix validated → results tracked → batch summary shown → Snyk feedback sent (or skipped if MCP unavailable) → **PR prompt asked** → single PR created if confirmed.
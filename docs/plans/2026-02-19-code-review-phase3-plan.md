# Code Review Plugin: Per-Agent Reports & Phase 3 Verification — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Update the code-review plugin so each sub-agent writes its own markdown report to disk, and add a Phase 3 that verifies findings by researching code and running test snippets.

**Architecture:** Sub-agents gain `{REPORT_PATH}` in their prompts and write their own report files via the Write tool. A new Phase 3 launches up to 6 parallel Sonnet agents (one per review dimension) that verify each finding by reading source code, writing test scripts, executing them via Bash, and classifying findings as Verified/False Positive/Inconclusive. All artifacts land in `docs/reviews/YYYY-MM-DD-HH-MM/`.

**Tech Stack:** Markdown skill definitions, prompt templates with placeholders, Claude sub-agents (Task tool)

---

### Task 1: Update Recon Prompt Template — Add Report Writing

**Files:**
- Modify: `plugins/code-review/skills/code-review/references/recon-prompt.md`

**Step 1: Add `{REPORT_PATH}` placeholder and Write instructions**

At the end of the "## Reminders" section (after line 118), add a new section instructing the agent to write its report:

```markdown
## Report Output

After producing your reconnaissance report, you MUST save it to a file using the Write tool:

**Report path:** {REPORT_PATH}

Write the complete report (everything from `# Codebase Reconnaissance Report` onward) to this path. Then return the same report content as your text response so the coordinator can merge it with other agents' reports.
```

**Step 2: Verify the file is well-formed**

Read the file back and confirm `{REPORT_PATH}` appears exactly once in the new section, and the existing `{SCOPE_DESCRIPTION}`, `{CODE_CONTENT}`, `{PERSPECTIVE}` placeholders are untouched.

**Step 3: Commit**

```bash
git add plugins/code-review/skills/code-review/references/recon-prompt.md
git commit -m "feat(code-review): add report writing to recon prompt template"
```

---

### Task 2: Update Review Prompt Template — Add Report Writing

**Files:**
- Modify: `plugins/code-review/skills/code-review/references/review-prompt.md`

**Step 1: Add `{REPORT_PATH}` placeholder and Write instructions**

At the end of the "### Rules" section (after line 93), add:

```markdown
## Report Output

After producing your findings report, you MUST save it to a file using the Write tool:

**Report path:** {REPORT_PATH}

Write the complete report (everything from `# Code Review Findings` onward) to this path. Then return the same report content as your text response so the coordinator can use it for consensus scoring.
```

**Step 2: Verify the file is well-formed**

Read the file back and confirm `{REPORT_PATH}` appears exactly once, and existing placeholders (`{SCOPE_DESCRIPTION}`, `{CODEBASE_MAP}`, `{CODE_CONTENT}`, `{PERSPECTIVE}`) are untouched.

**Step 3: Commit**

```bash
git add plugins/code-review/skills/code-review/references/review-prompt.md
git commit -m "feat(code-review): add report writing to review prompt template"
```

---

### Task 3: Create Verification Prompt Template

**Files:**
- Create: `plugins/code-review/skills/code-review/references/verification-prompt.md`

**Step 1: Write the verification prompt template**

```markdown
# Phase 3: Finding Verification Prompt Template

You are a verification agent. Your job is to determine whether code review findings are REAL problems or false positives. You do this by reading the actual source code, researching the issue, and writing small test scripts to confirm or refute each finding.

## Your Dimension

{DIMENSION}

You are verifying all findings in the **{DIMENSION}** review dimension.

## Findings to Verify

{FINDINGS}

## Codebase Map (from Phase 1)

{CODEBASE_MAP}

## Source Code Under Review

{CODE_CONTENT}

## Instructions

For EACH finding listed above, perform this verification procedure:

### Step 1: Locate and Read the Code

Go to the exact file and line number cited in the finding. Read the surrounding context (at least 20 lines before and after). Understand what the code actually does, not what the finding claims it does.

### Step 2: Research the Issue

Determine whether the issue is real by investigating:
- Does the language/framework actually behave the way the finding assumes?
- Are there upstream guards, validations, or type constraints that prevent the issue?
- Does the data flow actually reach this code path with the problematic input the finding describes?
- Are there configuration settings, environment constraints, or runtime checks that mitigate this?

Use web search if needed to verify language semantics, framework behavior, or library APIs.

### Step 3: Write a Test Script

Write a small, self-contained script that attempts to reproduce or demonstrate the issue. The script should:
- Be runnable via a single Bash command
- Set up any minimal fixtures or mock data needed
- Exercise the specific code path described in the finding
- Print clear output indicating whether the issue manifests

For issues that cannot be tested with a script (e.g., architecture concerns, naming clarity), write a code analysis script that checks for the specific pattern described (e.g., grep for circular imports, count coupling metrics, verify naming patterns).

### Step 4: Execute the Script

Run the script using the Bash tool. Capture the output.

### Step 5: Assign a Verdict

Based on your research and test results, assign one of:

- **Verified** — The test confirms the issue exists, or code analysis conclusively proves the problem is real. The finding is accurate.
- **False Positive** — The test proves the issue does not exist, or research shows the finding misunderstands the code/language/framework. The finding is wrong.
- **Inconclusive** — You could not definitively confirm or deny the issue. This happens when the issue depends on runtime configuration, external state, or conditions you cannot reproduce locally.

### Step 6: Write Your Report

After verifying all findings, save your complete verification report to the path below using the Write tool.

**Report path:** {REPORT_PATH}

## Output Format

Return your report in exactly this structure:

```markdown
# Phase 3 Verification: {DIMENSION}

**Date:** {DATE}
**Findings Reviewed:** {COUNT}

## Summary

- **Verified:** {VERIFIED_COUNT} findings confirmed as real issues
- **False Positives:** {FP_COUNT} findings dismissed
- **Inconclusive:** {INCONCLUSIVE_COUNT} findings could not be confirmed or denied

## Verified Findings

### F-{N}: {Finding Title}
- **Original Severity:** critical|medium|low
- **Consensus:** Confirmed|Likely|Possible
- **Verdict:** Verified
- **Evidence:** [1-3 sentences explaining what confirmed the issue]
- **Test Script:**
  ```
  [the script you wrote and ran]
  ```
- **Test Output:**
  ```
  [actual execution output from Bash]
  ```

## False Positives

### F-{N}: {Finding Title}
- **Original Severity:** critical|medium|low
- **Consensus:** Confirmed|Likely|Possible
- **Verdict:** False Positive
- **Evidence:** [1-3 sentences explaining why this is not a real issue]
- **Test Script:**
  ```
  [the script you wrote and ran]
  ```
- **Test Output:**
  ```
  [actual execution output proving it's not an issue]
  ```

## Inconclusive

### F-{N}: {Finding Title}
- **Original Severity:** critical|medium|low
- **Consensus:** Confirmed|Likely|Possible
- **Verdict:** Inconclusive
- **Evidence:** [1-3 sentences explaining what you tried and why it was inconclusive]
- **Test Script:**
  ```
  [the script you attempted, if any]
  ```
- **Notes:** [what additional information would be needed to verify this]
```

If a section has no findings (e.g., no false positives), include the section header with "None." beneath it.

## Rules

- NEVER skip a finding. Every finding must get a verdict.
- ALWAYS run a test script for each finding. Even if you are confident in your analysis, the test provides evidence.
- Be skeptical of the findings. They may be hallucinated. Verify against the actual source code.
- Do not soften your verdicts. If a finding is wrong, call it a false positive. If it is right, call it verified.
- Include the complete test script and its output in every finding entry. This is the evidence trail.
- If a test script fails to execute (syntax error, missing dependency), fix it and re-run. If it still fails after one retry, mark the finding as inconclusive and explain what went wrong.
```

**Step 2: Verify the file exists and all placeholders are present**

Read the file back. Confirm these placeholders appear: `{DIMENSION}`, `{FINDINGS}`, `{CODE_CONTENT}`, `{CODEBASE_MAP}`, `{REPORT_PATH}`, `{DATE}`, `{COUNT}`, `{VERIFIED_COUNT}`, `{FP_COUNT}`, `{INCONCLUSIVE_COUNT}`.

**Step 3: Commit**

```bash
git add plugins/code-review/skills/code-review/references/verification-prompt.md
git commit -m "feat(code-review): add Phase 3 verification prompt template"
```

---

### Task 4: Update Report Template — Add Verification Fields

**Files:**
- Modify: `plugins/code-review/skills/code-review/references/report-template.md`

**Step 1: Add verification fields to each finding block in the template**

In the Report Template section (around lines 56-86), update each finding block to include verification status. After the `- **Suggestion:**` line in each confidence tier's finding block, add:

```markdown
- **Verification:** {Verified|False Positive|Inconclusive}
- **Evidence:** {verification_evidence}
```

**Step 2: Add Dismissed Findings section to the template**

After the "## Appendix: Per-Model Raw Notes" section (after line 105), add:

````markdown
---

## Dismissed Findings (False Positives)

Findings that Phase 3 verification determined to be false positives. Preserved for audit trail.

### {FINDING_TITLE}
- **Original Severity:** {critical|medium|low}
- **Original Confidence:** {Confirmed|Likely|Possible}
- **Category:** {category}
- **File:** {file:line}
- **Flagged by:** {models}
- **Why Dismissed:** {false_positive_evidence}
````

**Step 3: Add Phase 3 fields to the Field Definitions table**

In the Field Definitions table (around lines 109-125), add these rows:

```markdown
| `{Verified\|False Positive\|Inconclusive}` | Phase 3 verification verdict for this finding |
| `{verification_evidence}` | 1-2 sentence summary of how the finding was verified or why it was dismissed |
| `{false_positive_evidence}` | Explanation from Phase 3 agent for why this finding is not a real issue |
```

**Step 4: Update Section Rules**

In the Section Rules section (around lines 129-133), add:

```markdown
- If Phase 3 verification was performed, every finding in the main report sections must include a Verification field.
- Findings with verdict "False Positive" are moved to the Dismissed Findings section and removed from their original confidence tier section.
- If no Phase 3 was performed (e.g., user skipped it), omit Verification and Evidence fields entirely.
- The Dismissed Findings section is omitted if there are no false positives.
```

**Step 5: Add Phase 3 to the report header**

In the report template header (around lines 43-44), after the Phase 2 models line, add:

```markdown
- Phase 3 (Verification): {VERIFICATION_MODELS_LIST}
```

And in the Executive Summary (around lines 48-50), add after the Consensus line:

```markdown
- **Verification:** {VERIFIED_COUNT} verified, {FP_COUNT} false positives, {INCONCLUSIVE_COUNT} inconclusive
```

**Step 6: Verify the file is coherent**

Read the full file back. Confirm the template flows logically: header -> executive summary -> confidence tier sections (with verification fields) -> codebase map summary -> per-model notes -> dismissed findings.

**Step 7: Commit**

```bash
git add plugins/code-review/skills/code-review/references/report-template.md
git commit -m "feat(code-review): add verification fields and dismissed findings to report template"
```

---

### Task 5: Update SKILL.md — Add Report Directory Setup, Report Path Passing, and Phase 3 Workflow

This is the largest task. It modifies the main skill definition in several places.

**Files:**
- Modify: `plugins/code-review/skills/code-review/SKILL.md`

**Step 1: Update the overview paragraph (line 19)**

Replace the existing overview with text that describes all three phases. The new overview should mention:
- Three-phase review (recon, deep analysis, verification)
- Per-agent markdown reports saved to `docs/reviews/`
- Phase 3 verification with test script execution
- Version bump to 2.0.0

**Step 2: Update the version in frontmatter (line 12)**

Change `version: 1.1.0` to `version: 2.0.0`.

**Step 3: Add Phase 3 model configuration table**

After the Phase 2 model configuration table (after line 39), add:

```markdown
### Phase 3 -- Verification (Per-Dimension)

| Agent | Model | Scope | Focus |
|-------|-------|-------|-------|
| Bugs Verifier | `model="sonnet"` | Bugs & Correctness findings | Reproduce logic errors, test edge cases, verify code paths |
| Security Verifier | `model="sonnet"` | Security findings | Test injection vectors, verify auth flows, probe attack surfaces |
| Performance Verifier | `model="sonnet"` | Performance findings | Profile hotspots, test N+1 patterns, measure resource usage |
| Architecture Verifier | `model="sonnet"` | Architecture findings | Analyze coupling, check dependency cycles, verify layer violations |
| Quality Verifier | `model="sonnet"` | Code Quality findings | Check for dead code, verify duplication claims, test naming issues |
| Error Handling Verifier | `model="sonnet"` | Error Handling findings | Test failure paths, verify exception propagation, trigger error conditions |

Only dimensions with findings get a verification agent. Dimensions with zero findings are skipped.
```

**Step 4: Add Report Directory section**

After the "## Scope Resolution" section (after line 68), add a new section:

```markdown
## Report Directory

Before launching any agents, create a timestamped directory for all review artifacts:

1. Generate the directory path: `docs/reviews/YYYY-MM-DD-HH-MM/` using the current date and time.
2. Create the directory using Bash: `mkdir -p docs/reviews/YYYY-MM-DD-HH-MM/`.
3. Record the directory path for passing to agents as `{REPORT_PATH}`.

All agents write their reports to this directory. The coordinator writes merged/consolidated files. The full directory structure when complete:

```
docs/reviews/YYYY-MM-DD-HH-MM/
  phase1-structure-scout.md
  phase1-data-tracer.md
  phase1-risk-spotter.md
  phase1-codebase-map.md
  phase2-security-auditor.md
  phase2-reliability-engineer.md
  phase2-craft-reviewer.md
  phase3-verification-bugs.md
  phase3-verification-security.md
  phase3-verification-performance.md
  phase3-verification-architecture.md
  phase3-verification-quality.md
  phase3-verification-error-handling.md
  final-report.md
```
```

**Step 5: Update Phase 1 workflow — add report path to prompts**

In the Phase 1 workflow section, update step 3 (line 78-85) to mention that each agent's prompt also receives a `{REPORT_PATH}`:

- Structure Scout: `{REPORT_PATH}` = `docs/reviews/YYYY-MM-DD-HH-MM/phase1-structure-scout.md`
- Data Tracer: `{REPORT_PATH}` = `docs/reviews/YYYY-MM-DD-HH-MM/phase1-data-tracer.md`
- Risk Spotter: `{REPORT_PATH}` = `docs/reviews/YYYY-MM-DD-HH-MM/phase1-risk-spotter.md`

Update step 7 (line 92-97) to add: after merging into the unified codebase map, write it to `docs/reviews/YYYY-MM-DD-HH-MM/phase1-codebase-map.md` using the Write tool.

**Step 6: Update Phase 2 workflow — add report path to prompts**

In the Phase 2 workflow section, update step 2 (line 105-111) to include `{REPORT_PATH}` for each agent:

- Security Auditor: `{REPORT_PATH}` = `docs/reviews/YYYY-MM-DD-HH-MM/phase2-security-auditor.md`
- Reliability Engineer: `{REPORT_PATH}` = `docs/reviews/YYYY-MM-DD-HH-MM/phase2-reliability-engineer.md`
- Craft Reviewer: `{REPORT_PATH}` = `docs/reviews/YYYY-MM-DD-HH-MM/phase2-craft-reviewer.md`

**Step 7: Add Phase 3 Verification Workflow section**

After the "## Merging and Consensus Scoring" section (after line 138), add the new Phase 3 section:

```markdown
## Phase 3: Verification Workflow

Execute these steps after consensus scoring is complete:

1. **Group findings by dimension.** Take all consolidated findings from consensus scoring and group them into six buckets: bugs, security, performance, architecture, quality, error-handling. Record the finding IDs (F-1, F-2, etc.) for each group. Skip dimensions that have zero findings.

2. **Read the verification prompt template.** Load `references/verification-prompt.md` from this skill's directory. This template contains placeholders: `{DIMENSION}`, `{FINDINGS}`, `{CODE_CONTENT}`, `{CODEBASE_MAP}`, `{REPORT_PATH}`, `{DATE}`, `{COUNT}`, `{VERIFIED_COUNT}`, `{FP_COUNT}`, `{INCONCLUSIVE_COUNT}`.

3. **Prepare dimension-specific verification prompts.** For each dimension with findings, resolve the template:
   - `{DIMENSION}` — the dimension name (e.g., "Security", "Bugs & Correctness")
   - `{FINDINGS}` — the structured list of findings for this dimension, including finding ID, title, severity, consensus tier, file:line, description, code snippet, and suggestion
   - `{CODE_CONTENT}` — the full source code (same content passed to Phase 1 and 2)
   - `{CODEBASE_MAP}` — the merged Phase 1 codebase map
   - `{REPORT_PATH}` — the output path for this dimension's verification report (e.g., `docs/reviews/YYYY-MM-DD-HH-MM/phase3-verification-security.md`)

   The remaining placeholders (`{DATE}`, `{COUNT}`, `{VERIFIED_COUNT}`, `{FP_COUNT}`, `{INCONCLUSIVE_COUNT}`) are filled in by the agent in its output, not by the coordinator.

4. **Launch verification agents in parallel.** Use the Task tool for each dimension with findings. All use `subagent_type="general-purpose"`, `model="sonnet"`. Run in the background for parallelism.

   The verification agents have access to: Read (to examine source files), Bash (to execute test scripts), Write (to save reports), WebSearch (to research language/framework behavior), Grep and Glob (to search the codebase).

5. **Wait for all verification agents to complete.** If an agent fails or times out, mark all its findings as Inconclusive and note the failure in the final report.

6. **Collect all verification reports.** Read each agent's output. Parse the verdicts for each finding.

7. **Update the final report.** For each finding in the consolidated report:
   - Add the `Verification` field with the verdict from Phase 3
   - Add the `Evidence` field with the 1-2 sentence summary
   - If the verdict is "False Positive", move the finding to the Dismissed Findings appendix
   - Recalculate severity and consensus counts (excluding false positives from the main counts)

8. **Write the final report.** Save the complete report (with verification status on all findings) to `docs/reviews/YYYY-MM-DD-HH-MM/final-report.md` using the Write tool. Also present it to the user in the conversation.
```

**Step 8: Update the Reference Files section**

In the Reference Files section (around lines 149-155), add the new verification prompt:

```markdown
- **`references/verification-prompt.md`** -- Phase 3 prompt template for verification agents. Contains the verification procedure (locate code, research issue, write test script, execute, assign verdict) and output format. Uses placeholders `{DIMENSION}`, `{FINDINGS}`, `{CODE_CONTENT}`, `{CODEBASE_MAP}`, `{REPORT_PATH}`.
```

**Step 9: Update the description in frontmatter**

Update the description (lines 3-11) to mention three phases and verification:

```yaml
description: >-
  This skill should be used when the user asks to "review my code",
  "do a code review", "review this project", "find bugs in my code",
  "security review", "review my changes", "code audit",
  "check my code for issues", "analyze code quality",
  mentions multi-model review, consensus review, or wants a thorough
  code review using multiple AI models. Performs a three-phase review:
  light models for reconnaissance, powerful models for deep analysis
  with consensus scoring, and verification agents that test each
  finding with code snippets to eliminate false positives.
```

**Step 10: Verify the complete file**

Read the full SKILL.md back. Confirm:
- Version is 2.0.0
- Overview mentions three phases
- Phase 3 model table exists
- Report Directory section exists
- Phase 1 and 2 mention `{REPORT_PATH}`
- Phase 3 workflow section is complete
- Reference Files section lists verification-prompt.md
- No broken markdown (unclosed code blocks, missing headers)

**Step 11: Commit**

```bash
git add plugins/code-review/skills/code-review/SKILL.md
git commit -m "feat(code-review): add Phase 3 verification workflow and per-agent report writing to SKILL.md"
```

---

### Task 6: Update Command Definition

**Files:**
- Modify: `plugins/code-review/commands/code-review.md`

**Step 1: Update the execution flow**

Replace the current execution section (the numbered list) with:

```markdown
1. **Phase 1 (Recon)**: Launch 3 Haiku sub-agents in parallel to map the codebase structure, data flow, critical areas, and complexity hotspots. Each agent writes its report to `docs/reviews/YYYY-MM-DD-HH-MM/`. Merge their reports into a single codebase map.

2. **Phase 2 (Deep Review)**: Launch 3 powerful sub-agents in parallel (1 Opus + 2 Sonnet) with the codebase map as context. Each performs deep analysis across 6 dimensions and writes its report to the review directory.

3. **Merge & Score**: Match findings across agents by file proximity and category. Score by consensus (3/3 = Confirmed, 2/3 = Likely, 1/3 = Possible).

4. **Phase 3 (Verification)**: Launch up to 6 Sonnet sub-agents in parallel (one per review dimension with findings). Each agent verifies findings by reading source code, writing test scripts, executing them, and assigning verdicts (Verified/False Positive/Inconclusive). Each writes its verification report to the review directory.

5. **Final Report**: Update findings with verification status, move false positives to Dismissed section, and write the final consolidated report to `docs/reviews/YYYY-MM-DD-HH-MM/final-report.md`.
```

**Step 2: Update progress updates section**

Add Phase 3 progress updates:

```markdown
- After Phase 2: report that deep review is complete and summarize consensus results
- After Phase 3: report verification summary (X verified, Y false positives, Z inconclusive)
- Present the final consolidated report with verification status
- Report the path to the review directory containing all artifacts
```

**Step 3: Verify the file**

Read back and confirm the flow is Phase 1 -> Phase 2 -> Merge -> Phase 3 -> Final Report.

**Step 4: Commit**

```bash
git add plugins/code-review/commands/code-review.md
git commit -m "feat(code-review): update command to include Phase 3 verification flow"
```

---

### Task 7: Update Plugin Version

**Files:**
- Modify: `plugins/code-review/.claude-plugin/plugin.json`

**Step 1: Bump version and update description**

Change `"version": "1.0.0"` to `"version": "2.0.0"` and update the description to mention three-phase review with verification.

**Step 2: Commit**

```bash
git add plugins/code-review/.claude-plugin/plugin.json
git commit -m "chore(code-review): bump plugin version to 2.0.0"
```

---

### Task 8: Final Review — Read All Modified Files End-to-End

**Files:**
- Read: All 7 files modified/created in Tasks 1-7

**Step 1: Read each file and verify consistency**

Check for:
- All placeholder names are consistent across templates (`{REPORT_PATH}` spelled the same everywhere)
- Phase numbering is consistent (Phase 1, Phase 2, Phase 3)
- Agent names are consistent across SKILL.md and file naming convention
- Report directory path format is consistent (`docs/reviews/YYYY-MM-DD-HH-MM/`)
- No orphaned references to old two-phase workflow
- Markdown is well-formed (no unclosed code blocks, broken tables)

**Step 2: Commit any fixes**

If any inconsistencies found, fix and commit:

```bash
git add -A
git commit -m "fix(code-review): resolve consistency issues across plugin files"
```

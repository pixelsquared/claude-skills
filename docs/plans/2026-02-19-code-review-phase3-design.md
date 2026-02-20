# Code Review Plugin: Per-Agent Reports & Phase 3 Verification

**Date:** 2026-02-19
**Status:** Approved

## Summary

Two enhancements to the code-review plugin:
1. Each sub-agent writes its own markdown report to a timestamped directory
2. New Phase 3 verifies every finding by researching and running test code snippets

## Report Directory Structure

```
docs/reviews/YYYY-MM-DD-HH-MM/
  phase1-structure-scout.md
  phase1-data-tracer.md
  phase1-risk-spotter.md
  phase1-codebase-map.md          # Merged by coordinator
  phase2-security-auditor.md
  phase2-reliability-engineer.md
  phase2-craft-reviewer.md
  phase3-verification-bugs.md
  phase3-verification-security.md
  phase3-verification-performance.md
  phase3-verification-architecture.md
  phase3-verification-quality.md
  phase3-verification-error-handling.md
  final-report.md                 # Consolidated by coordinator
```

## Per-Agent Report Writing

Sub-agents write their own reports using the Write tool. The coordinator:
1. Creates `docs/reviews/YYYY-MM-DD-HH-MM/` before launching agents
2. Passes `{REPORT_PATH}` to each agent's prompt
3. Agents use Write tool to save their markdown report at the given path
4. Agents also return their output as text for merging/consensus
5. Coordinator writes merged files itself (codebase map, final report)

All sub-agents are `general-purpose` type which has Write tool access.

## Phase 3: Verification

### Purpose

Validate that each Phase 2 finding is real — not a hallucination or false positive.

### Verdicts

- **Verified** — test confirms the issue or code analysis proves it's real
- **False Positive** — test or analysis proves the issue doesn't exist
- **Inconclusive** — couldn't definitively confirm or deny

### Workflow

1. After consensus scoring, group findings by review dimension
2. Launch up to 6 Sonnet agents in parallel (one per dimension with findings)
3. Each agent receives: findings subset, source code, codebase map, report path
4. For each finding, the agent:
   - Reads referenced source at cited file:line
   - Researches whether the issue is real (language semantics, framework behavior, data flows)
   - Writes a small test script to reproduce/refute the issue
   - Executes via Bash
   - Assigns verdict based on evidence
   - Writes report to assigned path
5. Coordinator collects verification reports, updates final report with verification status

### Agent Configuration

| Agents | Model | Type | Parallelism |
|--------|-------|------|-------------|
| Up to 6 verification agents | Sonnet | general-purpose | All parallel, one per dimension |

### New Reference File

`references/verification-prompt.md` with placeholders:
- `{DIMENSION}` — review dimension
- `{FINDINGS}` — findings subset in structured format
- `{CODE_CONTENT}` — source code under review
- `{CODEBASE_MAP}` — Phase 1 map
- `{REPORT_PATH}` — output file path

### Verification Report Format

```markdown
# Phase 3 Verification: {Dimension}

## Summary
- **Findings Verified:** X/Y
- **False Positives:** X
- **Inconclusive:** X

## Findings

### F-{N}: {Finding Title}
- **Original Severity:** critical|medium|low
- **Consensus:** Confirmed|Likely|Possible
- **Verdict:** Verified|False Positive|Inconclusive
- **Evidence:** [code analysis and/or test results]
- **Test Script:**
  ```
  [verification script]
  ```
- **Test Output:**
  ```
  [execution output]
  ```
```

## Final Report Updates

Each finding in the final report gains:
- `**Verification:** Verified|False Positive|Inconclusive`
- `**Evidence:** [1-2 sentence summary]`

False positives move to a "Dismissed Findings" appendix (preserving audit trail).

## Files to Modify

1. `skills/code-review/SKILL.md` — Add Phase 3 workflow, update overview, add report-writing instructions to Phase 1 and 2
2. `skills/code-review/references/recon-prompt.md` — Add `{REPORT_PATH}` and Write instructions
3. `skills/code-review/references/review-prompt.md` — Add `{REPORT_PATH}` and Write instructions
4. `skills/code-review/references/verification-prompt.md` — New file for Phase 3 agents
5. `skills/code-review/references/report-template.md` — Add verification fields and Dismissed Findings section
6. `commands/code-review.md` — Add Phase 3 to execution flow

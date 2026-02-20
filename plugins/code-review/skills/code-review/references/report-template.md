# Report Template Reference

This document defines the final consolidated code review report format. The coordinator produces this report AFTER collecting and merging Phase 2 results from all three powerful models. Follow this structure exactly.

---

## Consensus Scoring System

Findings are scored by how many of the three Phase 2 models independently flagged them.

### Confidence Tiers

| Tier | Label | Meaning |
|------|-------|---------|
| **Confirmed** | High Confidence | 3/3 powerful models flagged this finding |
| **Likely** | Medium Confidence | 2/3 powerful models flagged this finding |
| **Possible** | Low Confidence | Only 1/3 powerful models flagged this finding |

### How Findings Are Matched Across Models

Two findings from different models are considered the **same finding** when BOTH conditions are met:

1. **File + line proximity** — They reference the same file AND their line numbers are within 5 lines of each other.
2. **Same category** — They target the same review dimension (e.g., both flag a security issue, both flag a performance issue).

If two findings share the same file region but different categories, treat them as separate findings. If they share the same category but reference different code regions (more than 5 lines apart), treat them as separate findings.

When findings match, use the lowest (most specific) line number from among the matching findings as the canonical location.

---

## Report Template

Produce the final report in exactly this markdown structure:

````markdown
# Code Review Report

**Date:** {DATE}
**Scope:** {SCOPE_DESCRIPTION}
**Files Reviewed:** {FILE_COUNT}
**Models Used:**
- Phase 1 (Recon): {LIGHT_MODELS_LIST}
- Phase 2 (Review): {POWERFUL_MODELS_LIST}
- Phase 3 (Verification): {VERIFICATION_MODELS_LIST}

## Executive Summary

- **{CRITICAL_COUNT} critical** | **{MEDIUM_COUNT} medium** | **{LOW_COUNT} low** findings
- **Consensus:** {CONFIRMED_COUNT} confirmed, {LIKELY_COUNT} likely, {POSSIBLE_COUNT} possible
- **Verification:** {VERIFIED_COUNT} verified, {FP_COUNT} false positives, {INCONCLUSIVE_COUNT} inconclusive
- **Top concerns:** {TOP_3_CONCERNS}

---

## Confirmed Findings (High Confidence - 3/3 models agree)

### {FINDING_TITLE}
- **Severity:** {critical|medium|low}
- **Category:** {category}
- **File:** {file:line}
- **Flagged by:** {model1}, {model2}, {model3}
- **Description:** {description}
- **Suggestion:** {suggestion}
- **Verification:** {Verified|False Positive|Inconclusive}
- **Evidence:** {verification_evidence}

---

## Likely Findings (Medium Confidence - 2/3 models agree)

### {FINDING_TITLE}
- **Severity:** {critical|medium|low}
- **Category:** {category}
- **File:** {file:line}
- **Flagged by:** {model1}, {model2}
- **Description:** {description}
- **Suggestion:** {suggestion}
- **Verification:** {Verified|False Positive|Inconclusive}
- **Evidence:** {verification_evidence}

---

## Possible Findings (Low Confidence - 1/3 models)

### {FINDING_TITLE}
- **Severity:** {critical|medium|low}
- **Category:** {category}
- **File:** {file:line}
- **Flagged by:** {model1}
- **Description:** {description}
- **Suggestion:** {suggestion}
- **Verification:** {Verified|False Positive|Inconclusive}
- **Evidence:** {verification_evidence}

---

## Codebase Map Summary

[Condensed version of Phase 1 output -- key architecture points, critical areas, main data flows. Not the full map, just highlights relevant to the findings.]

---

## Appendix: Per-Model Raw Notes

### {Model 1 Name}
[Brief summary of this model's unique observations not captured in findings]

### {Model 2 Name}
[Brief summary of this model's unique observations not captured in findings]

### {Model 3 Name}
[Brief summary of this model's unique observations not captured in findings]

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

### Field Definitions

| Placeholder | Value |
|---|---|
| `{DATE}` | Date the review was performed (YYYY-MM-DD) |
| `{SCOPE_DESCRIPTION}` | What was reviewed (e.g., "PR #42", "src/ directory", "full repo") |
| `{FILE_COUNT}` | Total number of files analyzed across all phases |
| `{LIGHT_MODELS_LIST}` | Comma-separated names of models used in Phase 1 recon |
| `{POWERFUL_MODELS_LIST}` | Comma-separated names of models used in Phase 2 review |
| `{CRITICAL_COUNT}`, `{MEDIUM_COUNT}`, `{LOW_COUNT}` | Total finding counts by severity across all confidence tiers |
| `{CONFIRMED_COUNT}`, `{LIKELY_COUNT}`, `{POSSIBLE_COUNT}` | Total finding counts by consensus tier |
| `{TOP_3_CONCERNS}` | One-line summary of the three most important findings |
| `{FINDING_TITLE}` | Short descriptive title for the finding |
| `{category}` | Review dimension: security, performance, correctness, maintainability, error-handling, etc. |
| `{file:line}` | File path and line number (e.g., `src/auth.ts:47`) |
| `{model1}`, `{model2}`, `{model3}` | Names of models that flagged this finding |
| `{description}` | Clear explanation of the issue, using the most specific wording from among the agreeing models |
| `{suggestion}` | Actionable fix recommendation, combining suggestions from all agreeing models |
| `{Verified\|False Positive\|Inconclusive}` | Phase 3 verification verdict for this finding |
| `{verification_evidence}` | 1-2 sentence summary of how the finding was verified or why it was dismissed |
| `{false_positive_evidence}` | Explanation from Phase 3 agent for why this finding is not a real issue |
| `{VERIFICATION_MODELS_LIST}` | Comma-separated names of models used in Phase 3 verification |
| `{VERIFIED_COUNT}` | Total number of findings verified as real issues by Phase 3 |
| `{FP_COUNT}` | Total number of findings dismissed as false positives by Phase 3 |
| `{INCONCLUSIVE_COUNT}` | Total number of findings that could not be confirmed or denied by Phase 3 |
| `{models}` | Names of Phase 2 models that originally flagged this finding |

### Section Rules

- If a confidence tier has zero findings, include the section header with "No findings at this confidence level." beneath it.
- Within each confidence tier, sort findings: critical first, then medium, then low.
- Number findings sequentially across the entire report (F-1, F-2, F-3, ...) for easy cross-referencing.
- Keep the Codebase Map Summary to 10-20 lines. Focus on architecture points that contextualize the findings.
- The Per-Model Raw Notes appendix captures observations that did not map to a concrete finding but may still be useful (e.g., general code style notes, architectural concerns, praise for good patterns).
- If Phase 3 verification was performed, every finding in the main report sections must include a Verification field.
- Findings with verdict "False Positive" are moved to the Dismissed Findings section and removed from their original confidence tier section.
- If no Phase 3 was performed (e.g., user skipped it), omit Verification and Evidence fields entirely.
- The Dismissed Findings section is omitted if there are no false positives.

---

## Merging Instructions

Follow these steps to merge Phase 2 results into the final report.

### Step 1: Collect All Findings

Gather every finding from all three Phase 2 model responses. Normalize each finding into a consistent record: file, line, category, severity, description, suggestion, source model.

### Step 2: Group by File + Line Proximity + Category

Compare every pair of findings across models. Group findings that share:
- The same file path
- Line numbers within 5 lines of each other
- The same category

Each group becomes one consolidated finding. Ungrouped findings remain standalone.

### Step 3: Build Each Consolidated Finding

For each group:
- **Count** the number of distinct models that contributed. This determines the confidence tier (3 = Confirmed, 2 = Likely, 1 = Possible).
- **Pick the best description** -- use the most specific and actionable wording from among the contributing models. Do not average or water down.
- **Combine suggestions** -- merge non-redundant suggestions from all contributing models into a single recommendation. If models suggest different fixes, list them as alternatives.
- **Set severity** -- if models disagree on severity, use the highest severity any model assigned.
- **Set the canonical line number** -- use the most specific (lowest) line reference.

### Step 4: Sort

Order the report sections and findings:
1. Confirmed before Likely before Possible (confidence tier)
2. Within each tier: critical before medium before low (severity)
3. Within the same tier and severity: order by file path, then by line number

### Step 5: Deduplicate

Verify no finding appears in more than one confidence tier. If a finding was grouped, it appears only once at its determined confidence level. Remove exact duplicates.

### Step 6: Condense the Codebase Map

Take the Phase 1 codebase map output and distill it to 10-20 lines. Keep only:
- Top-level architecture and key module boundaries
- Critical code areas (authentication, data handling, external interfaces)
- Data flows relevant to the findings

Discard file-by-file inventories, boilerplate descriptions, and anything not directly useful for understanding the findings.

### Step 7: Capture Per-Model Unique Observations

Review each model's raw output for observations that did not become findings:
- General code quality impressions
- Architectural suggestions
- Positive patterns worth preserving
- Risks that are too vague to be a finding but worth noting

Summarize these briefly under each model's appendix section. Keep each to 3-5 bullet points.

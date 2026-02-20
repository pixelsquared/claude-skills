---
description: Run a multi-model consensus code review using Claude sub-agents
argument-hint: "[scope: file paths, directory, or 'staged'/'diff'/'branch']"
allowed-tools: ["Read", "Glob", "Grep", "Bash", "Write", "Task", "Skill"]
---

# Multi-Model Consensus Code Review

Use the **multi-model-code-review** skill to perform a three-phase code review of the target scope.

## Arguments

The user provided this scope: $ARGUMENTS

## Scope Resolution

Determine what to review based on the arguments:

- **No arguments provided**: Review the entire project (all source files, excluding build artifacts, node_modules, .git, binaries, lock files)
- **File or directory paths**: Review only the specified paths
- **"staged"**: Review staged git changes (`git diff --staged`)
- **"diff"**: Review unstaged git changes (`git diff`)
- **"branch"**: Review all changes on the current branch vs main (`git diff main...HEAD`)

## Execution

Invoke the `multi-model-code-review` skill and follow its complete three-phase workflow:

1. **Phase 1 (Recon)**: Launch 3 Haiku sub-agents in parallel to map the codebase structure, data flow, critical areas, and complexity hotspots. Each agent writes its report to `docs/reviews/YYYY-MM-DD-HH-MM/`. Merge their reports into a single codebase map.

2. **Phase 2 (Deep Review)**: Launch 3 powerful sub-agents in parallel (1 Opus + 2 Sonnet) with the codebase map as context. Each performs deep analysis across 6 dimensions and writes its report to the review directory.

3. **Merge & Score**: Match findings across agents by file proximity and category. Score by consensus (3/3 = Confirmed, 2/3 = Likely, 1/3 = Possible).

4. **Phase 3 (Verification)**: Launch up to 6 Sonnet sub-agents in parallel (one per review dimension with findings). Each agent verifies findings by reading source code, writing test scripts, executing them, and assigning verdicts (Verified/False Positive/Inconclusive). Each writes its verification report to the review directory.

5. **Final Report**: Update findings with verification status, move false positives to Dismissed section, and write the final consolidated report to `docs/reviews/YYYY-MM-DD-HH-MM/final-report.md`.

## Progress Updates

Keep the user informed between phases:
- After scope resolution: report file count and scope
- After Phase 1: report that recon is complete and summarize key findings (critical areas, hotspots)
- After Phase 2: report that deep review is complete and summarize consensus results
- After Phase 3: report verification summary (X verified, Y false positives, Z inconclusive)
- Present the final consolidated report with verification status
- Report the path to the review directory containing all artifacts

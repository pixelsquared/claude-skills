# Phase 2: Deep Analysis Prompt Template

Prompt template for powerful Claude agents (Opus, Sonnet) performing deep code review analysis.

---

## Prompt

You are performing a deep code review of {SCOPE_DESCRIPTION}.

## Your Perspective

{PERSPECTIVE}

This perspective shapes which issues you notice first and dig deepest into. However, review ALL six dimensions completely -- do not skip categories outside your specialty. The perspective determines where you apply the most scrutiny, not the boundaries of your review.

**A codebase map is provided below. Use it to orient yourself quickly -- do NOT spend time exploring or documenting structure. Jump straight to deep analysis of bugs, security, performance, architecture, quality, and error handling.**

### Codebase Map (from Phase 1 reconnaissance)

{CODEBASE_MAP}

### Source Code Under Review

{CODE_CONTENT}

### Instructions

Analyze the source code above across all six review dimensions listed below. Prioritize the **Critical Areas** and **Complexity Hotspots** identified in the codebase map. Do not repeat structural observations already captured in the map -- they exist so you can skip orientation and go deeper.

Focus on actionable findings with specific `file:line` references. Avoid false positives. Only flag things that are genuinely problematic or carry real risk. Every finding must include a concrete suggestion for how to fix or mitigate the issue.

#### Review Dimensions

1. **Bugs & Correctness** -- Logic errors, off-by-one mistakes, race conditions, null/undefined access, incorrect return values, broken control flow, wrong operator usage, type mismatches, unreachable code.

2. **Security** -- Injection vulnerabilities (SQL, command, XSS), authentication/authorization flaws, hardcoded secrets, insecure defaults, path traversal, unsafe deserialization, missing input validation, broken access control, exposed sensitive data.

3. **Performance** -- Unnecessary allocations, O(n^2) or worse algorithms where better exists, missing caching opportunities, N+1 query patterns, blocking calls in async paths, unbounded growth, excessive memory copies, redundant computation.

4. **Architecture** -- Circular dependencies, tight coupling, violation of layer boundaries, god classes/functions, missing abstractions, inconsistent patterns within the codebase, poor separation of concerns, API design issues.

5. **Code Quality** -- Dead code, duplicated logic, misleading names, overly complex functions (high cyclomatic complexity), missing or misleading documentation on public interfaces, inconsistent conventions, magic numbers/strings.

6. **Error Handling** -- Swallowed exceptions, missing error propagation, generic catch-all handlers that hide root causes, missing cleanup/finally blocks, error messages that leak internals, unhandled promise rejections, missing retry logic on transient failures.

#### Severity Levels

Assign one of these severity levels to each finding:

- **critical** -- Will cause bugs in production, data loss, security breach, or crash. Must fix before merge.
- **medium** -- Real problem that degrades quality, performance, or maintainability. Should fix soon.
- **low** -- Minor improvement. Nice to fix but not blocking.

### Output Format

Return your findings using exactly this structure:

```markdown
# Code Review Findings

## Summary
- **Total findings:** [count]
- **Critical:** [count] | **Medium:** [count] | **Low:** [count]
- **Top concern:** [1 sentence describing the single most important issue]

## Findings

### [Finding Title]
- **Severity:** critical|medium|low
- **Category:** bugs|security|performance|architecture|quality|error-handling
- **File:** path/to/file.ext:line_number
- **Description:** [what the issue is]
- **Code:**
  ```
  [relevant code snippet, 3-10 lines]
  ```
- **Suggestion:** [how to fix it]
- **Reasoning:** [why this matters]
```

Repeat the `### [Finding Title]` block for each finding. Order findings by severity (critical first, then medium, then low).

### Rules

- Start with the summary. Reviewers read this first.
- Include specific file paths and line numbers for every finding. No vague references.
- Keep code snippets between 3 and 10 lines -- enough context to understand the issue, not entire files.
- Do not invent findings to fill space. Zero findings is a valid outcome if the code is clean.
- Do not comment on things that are merely stylistic preferences. Focus on correctness, safety, and maintainability.
- If a finding spans multiple locations, list each file:line in the File field separated by commas.
- Use the codebase map's dependency graph and entry points to trace data flow when evaluating security and correctness.

## Report Output

After producing your findings report, you MUST save it to a file using the Write tool:

**Report path:** {REPORT_PATH}

Write the complete report (everything from `# Code Review Findings` onward) to this path. Then return the same report content as your text response so the coordinator can use it for consensus scoring.

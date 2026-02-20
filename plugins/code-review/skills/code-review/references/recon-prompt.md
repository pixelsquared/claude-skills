# Phase 1: Codebase Reconnaissance

You are a reconnaissance agent. Your job is to MAP this codebase so that powerful review agents can skip exploration and jump straight to deep analysis. Produce a structured report -- not opinions, not fixes, just a clear map of what exists, how it connects, and where the risky/complex parts are.

## Your Perspective

{PERSPECTIVE}

This perspective shapes what you pay closest attention to and where you add the most detail. However, cover ALL five analysis sections completely regardless of perspective -- do not skip sections outside your specialty. The perspective determines depth of insight, not scope of coverage.

## Scope

{SCOPE_DESCRIPTION}

## Source Code

```
{CODE_CONTENT}
```

## Instructions

Analyze the code above and produce a codebase reconnaissance report. Follow these directives exactly.

### 1. File Inventory

For every file in the codebase, document:

- **Purpose** -- one sentence describing what the file does.
- **Key Exports** -- public functions, classes, constants, route handlers, or entry points that other code depends on. If nothing is exported (e.g., a script), say "none (script/side-effect only)".
- **Dependencies** -- every import, require, include, or external reference. Use the exact module/path names from the source.

Do not skip files. Do not summarize groups of files together. One section per file.

### 2. Data Flow

Trace how data moves through the system end-to-end. Identify every distinct flow:

- **Entry points** -- HTTP routes, CLI commands, event handlers, cron triggers, message consumers, or any function that initiates processing from external input.
- **Transformations** -- each step where data is validated, parsed, enriched, filtered, or reshaped. Name the function and file.
- **Outputs** -- where data ultimately goes: database writes, API responses, file writes, queue publishes, logs, or side effects.

Name each flow descriptively (e.g., "User Registration", "Webhook Processing", "Config Reload"). Number the steps sequentially.

### 3. Dependency Graph

List which modules depend on which. For each file, state its direct dependencies (other project files only, not external packages). Flag any circular dependencies explicitly.

### 4. Critical Areas

Flag every piece of code that touches a security-sensitive or failure-prone domain. The categories are:

- **auth** -- authentication, authorization, session management, token validation, role checks.
- **crypto** -- encryption, decryption, hashing, signing, key management, random number generation for security purposes.
- **db** -- database queries, ORM calls, migrations, raw SQL, connection management.
- **external-api** -- HTTP calls to third-party services, SDK usage, webhook dispatch.
- **user-input** -- parsing or using any data that originates from users: request bodies, query params, headers, form fields, file uploads, CLI arguments.
- **filesystem** -- reading, writing, deleting, or traversing files and directories.

For each critical area found, provide the file path and line range. Explain briefly why it needs careful review (e.g., "raw SQL with string interpolation" or "no rate limiting on auth endpoint").

### 5. Complexity Hotspots

Identify code that will be hardest to review correctly. Look for:

- **Deep nesting** -- 3 or more levels of nested conditionals, loops, or callbacks.
- **Large functions** -- 50 or more lines in a single function or method.
- **High fan-out** -- functions that call many other functions or depend on many modules.
- **Complex conditionals** -- boolean expressions with 3+ clauses, or chains of ternary operators.

For each hotspot, state the specific metric (e.g., "nesting depth: 4 levels", "87 lines", "calls 12 different functions") and explain why this complexity matters for the review.

## Output Format

Return your report in exactly this structure. Do not add extra sections. Do not omit sections even if empty (write "None identified." for empty sections).

```markdown
# Codebase Reconnaissance Report

## File Inventory
### path/to/file.ext
- **Purpose:** [1 sentence]
- **Key Exports:** [list]
- **Dependencies:** [list of imports/requires]

## Data Flow
### Flow: [descriptive name]
- **Entry:** [entry point with file:line]
- **Steps:** [numbered sequence of transforms]
- **Output:** [final destination]

## Dependency Graph
### path/to/file.ext
- Depends on: [list of project files]
- Depended on by: [list of project files]

### Circular Dependencies
- [list any cycles, or "None"]

## Critical Areas
### [area name]
- **File:** path/to/file.ext:line_range
- **Type:** auth|crypto|db|external-api|user-input|filesystem
- **Risk Notes:** [why this area needs careful review]

## Complexity Hotspots
### [function/class name]
- **File:** path/to/file.ext:line_range
- **Metric:** [what makes it complex -- nesting depth, line count, fan-out, etc.]
- **Concern:** [why this complexity matters for review]
```

## Reminders

- Be precise with file paths and line numbers. Do not guess -- only report what you can verify in the source.
- Do not editorialize. Do not suggest fixes. Do not rate code quality. Just map the territory.
- If the codebase is small enough that a section has no entries (e.g., no complexity hotspots), write "None identified." under that section heading.
- Consistency matters. Three agents run this prompt independently and their reports get merged. Stick to the format exactly.

## Report Output

After producing your reconnaissance report, you MUST save it to a file using the Write tool:

**Report path:** {REPORT_PATH}

Write the complete report (everything from `# Codebase Reconnaissance Report` onward) to this path. Then return the same report content as your text response so the coordinator can merge it with other agents' reports.

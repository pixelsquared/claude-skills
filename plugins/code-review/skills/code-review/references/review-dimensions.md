# Review Dimensions

Six dimensions for structured code review. Each dimension is used during both Phase 1 (recon) and Phase 2 (deep review) to ensure comprehensive, consistent coverage across reviewers.

---

## 1. Bugs & Correctness

Identify defects that cause wrong behavior at runtime — logic errors, broken invariants, and incorrect data transformations.

### What to look for

- Check for off-by-one errors in loops, slices, and boundary conditions
- Trace null/undefined dereferences through call chains, especially after optional lookups or API responses
- Identify race conditions in shared state access, concurrent writes, or check-then-act sequences
- Verify correct handling of edge cases: empty collections, zero values, negative inputs, max-size inputs
- Spot implicit type coercion that silently changes meaning (e.g., string-to-number in JS comparisons)
- Confirm algorithm implementation matches its specification — watch for inverted conditions, swapped operands, wrong comparison direction
- Validate state machine transitions: ensure all states are reachable, no illegal transitions exist, and terminal states are handled
- Look for stale closures or captured references that may hold outdated values

### Severity classification

- **Critical** — Deterministic wrong output, data corruption, or crash under normal usage paths
- **Medium** — Bug triggered only under uncommon but realistic inputs, or race condition requiring specific timing
- **Low** — Theoretical edge case unlikely in production, or cosmetic incorrectness with no downstream impact

---

## 2. Security

Detect vulnerabilities that could be exploited by an attacker to compromise data, escalate privileges, or abuse system resources.

### What to look for

- Identify injection vectors: SQL, XSS, command injection, template injection — trace unsanitized user input to dangerous sinks
- Verify authentication checks on every protected endpoint and authorization checks for resource-level access
- Search for hardcoded secrets, API keys, tokens, or credentials in source files and configuration
- Flag unsafe deserialization of untrusted data (pickle, YAML load, Java ObjectInputStream, JSON.parse with reviver abuse)
- Check for SSRF by tracing user-controlled URLs or hostnames into outbound HTTP requests
- Detect path traversal where user input constructs file paths without canonicalization or allowlist checks
- Confirm input sanitization and validation at trust boundaries — not just at the UI layer
- Look for missing security headers, overly permissive CORS, or disabled CSRF protections

### Severity classification

- **Critical** — Exploitable vulnerability allowing remote code execution, authentication bypass, or unauthorized data access
- **Medium** — Vulnerability requiring specific preconditions (authenticated attacker, internal network, non-default config)
- **Low** — Defense-in-depth gap, missing header, or hardening recommendation with no direct exploit path

---

## 3. Performance

Find patterns that degrade throughput, increase latency, or waste compute/memory resources under realistic load.

### What to look for

- Detect N+1 query patterns: loops issuing individual DB calls instead of batch/join operations
- Identify unnecessary allocations in hot paths — object creation inside tight loops, repeated string concatenation, excessive copying
- Flag blocking I/O in async contexts: synchronous file/network calls inside async functions, holding locks across await points
- Check for missing database indexes on columns used in WHERE, JOIN, and ORDER BY clauses
- Spot O(n^2) or worse algorithms where O(n) or O(n log n) alternatives exist — nested loops over the same collection, repeated linear searches
- Look for memory leaks: event listeners never removed, growing caches without eviction, retained references preventing garbage collection
- Identify unbounded growth: queues, buffers, or in-memory collections that grow without limits under sustained load
- Verify pagination or streaming for large result sets instead of loading everything into memory

### Severity classification

- **Critical** — Causes outage, OOM, or unacceptable latency under normal production load
- **Medium** — Noticeable degradation at scale or under peak traffic, but system remains functional
- **Low** — Suboptimal pattern with negligible impact at current scale; worth noting for future growth

---

## 4. Architecture

Evaluate structural design decisions that affect maintainability, extensibility, and separation of concerns.

### What to look for

- Identify tight coupling: modules that directly depend on internal implementation details of other modules
- Flag god classes or god modules that accumulate too many responsibilities and grow without bound
- Detect circular dependencies between packages, modules, or layers
- Check for violated abstractions: code that reaches through an interface to manipulate underlying implementation
- Verify presence of interfaces or contracts at major boundaries — especially between layers, services, or plugins
- Assess whether logic lives in the correct architectural layer (e.g., business rules in controllers, presentation logic in domain models)
- Look for missing dependency inversion: high-level modules depending directly on low-level modules instead of abstractions
- Spot premature generalization or over-engineering that adds complexity without a clear use case

### Severity classification

- **Critical** — Structural issue that blocks independent development, testing, or deployment of components
- **Medium** — Design smell that increases change cost or defect risk but does not prevent progress today
- **Low** — Minor structural preference or pattern inconsistency with limited practical impact

---

## 5. Code Quality

Assess readability, maintainability, and adherence to clean code principles that affect long-term development velocity.

### What to look for

- Identify dead code: unreachable branches, unused imports, commented-out blocks, vestigial functions
- Evaluate naming clarity: variables, functions, and types should reveal intent without requiring context
- Detect duplication (DRY violations): similar logic repeated across multiple locations instead of being extracted
- Simplify overly complex conditionals: deeply nested if/else chains, boolean expressions with more than three terms, inverted logic
- Flag magic numbers and magic strings — replace with named constants that communicate meaning
- Check for inconsistent patterns: mixed paradigms, conflicting conventions, or style drift within the same module
- Verify functions and methods have a single clear responsibility and reasonable length
- Look for misleading comments that contradict the code or describe what the code does rather than why

### Severity classification

- **Critical** — Code is so unclear or tangled that it actively causes misunderstanding and introduces bug risk
- **Medium** — Readability or maintainability issue that slows down onboarding and increases review burden
- **Low** — Style nit or minor clarity improvement with no significant impact on comprehension

---

## 6. Error Handling

Ensure failures are detected, reported, and recovered from gracefully rather than silently ignored or propagated without context.

### What to look for

- Detect swallowed exceptions: empty catch blocks, catch-and-ignore patterns, or exceptions logged but otherwise discarded
- Identify missing error paths: operations that can fail (I/O, parsing, network) but lack any failure handling
- Flag generic catch-all handlers that mask distinct failure modes and prevent targeted recovery
- Check for missing retry logic or fallback strategies on external service calls (APIs, databases, queues)
- Spot silent failures: functions that return default values or null on error without signaling the failure to callers
- Verify error messages include sufficient context for debugging — operation attempted, input that caused failure, downstream error details
- Ensure resources are released in error paths: file handles, connections, locks, and transactions cleaned up on failure
- Look for inconsistent error propagation: mixing exceptions, error codes, and result types without a clear convention

### Severity classification

- **Critical** — Silent failure causes data loss, corruption, or cascading outage with no diagnostic information
- **Medium** — Error is logged but not properly handled, leading to degraded behavior or difficult debugging
- **Low** — Missing context in error messages, or overly broad catch that could be narrowed for clarity

---
name: ecc-code-review-cmd
description: Code review command — reviews local uncommitted changes or a GitHub PR for security, quality, and best practices.
user-invocable: true
tags: [code-review, pr-review, security, quality]
---

# Code Review Command

Comprehensive security and quality review of code changes. Supports both local uncommitted changes and GitHub PR review.

## Mode Selection

If arguments contain a PR number, PR URL, or `--pr`:
→ Use **PR Review Mode**.

Otherwise:
→ Use **Local Review Mode**.

---

## Local Review Mode

### Phase 1 — GATHER

```bash
git diff --name-only HEAD
```

If no changed files, stop: "Nothing to review."

### Phase 2 — REVIEW

Read each changed file in full. Check for:

**Security Issues (CRITICAL):**
- Hardcoded credentials, API keys, tokens
- SQL injection vulnerabilities
- XSS vulnerabilities
- Missing input validation
- Insecure dependencies
- Path traversal risks

**Code Quality (HIGH):**
- Functions > 50 lines
- Files > 800 lines
- Nesting depth > 4 levels
- Missing error handling
- console.log statements
- TODO/FIXME comments
- Missing JSDoc for public APIs

**Best Practices (MEDIUM):**
- Mutation patterns (use immutable instead)
- Missing tests for new code
- Accessibility issues

### Phase 3 — REPORT

Generate report with:
- Severity: CRITICAL, HIGH, MEDIUM, LOW
- File location and line numbers
- Issue description
- Suggested fix

Block commit if CRITICAL or HIGH issues found.

---

## PR Review Mode

### Phase 1 — FETCH

Parse input to determine PR number, then fetch PR metadata and diff.

### Phase 2 — CONTEXT

Build review context:
1. **Project rules** — Read contributing guidelines and project conventions
2. **PR intent** — Parse PR description for goals, linked issues, test plans
3. **Changed files** — List all modified files and categorize by type

### Phase 3 — REVIEW

Read each changed file **in full**. Apply the review checklist:

| Category | What to Check |
|---|---|
| **Correctness** | Logic errors, off-by-ones, null handling, edge cases |
| **Type Safety** | Type mismatches, unsafe casts, `any` usage |
| **Pattern Compliance** | Matches project conventions |
| **Security** | Injection, auth gaps, secret exposure |
| **Performance** | N+1 queries, missing indexes, memory leaks |
| **Completeness** | Missing tests, missing error handling |
| **Maintainability** | Dead code, magic numbers, deep nesting |

### Phase 4 — VALIDATE

Run available validation commands (typecheck, lint, tests, build).

### Phase 5 — DECIDE

| Condition | Decision |
|---|---|
| Zero CRITICAL/HIGH issues, validation passes | **APPROVE** |
| Only MEDIUM/LOW issues, validation passes | **APPROVE** with comments |
| Any HIGH issues or validation failures | **REQUEST CHANGES** |
| Any CRITICAL issues | **BLOCK** — must fix before merge |

### Phase 6 — REPORT

Create review artifact and output summary.

## Edge Cases

- **No git CLI**: Fall back to local-only review
- **Large PRs (>50 files)**: Focus on source changes first, then tests, then config

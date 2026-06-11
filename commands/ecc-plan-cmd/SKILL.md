---
name: ecc-plan-cmd
description: Restate requirements, assess risks, and create step-by-step implementation plan. Waits for user confirmation before touching any code.
user-invocable: true
tags: [planning, implementation, requirements, phasing]
---

# Plan Command

This command creates a comprehensive implementation plan before writing any code. It accepts either free-form requirements or a planning document.

## What This Command Does

1. **Restate Requirements** - Clarify what needs to be built
2. **Identify Risks** - Surface potential issues and blockers
3. **Create Step Plan** - Break down implementation into phases
4. **Wait for Confirmation** - MUST receive user approval before proceeding

## When to Use

Use this command when:
- Starting a new feature
- Making significant architectural changes
- Working on complex refactoring
- Multiple files/components will be affected
- Requirements are unclear or ambiguous

## How It Works

The agent will:

1. **Analyze the request** and restate requirements in clear terms
2. **Ground the plan** in relevant codebase patterns when the repo is available
3. **Break down into phases** with specific, actionable steps
4. **Identify dependencies** between components
5. **Assess risks** and potential blockers
6. **Estimate complexity** (High/Medium/Low)
7. **Present the plan** and WAIT for your explicit confirmation

## Pattern Grounding

Before writing the plan, search the codebase for conventions the implementation should mirror:

| Category | What to capture |
|---|---|
| Naming | File, function, type naming in the affected area |
| Error handling | How failures are raised, returned, logged |
| Logging | Levels, format, and what gets logged |
| Data access | Repository, service, query patterns |
| Tests | Test file location, framework, fixtures |

## Plan Output Format

```markdown
# Implementation Plan: [Feature Name]

## Overview
[2-3 sentence summary]

## Requirements
- [Requirement 1]
- [Requirement 2]

## Files to Change
| File | Action | Why |

## Implementation Steps
### Phase 1: [Phase Name]
1. Step with file path, action, and validation

## Testing Strategy
- Unit tests, integration tests, E2E tests

## Risks & Mitigations
| Risk | Likelihood | Mitigation |

## Success Criteria
- [ ] All tasks complete
- [ ] Validation passes
```

## Important Notes

**CRITICAL**: This command will **NOT** write any code until you explicitly confirm the plan with "yes" or "proceed" or similar affirmative response.

If you want changes, respond with:
- "modify: [your changes]"
- "different approach: [alternative]"
- "skip phase 2 and do phase 3 first"

## Integration with Other Skills

After planning:
- Use the `ecc-tdd-workflow` skill to implement with test-driven development
- Use `ecc-build-fix-cmd` if build errors occur
- Use `ecc-code-review-cmd` to review completed implementation

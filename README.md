# ECC Skills for OpenClaw

This is a port of the top agents, skills, rules, and commands from [Everything Claude Code (ECC)](https://github.com/anthropics/ecc) into OpenClaw-compatible SKILL.md format.

## What This Is

ECC is a comprehensive collection of AI coding agents, skills, rules, and commands originally designed for Claude Code. This package converts the most valuable ones into OpenClaw's universal skill format so they can be used with any OpenClaw-compatible agent.

## Directory Structure

```
ecc-openclaw-skills/
├── agents/          # Invocable agent personas (code reviewer, architect, etc.)
├── skills/          # Reference/teaching material (TDD, security, patterns)
├── rules/           # Coding standards and conventions (auto-applied)
└── commands/        # User-invocable workflow commands
```

## Installation

Install individual skills:

```bash
openclaw skills install ./ecc-openclaw-skills/agents/ecc-code-reviewer/
openclaw skills install ./ecc-openclaw-skills/skills/ecc-tdd-workflow/
openclaw skills install ./ecc-openclaw-skills/rules/ecc-common-rules/
openclaw skills install ./ecc-openclaw-skills/commands/ecc-code-review-cmd/
```

Or install all at once:

```bash
# Install all agents
for dir in ./ecc-openclaw-skills/agents/*/; do openclaw skills install "$dir"; done

# Install all skills
for dir in ./ecc-openclaw-skills/skills/*/; do openclaw skills install "$dir"; done

# Install all rules
for dir in ./ecc-openclaw-skills/rules/*/; do openclaw skills install "$dir"; done

# Install all commands
for dir in ./ecc-openclaw-skills/commands/*/; do openclaw skills install "$dir"; done
```

## Included Content

### Agents (user-invocable)
| Skill ID | Description |
|----------|-------------|
| ecc-code-reviewer | Expert code review with severity-based findings |
| ecc-security-reviewer | OWASP Top 10 and vulnerability detection |
| ecc-tdd-guide | Test-driven development enforcement |
| ecc-architect | System design and architecture decisions |
| ecc-build-resolver | Minimal-diff build error fixing |
| ecc-planner | Implementation planning with phased breakdown |
| ecc-performance-optimizer | Performance profiling and optimization |
| ecc-doc-updater | Documentation and codemap generation |

### Skills (reference material)
| Skill ID | Description |
|----------|-------------|
| ecc-tdd-workflow | Full TDD workflow with patterns and examples |
| ecc-security-review | Security checklist and vulnerability patterns |
| ecc-coding-standards | Cross-language coding conventions |
| ecc-git-workflow | Branching, commits, PRs, and conflict resolution |
| ecc-deployment-patterns | CI/CD, Docker, health checks, rollbacks |
| ecc-docker-patterns | Docker Compose, networking, volumes, security |
| ecc-error-handling | Typed errors, retries, error boundaries |
| ecc-continuous-learning | Instinct-based learning system |
| ecc-python-patterns | Pythonic idioms and best practices |
| ecc-plan-orchestrate | Plan-to-agent-chain orchestration |

### Rules (auto-applied conventions)
| Skill ID | Description |
|----------|-------------|
| ecc-common-rules | Combined common rules (style, testing, security, performance, workflow) |
| ecc-typescript-rules | TypeScript/JavaScript specific conventions |
| ecc-python-rules | Python specific conventions |
| ecc-golang-rules | Go specific conventions |

### Commands (user-invocable workflows)
| Skill ID | Description |
|----------|-------------|
| ecc-code-review-cmd | Local or PR code review workflow |
| ecc-plan-cmd | Implementation planning command |
| ecc-build-fix-cmd | Detect and fix build errors incrementally |

## Credits

Original content from the [Everything Claude Code (ECC)](https://github.com/anthropics/ecc) project. Ported to OpenClaw format with minimal adaptations (generic agent references replacing tool-specific ones).

## License

See the original ECC repository for licensing terms.

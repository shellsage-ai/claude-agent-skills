# Claude Agent Skills

Free, production-ready agent skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Drop these into any project to give your AI agent specialized capabilities.

## What Are Agent Skills?

Agent skills are structured instruction sets that give Claude Code domain-specific expertise. Instead of re-explaining complex workflows every session, skills encode your best practices into reusable, shareable modules.

## Included Skills

### ðŸ“Š Git Changelog Generator

Automatically generates user-facing changelogs from git history. Analyzes commits, groups by type, and produces clean markdown.

```markdown
# SKILL.md â€” place in your project root or .claude/skills/

## Git Changelog Generator

When asked to generate a changelog:
1. Run `git log --oneline --since="last month"` to get recent commits
2. Categorize commits: Features, Fixes, Improvements, Breaking Changes
3. Group by category with most impactful changes first
4. Write CHANGELOG.md in Keep a Changelog format
5. Include PR/issue links where commit messages reference them

### Output Format
## [Unreleased] - YYYY-MM-DD
### Added
- Feature description (#PR)
### Fixed
- Bug fix description (#PR)
```

### ðŸ” Code Review Agent

Performs thorough code reviews with security, performance, and style analysis.

```markdown
# SKILL.md

## Code Review Agent

When reviewing code changes:
1. Run `git diff main...HEAD` to see all changes
2. For each changed file, analyze:
   - Security: SQL injection, XSS, secrets in code, unsafe deserialization
   - Performance: N+1 queries, unnecessary allocations, missing indexes
   - Style: naming conventions, dead code, overly complex functions
   - Tests: coverage gaps, edge cases, mock quality
3. Rate severity: ðŸ”´ Critical | ðŸŸ¡ Warning | ðŸ”µ Suggestion
4. Output a structured review with file:line references
5. Suggest specific fixes with code snippets
```

### ðŸš€ Deployment Preflight

Runs a comprehensive deployment checklist before shipping.

```markdown
# SKILL.md

## Deployment Preflight Check

Before any deployment:
1. Run test suite: `npm test` (or equivalent)
2. Check for uncommitted changes: `git status`
3. Verify environment variables are set (not hardcoded)
4. Check for console.log/debug statements in production code
5. Verify package-lock.json is committed
6. Run build: `npm run build` â€” confirm zero errors
7. Check bundle size hasn't grown >10% vs main branch
8. Generate preflight report with pass/fail for each check

### Abort Conditions (any = stop deployment)
- Test failures
- Uncommitted changes
- Missing env vars referenced in code
- Build errors
```

## How to Use

1. Copy a skill's `SKILL.md` content into your project's `.claude/skills/` directory
2. Claude Code automatically picks it up
3. Ask Claude to perform the skill's task â€” it follows the encoded instructions

## Writing Your Own Skills

A good skill has:
- **Clear trigger** â€” when should Claude use this?
- **Step-by-step instructions** â€” specific commands and checks
- **Output format** â€” what the result should look like
- **Abort conditions** â€” when to stop and ask for help

## Want More?

These free skills cover the basics. For production agent deployments:

- **[Agent Skills Launch Pack](https://shellsage-ai.github.io/)** ($29) â€” 12 battle-tested skills covering CI/CD, monitoring, security scanning, database ops, and more
- **[Agent Skill Builder Kit](https://shellsage-ai.github.io/)** ($24) â€” Templates and framework for building, testing, and publishing your own custom skills

**[Browse all kits â†’](https://shellsage-ai.github.io/)**

## License

MIT

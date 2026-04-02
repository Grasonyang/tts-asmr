---
name: git-commit-creator
description: Generate standardized git commit messages in the format `[action]: [description]`. Trigger this skill when the user wants to commit changes, needs a commit message, or is preparing a git commit. Ensure the message follows the `[action]: [what]` format using predefined action types like `init`, `feat`, or `fix`. Also use this skill when staging and committing multiple files to enforce one-commit-per-logical-unit best practices.
---

# Git Commit Creator

This skill helps you generate consistent and clear git commit messages following a specific convention: `[action]: [description]`.

## Methodology

When generating a commit message:
1. **Analyze the changes**: Use `git diff --cached` (or similar tools) to understand what changes are being committed.
2. **Determine the action**: Choose the most appropriate action type from the list below.
3. **Write the description**: Summarize the change succinctly in lowercase, starting with an imperative verb (e.g., "add", "fix", "update").

## Action Types

Use the following action types based on the nature of the change:

- **init**: For the project initialization or first commit.
- **feat**: A new feature or significant addition.
- **fix**: A bug fix.
- **docs**: Documentation only changes.
- **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc).
- **refactor**: A code change that neither fixes a bug nor adds a feature.
- **test**: Adding missing tests or correcting existing tests.
- **chore**: Changes to the build process or auxiliary tools and libraries such as documentation generation.

## Format

The output must be a single line following this exact template:
`[action]: [description]`

## Length Rules

A good commit message is short and focused. Follow these constraints:

- **Title line**: Maximum **72 characters** (including action prefix). This is a hard limit — anything beyond 72 characters gets truncated in most git tools.
- **One logical change per commit**: If you have multiple unrelated changes, split them into separate commits. Each commit should represent one meaningful, self-contained unit of work.
- **Description must be concise**: Use the fewest words necessary to capture the intent. Omit articles ("a", "the") when it helps. Avoid repeating information already conveyed by the action type.

### How to split commits

When there are many changed files, group them by logical purpose:

| Strategy | Example |
|----------|---------|
| By file purpose | `docs: add data strategy documentation` |
| By feature | `feat: add user login endpoint` |
| By layer | `docs: add architecture overview` |

Avoid cramming multiple unrelated changes into one commit. If your description needs "and" to list multiple things, consider splitting.

## Examples

**Example 1: Initial commit**
Input: Project setup with basic structure
Output: `init: initialize project structure`

**Example 2: Adding a new login feature**
Input: Implemented JWT authentication for user login
Output: `feat: add jwt authentication for user login`

**Example 3: Fixing a crash**
Input: Resolved null pointer exception in payment processing
Output: `fix: resolve null pointer in payment processing`

**Example 4: Updating README**
Input: Added installation instructions to README.md
Output: `docs: update installation instructions in readme`

**Example 5: Bad — too long (DON'T do this)**
Input: Added architecture docs, data strategy, acoustic model, evaluator, preference learning, and inference acceleration documentation
Output (BAD ❌): `docs: add architecture, data strategy, acoustic model, evaluator, preference learning, and inference acceleration documentation`
Output (GOOD ✅): Split into multiple commits, one per document.

**Example 6: Multiple docs — split correctly**
```
git add .docs/architecture.md && git commit -m "docs: add system architecture overview"
git add .docs/phase1-data-strategy.md && git commit -m "docs: add data strategy documentation"
git add .docs/phase2-acoustic-model.md && git commit -m "docs: add acoustic model documentation"
```

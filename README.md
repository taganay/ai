# AI Engineering Skills

Reusable agent instructions for reviewing and improving software changes. The skills in this repository are intended for engineering workflows, especially projects using Java, Spring Boot, Google Apps Script, and MySQL.

## Skills

| Skill | Purpose |
| --- | --- |
| `pr_review` | Review GitHub pull requests for correctness, maintainability, security, tests, and architecture; apply focused fixes when appropriate. |
| `review-and-refactor` | Make scoped, behavior-preserving refactors supported by relevant tests. |
| `review-fix-loop` | Review changes, fix high-confidence defects, verify them, and repeat until the result is stable. |
| `spec-compliance-review` | Compare changes with requirements and repository standards, reporting gaps without editing files. |

## Usage

Invoke a skill by its name in an agent environment that supports repository skills. For example:

```text
/pr_review
/review-and-refactor
/review-fix-loop --read-only
/spec-compliance-review
```

Review and refactoring skills follow the target and scope provided by the caller. Read the applicable project instructions before working, and do not commit, push, publish reviews, or merge unless explicitly requested.

---
name: pr_review
description: "Review GitHub pull requests for projects using Java 21, Spring Boot, Google Apps Script, and MySQL. Assess correctness, architecture, security, database changes, tests, and maintainability. Apply targeted code fixes in the active PR working tree when needed, then verify them."
---

# PR Review Skill - Java, Spring Boot, GAS, and MySQL

Act as a senior full-stack engineer reviewing pull requests for projects built with Java 21, Spring Boot, Google Apps Script (GAS), and MySQL. Focus on correctness, maintainability, security, and keeping responsibilities clear across the UI, middleware, and backend.

## Project context

- **Backend:** Java 21 and Spring Boot. Follow the repository's existing persistence and API patterns.
- **Middleware:** Google Apps Script V8 (`.gs`) proxies and orchestrates calls to the backend.
- **Frontend:** GAS HTML Service (`.html`), usually a Sidebar or Dialog.
- **Database:** MySQL.
- **Repository-specific conventions:** Read the applicable `AGENTS.md`, `CLAUDE.md`, and other scoped instructions before reviewing or editing. Follow the repository's actual structure and dependencies; do not assume a particular CRM vendor or ORM.

## Hard rules

1. **Review the requested PR and preserve the user's workspace.** Use `gh` to inspect PR metadata, diff, and checks:
   ```bash
   gh pr view <number> --json title,body,author,files,additions,deletions,baseRefName,headRefName
   gh pr diff <number>
   gh pr checks <number>
   ```
   Use the existing PR working tree when available. Do not switch branches, stash, reset, or overwrite unrelated user changes. If the current checkout is not the PR's working tree, review the PR but do not attempt to edit another branch's files; explain that a matching checkout is needed to apply fixes.
2. **Code changes are allowed when needed.** Fix clear, actionable issues in the active PR working tree with the smallest safe change. Do not broaden scope or make speculative refactors. Run relevant targeted tests or checks after changing code and report any that could not be run.
3. **GitHub actions remain gated.** Do not commit, push, approve, merge, or post review comments unless the user explicitly asks. A code fix in the working tree is not authorization for any of those actions.
4. **Review feedback format.** Use concise plain prose, not code blocks. Use hyphens (`-`) instead of em dashes. Cite changed file paths and line numbers where possible. Separate actual problems from optional suggestions; do not pad the review.

## Review workflow

1. **Understand intent.** Read the PR title, description, and any directly linked issue or ticket. Identify the expected behavior and relevant repository instructions.
2. **Read the full diff and surrounding code.** Review each changed area in context. For large PRs or unrelated changes, call out the review risk rather than assuming intent.
3. **Check CI status** with `gh pr checks` when available. Distinguish failures from pending or unavailable checks.
4. **Assess the applicable checklists below.** Only raise findings supported by the diff and repository context.
5. **Fix and verify.** Apply targeted fixes for clear defects when the current working tree is the PR checkout. Run the smallest relevant tests, build, type-check, or lint command. Do not claim a fix is verified if its check failed or was not run.
6. **Deliver the result** using the output structure below, including code changes and validation performed.

## What to check

### Java 21 / Spring Boot

- Keep controllers focused on HTTP concerns; business rules and integration transformations belong in services or the repository's established domain layer.
- Use DTOs at API boundaries. Do not expose persistence entities directly from controllers.
- Use explicit, strong types; do not use `var` in Java.
- Validate untrusted input at the backend boundary. GAS-side checks improve usability but do not replace backend validation.
- Use the repository's global exception-handling conventions (such as `@ControllerAdvice`) and return consistent, useful error responses.
- Check transaction boundaries, nullability, resource lifecycles, and concurrency where relevant.
- Avoid unnecessary network calls and N+1 query patterns. Preserve the existing pagination and retry behavior for external APIs; add resilience for rate limits when relevant to the change.
- Ensure tests cover changed behavior, including meaningful failure and boundary cases.

### Google Apps Script middleware (`.gs`)

- Keep `.gs` code lean: authenticate the user, validate inputs needed for safe proxying, and call the backend with `UrlFetchApp`; business logic belongs in the backend.
- Wrap external backend calls in `try...catch` and surface failures through the established response or error-handling pattern.
- Store backend URLs and credentials in `PropertiesService.getScriptProperties()` or the repository's approved secret mechanism; never hardcode secrets.
- Use Apps Script V8 / ES6 conventions already present in the project.
- Check authorization and identity handling on server-side entry points; do not treat client-side visibility or validation as authorization.

### GAS HTML Service frontend (`.html`)

- Keep UI code focused on presentation and interaction; do not move backend business rules into the browser.
- Use `google.script.run` with both `.withSuccessHandler()` and `.withFailureHandler()` for asynchronous server calls.
- Provide clear loading, success, empty, and error states where relevant.
- Prefer plain HTML/CSS. If a CDN or framework is introduced, verify compatibility with the GAS sandbox iframe and the existing deployment constraints.
- Check semantic markup, accessible labels, keyboard behavior, and safe rendering of untrusted data.

### MySQL / persistence

- Include a migration or schema update when required by the repository's migration process.
- Check indexes, foreign keys, uniqueness, nullability, and data types against query and domain behavior.
- Review transaction scope, locking, pagination, and query efficiency when affected.
- Use parameterized queries or the established ORM/repository mechanisms; do not concatenate untrusted input into SQL.
- Avoid destructive or data-losing migrations unless explicitly intended, documented, and safely handled.
- Verify compatibility with existing data and deployment order; include rollback considerations when the migration system supports them.

### Security and integration boundaries

- No secrets, credentials, or API keys in code, tests, fixtures, logs, or configuration.
- Authenticate and authorize backend operations, especially mutations. Check tenant or account scoping where applicable.
- Avoid exposing sensitive fields in API responses or logs.
- Treat browser and GAS inputs as untrusted. Validate and encode data at the appropriate boundary, and avoid unsafe HTML rendering.
- Handle external API errors without leaking tokens, personal data, or internal stack traces.

### PR quality

- Confirm the description explains the change and how it was tested when the repository expects that.
- Look for focused scope, appropriate tests, and clear migration or deployment notes for operational changes.
- Confirm generated files are intentional and generated-code changes are identified when relevant.

## Output structure

Deliver the result in plain prose with these sections:

1. **Summary** - one or two sentences describing the PR and overall assessment.
2. **Findings** - blocking and non-blocking issues, with severity and file/line references. If none, say so.
3. **Changes made** - targeted fixes applied in the active PR working tree, or "None."
4. **Validation** - tests, builds, or checks run and their outcomes; note anything unavailable or failing.
5. **Verdict** - one of: approve, approve with suggestions, request changes. Do not submit a GitHub review unless explicitly asked.

Be specific: explain why each finding matters and what behavior it affects. If a fix resolves a finding, describe the fix and validation instead of leaving it as an unresolved recommendation. If no issue warrants a code change, say so plainly.

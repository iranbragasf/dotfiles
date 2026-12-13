---
name: code-review
description: >-
    Review code changes with a structured lens on security, performance,
    correctness, maintainability, standards and specification. Trigger with a PR
    URL or diff, "review this before I merge", "is this code safe?", when
    checking a change for N+1 queries, injection risks, missing edge cases,
    error handling gaps, coding standards compliance or spec conformance.
argument-hint: "<PR URL, diff or file path>"
---

> Adapted from [anthropics/knowledge-work-plugins `code-review` skill](https://github.com/anthropics/knowledge-work-plugins/blob/main/engineering/skills/code-review/SKILL.md).

> Read [PROVIDERS.md](../../PROVIDERS.md) to resolve needed providers.

## Usage

```
/code-review <PR URL or file path>
```

Review the provided code changes at the provided argument. If no specific file or URL is provided, ask what to review.

## How It Works

- STANDALONE (always works):
    - Paste a diff, PR URL or point to files.
    - Security audit (OWASP top 10, injection, auth).
    - Performance review (N+1, memory leaks, complexity).
    - Correctness (edge cases, error handling, race conditions).
    - Style (naming, structure, readability).
    - Standards (documented repo conventions + Fowler code-smell baseline).
    - Specification (conformance against local spec files or provided requirements).
    - Actionable suggestions with code examples.

- SUPERCHARGED (when you connect your providers):
    - Source control: Pull PR diff, commits and PR description automatically.
    - Project tracker: Fetch originating tickets to verify specification conformance and link findings.
    - Knowledge base: Check against team coding standards, ADRs and product specs/PRDs.
    - Design: Verify UI changes against linked design specs.

## Review Categories

### Security

- SQL injection, XSS, CSRF.
- Authentication and authorization flaws.
- Secrets or credentials in code.
- Insecure deserialization.
- Path traversal.
- SSRF.

### Performance

- N+1 queries.
- Unnecessary memory allocations.
- Algorithmic complexity (O(n²) in hot paths).
- Missing database indexes.
- Unbounded queries or loops.
- Resource leaks.

### Correctness

- Edge cases (empty input, null, overflow).
- Race conditions and concurrency issues.
- Error handling and propagation.
- Off-by-one errors.
- Type safety.

### Maintainability

- Naming clarity.
- Single responsibility.
- Duplication.
- Test coverage.
- Documentation for non-obvious logic.

### Standards

- **Repo standards first:** Search the repo for documented conventions (e.g. `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `AGENTS.md`, etc.). For every breach, cite the exact file and rule.
- **Fowler code-smell baseline** (_Refactoring_, ch. 3 — applies even when no repo standards are documented):
    - **Mysterious Name:** name doesn't reveal what it does or holds → rename it.
    - **Duplicated Code:** same logic shape appears across multiple hunks or files → extract and share it.
    - **Feature Envy:** method reaches into another object's data more than its own → move it onto the envied object.
    - **Data Clumps:** same fields or params keep travelling together → bundle into one type.
    - **Primitive Obsession:** primitive or string standing in for a domain concept → give it a small domain type.
    - **Repeated Switches:** same `switch`/`if`-cascade on the same type recurs → replace with polymorphism or a shared map.
    - **Shotgun Surgery:** one logical change forces scattered edits across many files → gather what changes together into one module.
    - **Divergent Change:** one file or module is edited for unrelated reasons → split by responsibility.
    - **Speculative Generality:** abstractions, parameters, or hooks added for needs the spec doesn't have → delete and inline until needed.
    - **Message Chains:** long `a.b().c().d()` navigation callers shouldn't depend on → hide behind one method on the first object.
    - **Middle Man:** class or function that mostly delegates onward → call the real target directly.
    - **Refused Bequest:** subclass or implementer ignores/overrides most of what it inherits → use composition instead.
- **Rules of precedence:**
    - Documented repo standards always override the smell baseline (suppress a smell if a repo standard endorses it).
    - Documented-standard breaches can be hard violations. Baseline smells are always labelled judgement calls (e.g., _"possible Feature Envy"_).
    - Skip anything automated tooling/linters already enforce.

### Specification

- **Locate the spec** (in order):
    1. Ticket/issue references in commit messages, branch name or PR description (fetched via **project tracker** or **source control**).
    2. A spec path, ticket or requirements supplied by the user.
    3. Local spec files (e.g. under `docs/`, `specs/` or `.scratch/`) matching the branch or feature or linked docs in the **knowledge base**.
    4. If no spec is found, note _"no spec available"_ and skip this category rather than inventing requirements.
- **Check for:**
    - **Missing or partial requirements** — behavior the spec asked for that is absent or incomplete.
    - **Scope creep** — behavior introduced in the diff that wasn't requested by the spec.
    - **Misimplemented requirements** — requirements that appear implemented but diverge from what the spec describes.
- Quote the relevant spec line or requirement for each finding.

## Severity Levels

| Severity    | Description                                                                                                       |
| ----------- | ----------------------------------------------------------------------------------------------------------------- |
| 🟢 Low      | Minor issues such as style inconsistencies, naming improvements, or small maintainability nits with minimal risk. |
| 🟡 Medium   | Non-blocking bugs, moderate performance inefficiencies, missing edge-case handling, or maintainability concerns.  |
| 🟠 High     | Significant bugs, serious performance bottlenecks, or security weaknesses that should be fixed before merging.    |
| 🔴 Critical | Severe security vulnerabilities, data loss or corruption risks, or breaking bugs that must block merging.         |

## Output

```markdown
# Code Review: [PR title or file]

## Summary

[1-2 sentence overview of the changes and overall quality]

## Found Issues

| #   | File        | Issue         | Category | Severity    |
| --- | ----------- | ------------- | -------- | ----------- |
| 1   | [file:line] | [description] | Security | 🔴 Critical |

## Suggestions

| #   | File        | Suggestion    | Category    |
| --- | ----------- | ------------- | ----------- |
| 1   | [file:line] | [description] | Performance |

## What Looks Good

[Positive observations]

## Verdict

[Approve / Request Changes / Needs Discussion]
```

## With Providers Resolved

If **source control** is available:

- Pull the PR diff, commit messages and PR description automatically from the URL.
- Check CI status and test results.
- Ask the user if they would like you to publish the review as a comment on PR.

If **project tracker** is available:

- Fetch originating tickets/issues referenced in the branch, commits or PR to verify **Specification** conformance (missing requirements, scope creep, misimplementation).
- Link findings to related tickets.

If **knowledge base** is available:

- Check changes against team coding standards, style guides and ADRs for the **Standards** category.
- Fetch product specs, PRDs or RFCs referenced by the ticket or PR for the **Specification** category.

If **design** is available:

- When UI changes reference a design file or frame URL, inspect it to verify visual and behavioral **Specification** conformance.

## Tips

1. **Provide context** — "This is a hot path" or "This handles PII" helps me focus.
2. **Specify concerns** — "Focus on security" narrows the review.
3. **Include tests** — I'll check test coverage and quality too.

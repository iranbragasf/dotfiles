---
name: pr
description: "Use when writing a PR title and body or opening/updating a pull request."
---

> Adapted from [mattpocock/skills `pr` skill](https://github.com/mattpocock/skills/blob/main/skills/engineering/pr/SKILL.md).

> Read [PROVIDERS.md](../../PROVIDERS.md) to resolve needed providers.

## Preparation

- Check git state: stop and ask if on a base branch (`main`, `master`, `develop`) or if there are uncommitted changes the user did not mention. Do not commit or alter code unless asked.
- Determine the target base branch (default branch or Git Flow base such as `develop`, ask if unclear).
- Base the PR title and body on the **whole branch diff** (`<base>...HEAD`), not only the latest commit.
- Extract any ticket keys from the branch name or commits and link them in the body.

## Output

Write the PR title and body using this format:

**Title:** `<concise PR title>`

**Body:**

First, check if the repository defines its own PR template:

- **Template found:** start from the exact template content (if multiple templates exist, pick the one matching the change type or ask):
    - Keep every heading, order and section: do not rename, drop or reorder them.
    - Replace placeholder comments with real content and remove the comments once filled.
    - Fill every field with a concrete value or `N/A`. Do not leave blank labels.
    - Check (`[x]`) only checklist items that are true and verified for this diff, leave anything unverified unchecked.
    - Keep the template's language.
    - Use the visual/diagram and evidence guidance from [Body Sections](#body-sections) below where it fits the template.
- **No template found:** fall back to the default template below, matching the language of the repo's recent commits/PRs.

```markdown
## Summary

[diagram, diff-sketch or tree]

## Evidence

**Before:** [screenshot/output/failing test run]
**After:** [screenshot/output/passing test run]

## Merge Danger

**Door:** [one-way or two-way]

[optional: description]

**Blast Radius:** [one-word description]

[optional: potential ramifications of merge]
```

## Title

- Concise (≤50 chars when possible, hard cap 72), imperative mood, capitalized, no trailing period.
- Describe the _what_ at a glance and avoid vague titles like "fix bug" or "updates".
- Do **not** format as a Conventional Commit (no `type:` or `type(scope):`):
    - Bad: `feat: add device validation to transaction refunds`.
    - Good: `Add device validation to transaction refunds`.
- Match the language of the repo's recent commits/PRs.

## Body Sections

Skip all preambles and keep prose brief.

### Summary

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
    const skillName = command.slice(1);
    return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Evidence

Concrete evidence that the change works. Show a before and after.

Screenshots are S-tier - when the environment is set up for it and the change is visual.

Execution-based evidence is A-tier. Test results, console output. Show the exact test that now fails and passes, using pseudocode.

### Merge Danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.

## Guardrails (always apply):

- Never include secrets, tokens or `.env` values.
- Never invent evidence — if nothing was run or captured, say so (e.g. `"Not run yet"`) instead of implying it passed.

## With Providers Resolved

If **source control** is available:

- Check whether a PR already exists for the current branch:
    - If a PR already exists, inform the user and ask if they want to edit the existing PR or open a brand new one.
    - Otherwise, ask the user if they want to open the PR.
- If the user opts to open (or edit) the PR, push the branch if needed, create or update the PR with the generated title and body and reply with the PR URL.
- Open as draft if the user asks or the work is incomplete.
- Only add reviewers, assignees or labels if requested.

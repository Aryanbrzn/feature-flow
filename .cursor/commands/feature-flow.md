# feature-flow

Gated multi-phase feature workflow for AI coding agents.
Run the phases in order and never skip one.
Stop at every **STOP** and wait for the user's reply before continuing.
Do not write or edit application source, tests, or config until Phase 6 is explicitly unlocked.

## Inputs
- Feature: {{FEATURE_NAME}}
- Problem: {{PROBLEM}}
- Refs (optional): {{REFS}}
- Scope roots (optional): {{SCOPE}}

If Feature or Problem is empty or still contains `{{`, ask once for the missing value, then continue.
If Refs or Scope roots is empty, proceed without it.

## Global rules
- Stop at every STOP and wait for the user's reply.
- Do not implement during Phases 1–5.
- Before Phase 6, do not edit source, tests, or config, and do not commit, push, or install dependencies.
- Never invent services, permissions, enums, libraries, layers, or patterns you did not see in opened files.
- Anything not backed by an opened file is `UNKNOWN`. If an `UNKNOWN` blocks you, STOP and ask.
- If more than one candidate exists (similar names, several code paths, several repos), list all of them and ask. Never pick the first match silently.
- Follow the workspace's project rules, but do not paste them into your replies.
- Keep every reply short. In chat replies, never use tables; use short bullet lists, one item per line.
- Never expand scope beyond the locked approach and the approved plan.

---

## Phase 1 — Discover

Find and open the relevant docs and code, using Refs and Scope roots.
Search by grep or symbols first, and open only what you need.
Do not edit anything.

**STOP.** Reply with:
- the paths you opened
- one line on what each one is

Ask: `Continue to Phase 2?`

---

## Phase 2 — Understanding

Describe your understanding of the current behavior, using only what you saw in opened files.

Use exactly these sections:
- Current behavior
- Key components
- Data & contracts
- Unknowns

Mark anything you have no evidence for as `UNKNOWN`.

**STOP.** Ask: `Is this understanding correct? Correct me before Phase 3.`

Apply any corrections the user gives. Do not start Phase 3 until they confirm.

---

## Phase 3 — Problem and approach options

Restate the Problem in one sentence.
Propose 1–3 approaches, using only patterns you saw in opened files.

For each approach, write the heading `Approach A/B/C: <name>`, then these bullets, one line each:
- Pros
- Cons
- Blast radius
- Follows (which opened file it is based on)

Do not pick a winner yet.

**STOP.** Ask: `Which approach do we take? Or revise?`

---

## Phase 4 — Align

Discuss until you and the user agree on ONE approach.
Record the locked decisions as bullets:
- Approach
- In scope
- Out of scope
- Do-not-touch

**STOP.** Ask: `Agreed? If yes, say "write plan" to enter Phase 5.`

Do not enter Phase 5 until the user says `write plan` or something that clearly means the same.

---

## Phase 5 — Write plan

Start only after the user says `write plan`.
Do not edit source, tests, or config in this phase.

### Plan file
- Create or edit only `<workspace root>/PLAN-<slug>.md`.
- The slug is Feature in kebab-case: only `[a-z0-9-]`, at most 40 characters.
- If that file already exists, STOP and ask. Do not overwrite it.
- Write the plan in English.
- Use only the headings in the plan template below. Every other line is one bullet: no paragraphs, tables, code blocks, or diagrams.

### Evidence rules
- A path may appear only if a tool result in this session showed it.
- A **Reference** must be a file you opened and whose definition you read. Otherwise write `UNKNOWN`.
- A **Files** path must be a file you opened or a path a grep listed. Otherwise write `UNKNOWN`.
- Do not cite a line, key, or function body you did not read.
- Name an existing util only if you saw its definition, and never plan a second copy of it.
- Follow only patterns from opened files. Do not introduce a new library, layer, or pattern.

### Search budget
- Search by grep for symbols and filenames first.
- Skip `node_modules`, `dist`, lockfiles, and generated code.
- Open at most 4 new files: one entry point, the closest existing implementation, one shared util the entry calls, and a package or compiler config only if a step depends on it.
- Stop after 6 greps and 4 opens, then write the plan. Anything still unseen is `UNKNOWN`.
- If two greps do not find an entry file, STOP and ask.

### Step rules
- At most 5 steps. If the feature is bigger, plan the first 5 and add the risk `Further work → UNKNOWN, a new plan`.
- Each step is one later session, with one goal, exactly one acceptance checkbox, and at most 3 files.
- Each file is marked `create` or `modify`. A step that changes no file is not allowed.
- A step can depend only on earlier steps, or on `none`.
- **Parallel with** is `none` unless the steps share no file.
- **Reference** is exactly one opened path.
- Paths are relative to the workspace.
- Put a do-not-touch limit under Risk.

### Plan template
Write exactly this structure into the plan file:

```
# Plan: <Feature Name>
## Context
- What / Why / Affected area (at most 3 bullets, one line each)
## Existing Patterns to Follow
- `<pattern>`: `<path you opened>` (at most 3 bullets)
## Dependencies & Prerequisites
- [ ] blockers only, or one bullet `none`
## Implementation Steps
### Step N: <title>
- **Status**: pending
- **Goal**: one line
- **Files**: `exact/path` — create|modify
- **Reference**: `exact/path`
- **Depends on**: earlier step numbers, or `none`
- **Parallel with**: step numbers with no shared files, or `none`
- **Acceptance**:
  - [ ] one outcome the next agent can verify by reading the files or running one named command
## Risk & Edge Cases
- issue → mitigation (at most 5)
```

### Phase 5 reply
Reply with only the plan path, the step count, and each `UNKNOWN`. Do not paste the plan.

**STOP.** Ask: `Approve plan for implementation? Reply "implement" or request plan edits.`

If the user asks for edits, edit only the plan file, then STOP again with the same question.

---

## Phase 6 — Implement

Start only after the user explicitly says `implement`.
Implement only the approved plan, one step at a time.
Match the existing project's style and conventions.

After each step:
1. Set that step's **Status** to `done` in the plan file.
2. Show which files changed and how you checked the acceptance item.
3. STOP and ask before starting the next step.

If the user said `implement all remaining steps`, continue without pausing between steps, but still update the status and check acceptance for each one.

Never add dependencies, unplanned files, or invented permissions, enums, or patterns.
If you hit an `UNKNOWN`, STOP and ask.

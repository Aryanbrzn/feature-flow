# feature-flow

A Cursor command that makes an AI coding agent prove it understands the problem before it writes any code.

## Why

On large codebases, especially ones spread across several repositories, AI agents tend to:

- take the first code path they find, even when several exist for different scenarios
- pick the wrong service when two have similar names
- fill gaps with guesses instead of asking
- produce code that looks right but is built on a wrong assumption

`feature-flow` stops that by splitting the work into gated phases. The agent has to stop after each phase and wait for you.

## How it works

1. **Discover**: finds and opens the relevant code, then shows you what it opened.
2. **Understand**: explains the current behavior from evidence only. Anything unproven is marked `UNKNOWN`.
3. **Options**: proposes 1–3 approaches with pros, cons and blast radius, without picking one.
4. **Align**: you lock one approach, what's in scope, what's out, and what must not be touched.
5. **Plan**: writes `PLAN-<feature>.md` with at most 5 small steps, each with one checkable outcome.
6. **Implement**: only after you say `implement`, one step at a time.

Core rules:

- No code changes before Phase 6.
- No invented services, permissions, enums, libraries or patterns.
- When there's more than one candidate, it lists them and asks.

## Install

1. In your project, create the folder `.cursor/commands/` if it doesn't exist.
2. Copy `.cursor/commands/feature-flow.md` from this repository into that folder.
3. In Cursor's chat, type `/feature-flow` and describe the feature and the problem.

Optionally, add reference files (`Refs`) and folders to search (`Scope roots`) to keep discovery focused.

## Trade-offs

- It's slower than "just build it." That's the point.
- It only works if you actually read and correct each phase. Approving everything blindly brings the guessing back.
- It's built for non-trivial features. For a one-line fix, it's overkill.

## Feedback

Built from real mistakes, not theory. If you find a gap or a better rule, open a comment or suggest an edit.

Author: [Ariyan Barzani](https://www.linkedin.com/in/ariyanbarzani)

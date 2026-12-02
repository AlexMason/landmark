---
issue: <n>
title: <title>
type: <feature | fix | chore | docs>
branch: <type>/<n>-<slug>
status: draft
created: <YYYY-MM-DD>
mode: <interactive | automated>
manual_review: <local | deployed | none>
workspace: <worktree | in-place>   # chosen when landmark-plan creates the branch
plan_review: <on | off>          # from the plan_review setting, or the user's answer when it is ask or empty
pr: ""
---

# <title>

Issue: #<n>

## Goal

One paragraph. What will be true when this is done that is not true now.

## Non-goals

What this unit of work deliberately does not do. Anything a reviewer might reasonably expect that is out of scope.

## Context

What the research pass found: relevant files, existing patterns to follow, constraints, prior art in the codebase. Link paths, not prose.

## Decisions

Each decision made during the interview, with the alternative rejected and why. These are the things that must not be re-litigated during implementation.

| # | Decision | Alternative considered | Reason |
| - | -------- | ---------------------- | ------ |
| 1 |          |                        |        |

## Design

How it will work. Data shapes, interfaces, control flow, error handling. Diagrams welcome. Detailed enough that implementation is transcription, not invention.

## Testing

What will be tested, at what level (unit / integration / end-to-end), and how. Include manual test steps if `dev_environment` applies.

## Steps

One checkbox per committable unit. Each step should leave the branch in a working state. Ordered so that tests exist before or alongside the code they test.

- [ ] 1. 
- [ ] 2. 
- [ ] 3. 

## Risks & open questions

Empty when the plan is approved, or each item is explicitly marked *accepted*.

## Plan review

Filled in by the plan review when `plan_review: on`, before approval. Review mode, then each finding with its lenses and severity, and how it was handled: applied to the plan, asked (with the user's answer: amended or kept), or dismissed and why. Each run ends with `Outcome: <n> applied, <n> asked (<n> amended, <n> kept), <n> dismissed`; a re-run gets its own `### Run <k> (<date>)` subsection.

## Implementation notes

Filled in during implementation. Deviations from the plan and why: each agreed with the user before proceeding, or, in automated mode, a minor deviation (no Decision, scope, designed interface, dependency, or step changed) recorded here with its date and reported at the hand-over.

## Review

Filled in during review. Reconciled findings, what was fixed, what became an issue, what was dismissed and why.

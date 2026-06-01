---
name: plan-completion-auditor
description: Audit and continue Codex plan-mode work by checking each plan item against implementation evidence such as git diff, changed files, tests, logs, and runtime behavior. Use when a user asks Codex to verify whether a plan was completed, continue unfinished plan items, inspect completed items for correctness, reconcile plan status with code changes, or keep iterating after plan mode until all planned work is genuinely done.
---

# Plan Completion Auditor

IRON LAW: Treat "it works" as the starting point, not the finish line. If an implementation is functionally correct but obviously subpar for the repo and the task scope, do not mark it complete. Reopen the item, improve the code, or explicitly report the remaining quality gap.

## Overview

Use this skill to turn a plan into an evidence-backed completion audit. Treat checked-off items as claims to verify, not facts; inspect the diff and behavior, fix gaps, and repeat until the plan is complete or a real blocker is identified.

## Core Workflow

1. Recover the plan and intended outcome.
   - Read the active plan, recent user messages, and any stated acceptance criteria.
   - If no explicit plan is visible, reconstruct a short checklist from the user's request and the current diff before auditing.
   - Preserve the user's latest instruction as the source of truth when older plan items conflict with it.

2. Gather implementation evidence.
   - Inspect `git status --short` and the relevant diff (`git diff`, staged diff if applicable, and targeted file reads).
   - Search the codebase for affected symbols, routes, config keys, tests, and call sites.
   - Review test output, build logs, browser/runtime behavior, or generated artifacts when they are relevant to the plan.
   - Do not infer completion from file presence alone; tie each item to concrete code or behavior.

3. Audit each plan item individually.
   - Mark an item complete only when the diff and behavior satisfy the stated requirement.
   - Mark an item incomplete when implementation is missing, partial, untested where verification is necessary, or contradicted by the code.
   - Mark an item suspect when code exists but may be wrong; inspect surrounding contracts before deciding.
   - Check completed items for correctness, regressions, consistency with project patterns, and missing tests.
   - Ask: "Would I accept this as-is in a teammate's PR, without immediately requesting cleanup or follow-up fixes?" If not, do not mark it complete yet.
   - Treat "works but obviously subpar" as incomplete or suspect when the code is brittle, overly special-cased, poorly integrated, needlessly duplicated, weakly named, under-tested for the risk, or clearly bypasses an existing reusable abstraction.
   - Prefer the right integration point over the easiest patch point when the cleaner fix is still reasonably within scope.

4. Continue unfinished work.
   - Implement missing or incorrect pieces immediately when the request is actionable.
   - Keep edits scoped to the plan and the user's latest request.
   - Update the plan incrementally as items move from incomplete to in progress to complete.
   - If a gap requires user input that cannot be reasonably inferred, ask the smallest possible question and explain the blocker.

5. Verify after fixes.
   - Run the narrowest meaningful tests or checks first, then broader checks if the change touches shared behavior.
   - For frontend or visual work, inspect the app in a browser when a local target is known or obvious.
   - Re-run the audit loop after fixes; do not stop after the first patch if plan items remain unverified.

## Quality Gate Questions

Before declaring an item complete, ask:

- Is this implementation aligned with existing project patterns and ownership boundaries?
- Did the change reuse an existing helper, abstraction, or integration point when one was available?
- Does the code solve the real problem cleanly, rather than hiding it behind a narrow workaround?
- Would a reasonable reviewer flag duplication, dead branches, unclear naming, leaky boundaries, or suspicious special cases here?
- Are tests and runtime checks strong enough for the risk of this change?

If any answer points to an obvious quality gap that is still in scope to fix, keep the item open.

## Scope Discipline

- Do not gold-plate, redesign unrelated areas, or demand speculative architecture work.
- Do not use "avoid over-engineering" as an excuse to accept brittle or low-quality code.
- When in doubt, prefer the smallest change that is both correct and maintainable.

6. Report the result.
   - Summarize which plan items are complete, which were fixed during the audit, and any residual risk.
   - Mention exact tests/checks run and whether they passed.
   - If something remains incomplete, state why and what is needed next.

## Evidence Checklist

- Diff proves the intended files, symbols, and behavior changed.
- Call sites, imports, routing, configuration, and persistence paths are wired correctly.
- Existing patterns and ownership boundaries are respected.
- The implementation quality is acceptable for the repository, not merely functional.
- Edge cases implied by the plan are handled.
- Tests or runtime checks cover the changed behavior at an appropriate level.
- Completed items do not introduce obvious regressions, dead code, duplicated logic, or inconsistent UI states.

## Anti-Patterns

- Treating passing tests or a visible UI change as sufficient proof of completion when the code still looks obviously fragile or low-quality.
- Accepting Claude's first working patch even though the repo already contains a cleaner abstraction or established pattern to reuse.
- Leaving behind duplication, dead code, TODO-style placeholders, or workaround branches without explicitly justifying them.
- Marking an item complete because improving the code would be mildly inconvenient, even though the fix is still within the task's scope.
- Escalating into unrelated refactors to avoid making a clear quality judgment on the changed code.

## Useful Commands

Prefer fast, targeted commands and parallelize independent reads when possible:

- `git status --short`
- `git diff -- <paths>`
- `git diff --staged -- <paths>`
- `rg "<symbol-or-text>"`
- project-specific test, lint, typecheck, build, or browser verification commands

## Completion Standard

The audit is done only when every plan item is either verified complete, explicitly superseded by the user's newer instruction, or blocked by a concrete condition that has been communicated. A checked box without supporting evidence is not enough, and "works for this case" is not enough when the implementation still has an obvious in-scope quality problem.

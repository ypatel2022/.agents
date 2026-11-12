---
name: clean-up-codebase
description: Review and simplify an existing codebase while preserving behavior, APIs, and performance. Use for a thorough codebase cleanup or maintainability refactor, coordinating principal engineering, architecture review, and clear writing through a dedicated branch and PR.
---

# Clean up codebase

## Coordinate the existing skills

Before reviewing the target codebase, load and apply these installed skills:

- [principal-software-engineer](../principal-software-engineer/SKILL.md): implementation judgment, invariants, risk assessment, and validation throughout the cleanup.
- [principal-software-architect](../principal-software-architect/SKILL.md): architecture and dependency analysis during discovery, findings, planning, and final review. Resolve architectural decisions before handing implementation back to the engineering workflow.
- [no-ai-slop](../no-ai-slop/SKILL.md): clear findings, comments, documentation, and PR prose for maintainers. The codebase and generated review text supply the material; do not ask for an unrelated writing draft. Do not apply prose word bans to identifiers, public strings, or executable code.

Resolve these links relative to this skill's directory, not the target repository's working directory. Use the host's skill-loading mechanism when available; otherwise read each linked `SKILL.md` and resolve its references relative to its own directory. Slash-command names are skill invocations, not shell commands. If a required skill cannot be found, report which dependency is missing before proceeding; do not claim to have applied it.

This workflow determines the task scope and phase order. Apply the supporting skills within it: architecture review leads into the explicitly requested implementation, and prose editing supports the cleanup. Supporting skills must not turn this into an architecture migration, a separate writing assignment, or speculative future-proofing. Combine their findings into one plan and review; use only architecture baselines relevant to concrete findings. Recording deferred findings in the review and PR satisfies the engineering skill's debt-tracking requirement for this workflow; do not interrupt the cleanup with issue-tracking prompts or create separate issues unless requested. Judge code smells by evidence of unnecessary complexity or maintenance cost, not presumed authorship.

## Execution boundaries

- Inspect the target repository's instructions, Git status, current branch, and base branch before editing. Create a new dedicated cleanup branch before making changes. Preserve pre-existing user changes; isolate the cleanup in a worktree if needed. Do not reset, stash, commit, or revert unrelated work.
- The findings and refactoring plan are required before implementation, but they are not an extra approval gate. Continue with changes already authorized by the request; clarify only material uncertainty or scope changes.
- Run the relevant existing checks before editing when feasible, recording pre-existing failures so they can be distinguished from regressions.
- Treat logging, errors, validation, serialization, ordering, side effects, and executable examples or docstrings as potentially observable behavior. Establish their contracts before changing them. Do not claim performance preservation from passing functional tests alone; use representative evidence for performance-sensitive changes.
- Commit only the verified cleanup changes, push the dedicated branch, and create a PR against the repository's established base branch. Never push cleanup commits directly to the base branch or merge the PR automatically. If remote access or PR creation is unavailable, retain the local work and report the exact blocker without claiming a PR exists.
- If review finds no justified, verifiable improvement, report the findings and leave the code unchanged; do not manufacture edits or an empty PR.

## Cleanup objective

Perform a thorough codebase review and cleanup, focusing on eliminating unnecessary complexity, improving maintainability, and making the code clean, idiomatic, and easy to understand.

Primary objective: Make this codebase look like it was written and maintained by an experienced software engineer who values simplicity, clarity, consistency, and correctness.

## Non-negotiable constraints

- Preserve all existing behavior, functionality, APIs, and performance characteristics.
- Do not introduce regressions or change business logic.
- Do not overengineer. Prefer straightforward solutions over clever abstractions.
- Do not rewrite code simply for the sake of rewriting it.
- Follow the existing conventions of the project unless there's a compelling reason to improve them.
- Make all changes in a new dedicated branch and PR. Do not modify the main branch.

## Phase 1: Understand the codebase

Before making any changes:

- Explore the project structure, architecture, and major components.
- Understand how the different parts of the system interact.
- Identify the project's established coding conventions, patterns, and design decisions.
- Review existing tests, build systems, linters, and formatting configurations.
- Identify areas where complexity is genuinely necessary versus accidentally introduced.

Do not start refactoring until you have a reasonable understanding of the codebase.

## Phase 2: Identify code quality issues

Systematically review the codebase for:

### Unnecessary complexity

- Overengineered abstractions, wrappers, factories, and indirection.
- Functions or classes that could be substantially simpler.
- Excessive layers of abstraction for straightforward operations.
- Unnecessary configuration, customization, or generalization.
- Redundant state, intermediate variables, and transformations.

### AI-generated code smells

- Excessive defensive programming for impossible or already-guaranteed conditions.
- Redundant validation, error handling, and fallback paths.
- Unnecessary helper functions that obscure otherwise simple logic.
- Verbose, repetitive, or obvious comments and docstrings.
- Unnecessary logging, boilerplate, and scaffolding.
- Excessive fragmentation into tiny functions or files.
- Generic abstractions created for a single use case.
- Inconsistent patterns or styles across similar components.

### Maintainability and readability

- Duplicated logic that would genuinely benefit from consolidation.
- Confusing naming or unnecessarily verbose identifiers.
- Functions with unclear responsibilities.
- Unnecessary coupling between components.
- Dead code, unused imports, and obsolete utilities.
- Non-idiomatic language or framework usage.
- Inconsistent approaches to solving similar problems.

### Architecture

- Unnecessary architectural complexity.
- Abstraction boundaries that make the code harder to follow.
- Design patterns being used without a clear benefit.
- Opportunities to simplify data flow or component interactions.
- Places where the architecture is fighting the language or framework.

Importantly, do not assume every abstraction, guard, comment, or helper is bad. Evaluate whether it actually serves a useful purpose.

## Phase 3: Create a refactoring plan

Before editing code:

- Compile a list of concrete findings, referencing specific files and functions.
- For each finding, explain:
  - What's unnecessarily complicated or problematic.
  - Why the current implementation is suboptimal.
  - What a simpler, cleaner alternative would look like.
  - Whether the change carries any behavioral or regression risk.
- Prioritize findings by impact, confidence, and risk.
- Distinguish genuine improvements from subjective stylistic preferences.
- Avoid low-value churn that makes the diff larger without meaningfully improving the code.

Use this plan to guide the implementation. Do not perform speculative refactors.

## Phase 4: Refactor systematically

Execute the plan, starting with high-confidence, low-risk improvements.

For every change:

- Understand the existing implementation and its invariants.
- Identify the simplest implementation that preserves those invariants.
- Make the smallest reasonable change to achieve that improvement.
- Preserve externally observable behavior, including edge cases and error handling.
- Follow idiomatic patterns for the project's language and framework.
- Remove obsolete code, imports, comments, or abstractions made unnecessary by the change.
- Verify the change before moving to the next area.

Prefer:

- Explicit, readable code over clever or overly generic solutions.
- Fewer moving parts over additional layers of indirection.
- Existing standard library or framework functionality over custom implementations.
- Clear control flow over deeply nested or fragmented logic.
- Small, cohesive abstractions when they genuinely improve readability.

Do not:

- Introduce new frameworks, dependencies, or design patterns without a concrete need.
- Combine unrelated changes into broad rewrites.
- Sacrifice performance for aesthetics.
- Remove meaningful validation, safety checks, or documentation.
- Add excessive comments explaining obvious code.
- Change public interfaces unnecessarily.

## Phase 5: Verify correctness

After refactoring:

- Run the project's existing formatting, linting, type-checking, build, and test commands, where available.
- Add or improve targeted regression tests where existing coverage is insufficient to establish behavioral equivalence.
- Review the full diff for unintended behavioral changes.
- Check for performance regressions in relevant hot paths.
- Ensure no unrelated files, generated artifacts, or accidental formatting changes are included.
- Address failures introduced by the refactor.
- Do not weaken, delete, or modify tests merely to make them pass.

If a proposed cleanup cannot be verified with reasonable confidence, leave the implementation unchanged and document the finding instead.

## Phase 6: Final review and PR

Review the complete diff as if you were reviewing another senior engineer's PR.

Ask:

- Is the code genuinely simpler than before?
- Is every change justified?
- Did we remove unnecessary complexity rather than relocate it?
- Are the abstractions appropriate?
- Is the resulting code consistent and idiomatic?
- Could any change subtly affect correctness or performance?
- Would a maintainer understand this implementation more easily?

Revert changes that don't clearly improve the code.

Create a PR containing:

- A concise summary of the main improvements.
- The reasoning behind significant refactors.
- The validation performed and its results.
- Any remaining issues intentionally left unchanged.

Final guiding principle: The goal is not to minimize lines of code or maximize the number of changes. The goal is to minimize unnecessary complexity while preserving correctness, performance, and maintainability. Good code should be left alone.

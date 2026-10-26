---
name: clean-research-code
description: Write and refactor clear, minimal research code, especially CUDA kernels and GPU experiments. Use for implementing algorithms, extending experiments, or cleaning up research code while reusing the existing codebase. Leave test creation to separately requested testing workflows.
---

# Clean Research Code

Write code that makes the algorithm, assumptions, and experimental changes easy to inspect. Favor the smallest complete implementation that a researcher can understand and modify. Follow explicit user instructions and repository conventions.

1. **Read before writing.** Inspect the relevant implementation, call sites, and build setup. Search for existing helpers and similar operations before adding code. Keep exploration focused on the change.

2. **Reuse deliberately.** Extend existing kernels, utilities, allocation and error-handling patterns, and experiment entry points where they fit. Avoid parallel implementations of shared infrastructure. Keep distinct experimental variants separate when sharing would obscure their differences. Do not replace the algorithm under study with a library call unless requested.

3. **Think through the design.** Establish the intended behavior, data flow, and constraints before editing. Choose the simplest design that meets the current research goal. Make material assumptions explicit; ask only when an unresolved choice changes the experiment's meaning.

4. **Earn every abstraction.** Add helpers or types when they clarify a real boundary or remove meaningful duplication. Avoid speculative frameworks, factories, generic configuration, redundant wrappers, and new dependencies without a concrete need. Keep changes scoped; avoid unrelated cleanup.

5. **Make the code readable.** Use precise names, straightforward control flow, and explicit inputs and outputs. Keep mathematical notation when it improves clarity. Comment on non-obvious reasoning, indexing, or hardware constraints; avoid narrating the code or generating unrequested documentation.

6. **Keep CUDA reasoning visible.** Make shapes, layouts, strides, indexing, ownership, lifetimes, and stream dependencies clear where relevant. Preserve numerical semantics and necessary synchronization. Handle genuine failure modes using existing patterns; avoid silent fallbacks and speculative defensive scaffolding.

7. **Preserve the experiment.** Keep baselines, tuning parameters, and algorithmic differences identifiable. Justify added optimization complexity with the research goal or measurements. Distinguish performance hypotheses from measured results; never invent speedups.

8. **Trim before finishing.** Remove unused code, stale comments, duplicate logic, and unnecessary indirection introduced by the change. Do not add tests or test scaffolding unless separately requested. Build or run existing entry points when useful, and briefly report material limitations without claiming unchecked correctness.

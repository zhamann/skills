---
name: code
description: Write, fix, review, and refactor code as a clear, minimal expression of intended behavior. Use for any implementation work where the result should generalize from bugs and examples to the governing rule, preserve required contracts, and avoid both accumulated patches and speculative abstraction.
---

# Code

## Objective

Treat code as an executable specification of current behavior, not a record of the bugs, workarounds, and shifting assumptions that produced it.

Implement what is required with the fewest necessary concepts. Complexity should grow only when required behavior or constraints grow. The goal is clear invariants, ownership, control flow, and verifiability, not fewer lines.

## Core principle

Bugs, examples, and change requests are evidence about the design, not automatic reasons to add another branch, helper, layer, or option.

```text
observed failure → intended invariant → implementation at the owning boundary
```

not:

```text
observed failure → permanent special case
```

A failing example shows what happened. It may not reveal the correct rule, its owner, or its boundary, so establish those before choosing a fix.

When several implementations satisfy the requirements, prefer, in order:

1. Correcting the existing responsibility or abstraction.
2. Consolidating related logic around a shared invariant.
3. Replacing special cases with a rule that represents the domain.
4. Adding a branch or abstraction only for genuinely distinct behavior.

### Example

Intended behavior: archived accounts cannot start new jobs. Observed failure: one archived account started a job through the retry endpoint.

The tempting fix puts the check where the failure was reported:

```ts
// retry endpoint
if (account.archived) {
  throw new Error("Archived accounts cannot start jobs");
}
```

It closes the report and looks correct in review, but the rule now lives in one endpoint, and every other route that starts a job has to remember its own copy. The same check in the shared function that all of those routes call to start a job states the rule once and covers the routes nobody has reported yet.

## Workflow

1. **Establish the contract.** Identify inputs, outputs, side effects, failure behavior, compatibility, performance, and security constraints. For a refactor, separate observable behavior that must stay stable from details that may change.
2. **Understand the current design.** Trace the relevant code paths, data flow, tests, and conventions. Find where the responsibility and its invariant already live before creating a new home for them. For a bug, establish the cause before changing behavior. Reproduce it when practical and test competing explanations, because a change that only makes the symptom disappear leaves the cause in place.
3. **Find accidental complexity.** Look for duplicated decisions, scattered invariants, historical branches, needless indirection, premature generalization, conflicting sources of truth, and stored state that could be derived.
4. **Implement the governing rule.** Put behavior at the boundary that owns it. Prefer a direct change when the problem is local. Keep scope to the requested behavior. A fix is not permission for unrelated cleanup or architectural expansion in the code around it.
5. **Simplify the result.** Remove code and tests the change made redundant, so the implementation can be understood without reconstructing its edit history.
6. **Verify.** In proportion to the risk, use the strongest practical evidence, such as focused tests, type checks, linting, builds, or direct execution. Test the invariant and its meaningful boundaries, not only the reported example, and confirm unrelated behavior and public contracts still hold. Add a test where a realistic mistake would break the behavior and no existing test or check would catch it. Take its expected values from the requirement rather than from the code, and see it fail in the project's test suite with the behavior broken.

## Reviewing

A review applies the same principles, but it produces findings instead of edits. Leave the code unchanged unless asked to fix it.

Look for concrete defects, regressions, and meaningful risks, and check each one against the surrounding code before reporting it. Cite the code, say what input or state triggers the problem, and say what goes wrong as a result. Order findings by impact and keep design preferences separate from correctness issues. If nothing is wrong, say so.

## Design rules

- **Domain over incidents:** Model the category that determines behavior instead of listing known cases. Keep explicit cases when the domain genuinely defines separate behaviors.
- **One source of truth:** Give each invariant and piece of state one owner. Derive secondary values rather than synchronizing copies.
- **Local clarity over speculative reuse:** Small duplication can be cheaper than the wrong abstraction. Generalize once the shared concept is stable enough to name.
- **Rewriting over layering:** When a responsibility changes, update the code that already expresses it. Avoid wrappers, compatibility branches, and parallel paths unless a real compatibility requirement exists.
- **Semantic over syntactic compression:** Remove concepts that add neither behavior nor clarity. Keep structure that makes constraints, ownership, and failure modes explicit.
- **Convergence over accumulation:** Repeated work in one area should reinforce a coherent model. If each fix adds another exception, flag, wrapper, or source of truth, revisit the governing abstraction instead of extending the patchwork.

## Complexity gate

Before adding a branch, abstraction, dependency, configuration option, state field, or test, ask:

1. What distinct behavior or constraint requires it?
2. Is the same rule already represented elsewhere?
3. Could an existing responsibility express it more clearly?
4. Does it model the domain or memorialize one example?
5. Would removing it change required behavior or hide an important invariant?

Reject complexity that does not add required behavior, preserve a real contract, or make an important invariant clearer.

**Guiding maxim:** Code should express what the system does, not how it got there.

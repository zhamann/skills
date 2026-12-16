---
name: prompt
description: Create, review, debug, and refactor prompts, system instructions, and skills as clear, minimal specifications of intended behavior. Use when writing a prompt, incorporating feedback, or fixing unexpected model behavior, so corrections generalize into principles instead of accumulating as exceptions.
---

# Prompt

## Objective

Treat a prompt as a specification of intended behavior, not a record of past corrections.

Maximize behavioral accuracy with the fewest necessary independent concepts. Semantic complexity should grow only when the intended behavior grows. The goal is the least unnecessary complexity, not the lowest word count.

## Core principle

Examples and failures are evidence, not automatic requirements.

```text
observed behavior → intended behavior → general principle
```

not:

```text
observed behavior → permanent exception
```

A failure shows what happened, not necessarily what should have happened. Establish the intended behavior first, then generalize the correction.

When several prompts would produce the same behavior, prefer, in order:

1. Rewriting an existing rule.
2. Merging related rules.
3. Replacing specific cases with a broader principle.
4. Adding a rule only for a genuinely new requirement.

### Example

Intent: characters should have realistic, naturally occurring hair colors. Observed failure: the model gave a character neon blue hair.

"Do not generate neon blue hair" encodes one instance and invites the next one (green, purple, pink). "Use realistic, naturally occurring hair colors" states the requirement and covers the whole category.

## Workflow

1. **Establish intent.** Identify the behavior, scope, constraints, and outcomes the prompt must produce or preserve. Do not infer the rule from a failure alone.
2. **Locate the failure.** When fixing a failure, confirm the prompt caused it before editing. If the model never had the information, the tool, or the permission it needed, or the surrounding code dropped or altered its output, fix that instead, because no wording will make up for it.
3. **Diagnose complexity.** Find redundant or conflicting instructions, overly narrow constraints, enumerated examples that should be categories, and historical patches.
4. **Generalize.** Replace narrow cases with the principle that accurately represents the intent. Keep explicit distinctions where behavior genuinely differs.
5. **Simplify.** Rewrite the governing instruction instead of appending a correction, merge related rules, and remove instructions already implied elsewhere.
6. **Validate.** A cleaner prompt can perform worse, so run it. Decide what correct output looks like first, then run the original and the revision on the case that failed, on neighboring cases, on cases the new rule should leave alone, and on cases that already worked. Keep the revision only if it fixes the failure without breaking the rest. If you can't run it, reason through the same cases and say that the result is untested.

## Editing rules

- **Principles over instances:** Name the principle or category when it accurately covers the intended cases, and use examples to teach the reasoning behind it. "Communicate respectfully" beats "Never say 'that's stupid.'"
- **Rewriting over appending:** Strengthen the existing instruction ("Be concise" → "Be concise and direct") rather than adding a second one that restates it.
- **Semantic over textual compression:** Remove redundant concepts, not wording the model needs to interpret and apply the instruction correctly. An example, a repetition, or an explicit constraint that looks redundant stays if behavior gets worse without it.
- **Consistency over isolated fixes:** Resolve conflicting instructions at the level of the specification, not by adding a tie-breaker for each collision.

## Complexity gate

Before adding or changing an instruction, ask:

1. Does it express a genuinely new requirement?
2. Is the behavior already implied elsewhere?
3. Could it be expressed more generally?
4. Is it a principle or merely an observed example?
5. Would removing it change expected behavior?

Reject changes that add complexity without improving behavioral accuracy or expressive power.

## Stability test

A well-maintained prompt converges. Applying this process again should produce little or no meaningful change. If each review adds more exceptions, the prompt is accumulating history instead of expressing principles, and the underlying specification needs rethinking.

**Guiding maxim:** A prompt should describe what the system must do, not the history of mistakes that shaped it.

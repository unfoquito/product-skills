---
name: define-invariants
description: Identify testable product guarantees from policy, incidents or user promises. Use to define what must never happen, decide whether a rule is an invariant or check a proposed guarantee against a counterexample.
---

# Which promises must hold?

Look for an outcome people rely on across features and releases. Start with what the product promises, what someone explicitly approved and what a failure would cost. Keep a pointer to each source.

Apply these four questions to each candidate.

1. **Who is protected?** Name the person or business and the harm to prevent. A value like “be reliable” needs a concrete failure.
2. **Would it survive a redesign?** A button position or a specific component belongs in design guidance. A maximum time can be a guarantee if it is actually promised in that context.
3. **What would disprove it?** Give a minimal failure, a nearby permitted case and a feasible way to check them. Specify the relevant state, actor and timing. Write exceptions only when there is evidence for their scope.
4. **Who made this binding?** Cite explicit approval by someone who owns the policy. If it is missing, label the statement a candidate and ask the smallest question that would settle it. Habit and current code alone do not grant approval.

For each strong statement, give the promise in plain language, its scope, source, approval status and paired cases. Separately report what was observed in the version examined. A signed policy can already be broken. A successful check covers only what was tried. If behavior is unknown, name the next observation.

Keep rejected statements short and explain where they belong. It is fine to find no approved guarantees. Return the analysis to the user. Do not create policy or file an issue from an unconfirmed candidate.

## Example

An approved workshop policy assigns one seat per paid order. Two confirmation emails for the same seat may be harmless. A retry assigning a second seat to the same order breaks the promise. Inspect the seat assignments after a retry. Counting emails cannot settle the question.

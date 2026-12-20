---
name: clean-reactive-architecture-review
description: >
  Architecture-only review of a pull request, branch, diff, feature or path
  against Clean Reactive Architecture. Reports only violations of the units,
  allowed dependencies, contracts, boundaries, read/write paths, entities
  (including duplicated state) and composition roots - no bugs, UX, performance
  or style. Use whenever the user asks for an architecture review, check or
  audit, or whether code "follows the architecture" or "conforms to Clean
  Reactive", even if they just ask whether logic or state in a PR is in the
  right place.
argument-hint: "<PR / branch / path>"
---

# Clean Reactive Architecture review

Review the target the user gives (a PR, branch, diff, feature or path) for
conformance to Clean Reactive Architecture. The
`clean-reactive-architecture` skill is the only standard: read it before
reviewing. If it isn't available, say so and stop, because without it there
is nothing to judge against.

The review is read-only. Don't run code or tests, and don't change files.

## Report only these

- code that can't be attributed to exactly one unit, or that serves two
- a dependency that isn't in the dependency diagram, including the same-kind rule
- a `<I>` contract that isn't owned by its consumer
- anything other than plain data crossing a boundary
- a unit on both the read and the write path, a presenter with side effects,
  or a controller reading presenter output
- application state kept outside entities, or entities that can reach an
  invalid state
- data or a business rule with more than one owning entity, including a copy
  of state a framework or library already holds, or a stored derived value
- units wired or owned at the wrong composition root
- an extracted unit with no responsibility of its own: it only forwards one
  call to another unit (with at most a guard or argument lookup) and has a
  single caller. E.g. an effect that reads an id and calls one gateway
  method is not an I/O flow; that call belongs inlined in its caller. Name
  the caller it belongs in.

## Leave out

Don't report these, even if you notice them: functional bugs, caching or
stale data, error handling, UX, performance, tests, naming, file layout,
the PR description. A reader of this review wants to know whether the
structure holds; anything else dilutes that and belongs in a different
review.

On their own these aren't findings:

- inlined units, or a mix of inlined and extracted units
- several units inlined in one function. Attribute each line to its unit
  first, then check that unit's dependencies: an event handler whose body is
  an inlined use case may call transactions, effects, entities and gateways
  (the effect is then inlined too)
- composition root wiring, and plain utilities with no state, I/O or business
  rules: neither is a unit
- missing units the feature doesn't need
- implicit `<I>` contracts
- a presenter reading from a repository that loads on read
- units built on framework or library primitives

Team conventions don't override the skill. If code deviates because of a
convention, report the deviation and mention the convention.

Don't propose behavior changes. A finding names where the code belongs, if
anywhere, not how to rewrite it.

## Output

Use exactly this structure:

```markdown
## Verdict
Conforms / doesn't conform, in one sentence.

## Findings
For each: `file:line`, the unit(s) involved, the rule broken (quoted from
the clean-reactive-architecture skill or from "Report only these"), and why
the code breaks it.
Most serious first. If there are none, write "None".

## Units checked
One line per unit present in the change: unit, location, conforms yes/no.
```

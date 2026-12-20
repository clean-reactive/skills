# Clean Reactive Architecture Skills

[Agent skills](https://agentskills.io) that teach coding agents (Claude Code,
Codex, Cursor and others) Clean Reactive Architecture. The skills are
framework- and language-agnostic.

## Skills

- [clean-reactive-architecture](./clean-reactive-architecture/SKILL.md) - the
  units, their responsibilities, allowed dependencies, boundaries, the
  read/write flow, composition roots and inlined units.
- [clean-reactive-architecture-review](./clean-reactive-architecture-review/SKILL.md) -
  an architecture-only review of a PR, branch or path against that skill.
  Reports structural violations only, no bugs, UX or style. Needs
  `clean-reactive-architecture` installed too.

## Development process (TBA)

A feature is built by four pipelines, run in order, and ends with a final review.
In a pipeline, each skill takes the result of the previous one and adds to it.
Every skill relies on `clean-reactive-architecture` for the rules.

| Pipeline | Input | Output |
| --- | --- | --- |
| 1. Specification | BDD story | Story scenarios |
| 2. View | Story scenarios, design | Markup, `presenter<I>`, `controller<I>`, previews |
| 3. Core | Story scenarios, markup, `presenter<I>`, `controller<I>` | Working feature, entities, `gateway<I>` |
| 4. Integration | Story scenarios, entities, `gateway<I>`, API schema | `gateway` connected to the backend, integration tests |
| Final review | The whole feature | Verdict and findings |

The skills of each pipeline, in order:

| Pipeline | Skill | Input | What it does |
| --- | --- | --- | --- |
| 1. Specification | `create-scenarios` | BDD story | Turns the BDD story into scenarios |
| 2. View | `compose-layout` | Design | Turns the design into one big static component, following the top-down methodology |
| 2. View | `create-view-contracts` | Static component, story scenarios | Extracts one `presenter<I>` and one `controller<I>` for the whole layout, wires the `When` and `Then` steps of the story scenarios |
| 2. View | `split-view` | Component, `presenter<I>`, `controller<I>` | Splits the component and its contracts into smaller ones, based on the contracts and the layout |
| 2. View | `create-preview` | Components and their contracts | Previews every state, per user interface and composed |
| 3. Core | `create-entities` | Story scenarios, `presenter<I>`, `controller<I>` | Defines entities, their valid states and where each one lives, adds entity factories for the `Given` steps |
| 3. Core | `implement-presenter` | Entities, `presenter<I>` | Builds the read path |
| 3. Core | `implement-controller` | Entities, entity factories, `controller<I>`, story scenarios | Builds the write path with the use case inlined, declares `gateway<I>`, wires the `Given` steps to a test implementation of it |
| 3. Core | `extract-units` [^1] | Working feature, existing shared units | Replaces inlined code with existing shared units where they fit, extracts and shares the rest where it has a reason, following the bottom-up methodology |
| 4. Integration | `declare-backend-contract` | API schema | Declares the backend's data shapes, endpoints and errors in the app |
| 4. Integration | `implement-gateway` | Backend contract, `gateway<I>`, entities | Maps the backend into `gateway<I>` and entities |
| Final review | `clean-reactive-architecture-review` | The whole feature | Checks the whole feature for architecture fit |

A project can extend a pipeline with the skills it needs. For example, the View
pipeline can get design system, ARIA or animation skills after `compose-layout`.

No API contract has to be negotiated with the backend upfront: View and Core are
built from the scenarios and the design alone. The backend has to supply enough
data to fill the entities; Integration reports anything missing as a gap.

[^1]: Runs once all scenarios pass, and may extract nothing.

### Pipeline review

- A pipeline closes when its gate holds, static checks pass (types, linting,
  dependency rules) and an AI-assisted review has looked at its signals. A signal
  is a place to look at, not a rejection.
- A closed pipeline is open for extension, closed for modification. Modifying it
  reopens it, which is a signal too.
- Any change to the user interface runs the pipelines again from the beginning:
  Specification, View, Core, and Integration if `gateway<I>` changes.
- The final review checks the whole feature for architecture fit and
  generalization drift: duplicated units or logic that can be shared.

| Pipeline | Gate | Basic review signals | Closed for modification | Open for extension |
| --- | --- | --- | --- | --- |
| 1. Specification | Every rule in the story has at least one scenario | Steps mention buttons, endpoints or fields<br>A scenario covers something the story doesn't say | Story scenarios | New scenarios |
| 2. View | The user interface matches the designs, checked on the previews (e.g. Storybook) of the changed components<br>The user interface, including its variants, is complete against the story scenarios | Views bind to anything other than the presenter and controller, or contain logic<br>Contracts contain unused values or backend names<br>A thick `presenter<I>` is left after the split<br>A preview needs a store or network | Markup, `presenter<I>`, `controller<I>` | Composing into other screens, other implementations of `presenter<I>` and `controller<I>` |
| 3. Core | The story scenarios pass end to end through the closed user interface, with entities supplied through `gateway<I>` (feature completeness) | An architecture rule is broken<br>A closed part of an earlier pipeline was modified<br>A driver was added<br>A small feature changed many existing units (modular continuity)<br>`gateway<I>` has methods no use case calls<br>An extracted unit is a one-liner with a single caller | All core units: entities, use cases, selectors, transactions, effects, presenters, controllers, and `gateway<I>` | Other implementations of `gateway<I>` |
| 4. Integration | Integration tests pass for minimal, maximal and failed responses<br>`gateway<I>` and the entities trace to the API schema (e.g. OpenAPI), gaps are reported<br>The story scenarios still pass unchanged | A closed part of an earlier pipeline was modified<br>Backend types or raw errors get past the gateway<br>The declared backend contract differs from the schema<br>A cast or an ignored type error in the mapping | `gateway`, the declared backend contract, integration tests | - |
| Final review | All pipelines are closed<br>All scenarios and integration tests pass | An architecture rule is broken anywhere in the feature<br>A pipeline was reopened<br>Duplicated units<br>Duplicated logic that can be shared | - | - |

### Approval points

The developer decides which of these to approve by hand:

| Pipeline | After | What to approve/review | Why |
| --- | --- | --- | --- |
| 1. Specification | `create-scenarios` | Scenarios | Everything else is measured against them |
| 2. View | The whole pipeline | Previews against the design (visual review) | Tests don't show how it looks |
| 3. Core | `create-entities` | Entities and their composition roots | The costliest mistake that tests don't show |
| 4. Integration | `implement-gateway` | Mapping of backend data to entities | Swapped fields of the same type pass the type checks |

Besides these, the process stops for a human only when it's stuck.

## Software factory (TBA)

The factory runs the development process with agents. One skill, `build-feature`,
runs the pipelines in order. It starts a worker agent for each pipeline and a
separate reviewer agent before the pipeline closes, and waits at the approval
points the developer has chosen. Every agent relies on
`clean-reactive-architecture`.

```mermaid
graph TD
S["Story, design"] --> SC["1. Specification: scenarios"]
SC --> A1{{"Approve/review point (optional)"}}
A1 --> V["2. View"]
V --> A2{{"Approve/review point (optional)"}}
A2 --> E["3. Core: entities and their composition roots"]
E --> A3{{"Approve/review point (optional)"}}
A3 --> C["3. Core: presenter, controller, extraction"]
C --> I["4. Integration"]
API["API schema"] --> I
I --> A4{{"Approve/review point (optional)"}}
A4 --> F["Final review"]

classDef approval stroke-width:3px,stroke-dasharray:5 3
class A1,A2,A3,A4 approval
```

Agents don't share conversations: each one gets only the input of its pipeline
and hands over the output.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add clean-reactive/skills
```

Add `-g` to install for your user instead of the current project, or
`--skill clean-reactive-architecture` to pick a single skill.

Or copy a skill folder by hand into your agent's skills directory, for
example `.claude/skills/` in a project or `~/.claude/skills/` for Claude Code.

## See also

- [Documentation](https://github.com/clean-reactive/documentation) - the
  architecture, its reasoning and the development methodology.

## License

[MIT](./LICENSE)

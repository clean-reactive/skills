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

## Development process

The planned skills for building a feature, stage by stage. Only
`clean-reactive-architecture` exists so far; the others are not written yet.

| Stage | Skill | What it does |
| --- | --- | --- |
| All | `clean-reactive-architecture` | Holds the rules every other skill relies on |
| 1. Upfront | `create-scenarios` | Turns the BDD story into scenarios |
| 2. View | `compose-layout` [^1] | Turns the design into one big static component, following the top-down methodology |
| 2. View | `create-view-contracts` | Extracts one `presenter<I>` and one `controller<I>` for the whole layout, wires the `When` and `Then` steps of the story scenarios |
| 2. View | `split-view` | Splits the component and its contracts into smaller ones, based on the contracts and the layout |
| 2. View | `create-preview` | Previews every state, per user interface and composed |
| 3. Core | `create-entities` | Defines entities, their valid states and where each one lives, wires the `Given` steps |
| 3. Core | `implement-presenter` | Builds the read path |
| 3. Core | `implement-controller` | Builds the write path with the use case inlined, declares `gateway<I>` |
| 3. Core | `extract-units` [^2] | Replaces inlined code with existing shared units where they fit, extracts and shares the rest where it has a reason, following the bottom-up methodology |
| 4. Integration | `declare-backend-contract` | Declares the backend's data shapes, endpoints and errors in the app |
| 4. Integration | `implement-gateway` | Maps the backend into `gateway<I>` and entities |

[^1]: May be a set of progressive enhancement skills (design system components,
    spacing, accessibility and so on), each receiving the previous agent's work.
[^2]: Runs once all scenarios pass, and may extract nothing. Integration doesn't
    have to wait for it.

### Stage review

Work is accepted by stage. A stage closes when its gate holds, static checks pass
(types, linting, dependency rules) and an AI-assisted review of its signals has
been done. A signal isn't a rejection by itself: it marks a place the reviewer
has to look at and decide.

Once all stages are closed, a final review covers the whole feature: whether it
matches the architecture, and whether it causes generalization drift -
duplicated units or logic that can be shared.

Closing follows the open-closed principle: the parts the next stages build on
are closed for modification and stay open for extension. If a later stage needs
a closed part modified, the change goes back to the stage that owns it, and that
stage is reviewed again. A reopened stage is itself a review signal.

| Stage | Gate | Basic review signals | Closed for modification | Open for extension |
| --- | --- | --- | --- | --- |
| 1. Upfront | Every rule in the story has at least one scenario | Steps mention buttons, endpoints or fields<br>A scenario covers something the story doesn't say | Story scenarios | New scenarios |
| 2. View | The user interface matches the designs, checked on the previews (e.g. Storybook) of the changed components<br>The user interface, including its variants, is complete against the user stories | Views bind to anything other than the presenter and controller, or contain logic<br>Contracts contain unused values or backend names<br>A thick `presenter<I>` is left after the split<br>A preview needs a store or network | Markup, `presenter<I>`, `controller<I>` | Composing into other screens, other implementations of `presenter<I>` and `controller<I>` |
| 3. Core | The story scenarios pass end to end through the closed user interface, with entities supplied through `gateway<I>` (feature completeness) | An architecture rule is broken<br>A closed part of an earlier stage was modified<br>A driver was added<br>A small feature changed many existing units (modular continuity)<br>`gateway<I>` has methods no use case calls<br>An extracted unit is a one-liner with a single caller | Entities, `gateway<I>` | Other implementations of `gateway<I>`, new presenters and use cases on the same entities |
| 4. Integration | Integration tests pass for minimal, maximal and failed responses<br>`gateway<I>` and the entities trace to the API schema (e.g. OpenAPI), gaps are reported<br>The story scenarios still pass unchanged | A closed part of an earlier stage was modified<br>Backend types or raw errors get past the gateway<br>The declared backend contract differs from the schema<br>A cast or an ignored type error in the mapping | - | - |
| Final review | All stages are closed<br>All scenarios and integration tests pass | An architecture rule is broken anywhere in the feature<br>A stage was reopened<br>Duplicated units<br>Duplicated logic that can be shared | - | - |

### Human decisions

Two things need a human, because a mistake in them passes every other check:

1. **Scenarios** - everything else is measured against them. Approved before the
   view stage starts.
2. **Entities and their placement** - the costliest mistake that tests don't
   show. Approved right after `create-entities`, before the presenter and the
   controller are built.

Besides these, the process stops for a human only when it's stuck.

## Process automation

Planned, not written yet. One skill, `build-feature`, leads a feature through the
stages. It starts a worker agent for each stage and a separate reviewer agent
before the stage closes, and asks the human to approve the scenarios and the
entities. Every agent relies on `clean-reactive-architecture`.

```mermaid
graph TD
S["Story, design"] --> SC["1. Upfront: scenarios"]
SC --> H1{{"Human approves scenarios"}}
H1 --> V["2. View"]
V --> E["3. Core: entities and their placement"]
E --> H2{{"Human approves entities"}}
H2 --> C["3. Core: presenter, controller, extraction"]
C --> I["4. Integration"]
A["API schema"] --> I
I --> F["Final review"]
```

Agents don't share conversations, only results. Each worker builds on what the
earlier stages closed:

| Worker | Receives | Skills, in order | Hands over |
| --- | --- | --- | --- |
| Upfront | Story | `create-scenarios` | Story scenarios |
| View | Story scenarios, design | `compose-layout`, `create-view-contracts`, `split-view`, `create-preview` | Markup, `presenter<I>`, `controller<I>`, previews |
| Core | Story scenarios, view | `create-entities`, `implement-presenter`, `implement-controller`, `extract-units` | Working feature, entities, `gateway<I>` |
| Integration | Entities, `gateway<I>`, API schema | `declare-backend-contract`, `implement-gateway` | Gateway connected to the backend |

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

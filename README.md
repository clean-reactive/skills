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
| 2. View | `create-view-contracts` | Extracts one `presenter<I>` and one `controller<I>` for the whole layout, writes the view scenarios (UI completeness), wires the `When` and `Then` steps of the story scenarios |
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

Work is accepted by stage. A stage closes when its gate holds, static type checks
pass and an AI-assisted review of its signals has been done. A signal isn't a
rejection by itself: it marks a place the reviewer has to look at and decide.

Once all stages are closed, a final review covers the whole feature: whether it
matches the architecture, and whether it causes generalization drift -
duplicated units or logic that can be shared.

Closing follows the open-closed principle: the parts the next stages build on
are closed for modification and stay open for extension. If a later stage needs
a closed part modified, the change goes back to the stage that owns it, and that
stage is reviewed again. A reopened stage is itself a review signal.

| Stage | Gate | Review signals | Closed for modification | Open for extension |
| --- | --- | --- | --- | --- |
| 1. Upfront | Every rule in the story has at least one scenario | Steps mention buttons, endpoints or fields<br>A scenario covers something the story doesn't say | Story scenarios | New scenarios |
| 2. View | The user interface matches the designs, checked on the previews (e.g. Storybook) of the changed components<br>The user interface, including its variants, is complete against the user stories<br>The stage's scenarios pass (UI completeness, run as component tests) | Views bind to anything other than the presenter and controller, or contain logic<br>Contracts contain unused values or backend names<br>A thick `presenter<I>` is left after the split<br>A preview needs a store or network | Markup, `presenter<I>`, `controller<I>`, view scenarios | Composing into other screens, other implementations of `presenter<I>` and `controller<I>` |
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

Planned, not written yet. One skill, `build-feature`, runs the development
process from the story to the final review. It does no stage work itself: it
starts agents, runs the gates, closes stages and stops for human decisions.

### Roles

| Role | What it is | Responsibility |
| --- | --- | --- |
| Orchestrator | The `build-feature` skill in the main session, where the human is | Order of the stages, gates, closing and reopening, human decisions |
| Worker | An agent started fresh for each stage | Does the stage with the stage's skills |
| Reviewer | A separate read-only agent, never the worker | Checks the review signals, reports what it finds |
| Gate | Project commands, no AI | Scenarios, integration tests, static type checks |
| Human | - | Approves scenarios and entities, decides what the orchestrator can't |

A gate point that no command can check, such as matching the designs, goes to
the reviewer.

### Flow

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
F --> D["Done"]
```

The API schema enters at the integration stage. The earlier stages neither need
it nor see it, so it can't shape the core.

### Stage loop

Every stage runs the same loop:

1. **Start.** The orchestrator starts a worker with the stage's skills,
   `clean-reactive-architecture`, the closed parts of the earlier stages and the
   project's conventions. It doesn't pass on earlier conversations: a worker that
   needs more than the closed parts has found an incomplete contract.
2. **Work.** The worker runs the stage's skills in order.
3. **Gate.** The orchestrator runs the gate commands itself and doesn't rely on
   the worker's report. If one fails, the output goes back to the worker.
4. **Review.** The reviewer gets the changes, the stage's signals and the
   architecture skill. For each signal it finds, it gives the location and whether
   the code is justified. Unjustified ones go back to the worker.
5. **Close.** The orchestrator records the stage as closed and commits it.

After three failed rounds in a stage the orchestrator stops and asks the human.

### Final review

A reviewer checks the whole feature against the architecture and looks for
generalization drift. A worker fixes duplicates with `extract-units`, then all
gates run again. An architecture violation goes to the stage that owns the code.

### Process record

Each feature has one record file, kept in the project, so an interrupted run
resumes from the last closed stage. For each stage it holds:

- status: open, closed or reopened, with the reason for reopening
- the commit that closed it
- the closed parts and their files
- signals found and how they were decided
- human approvals

### Closed parts

A change to a closed part is a review signal. It raises one question: why did
this stage need to change the work of an earlier one?

For example, a core stage PR for an `OrderItem` component:

| Changed in the core PR | Signal | Why |
| --- | --- | --- |
| Presenter and controller implementations | no | Core's own work |
| Markup | yes | Closed by the view stage |
| `presenter<I>`, `controller<I>` | yes | Closed by the view stage |

The reviewer decides between three answers:

1. **The stage put its work in the wrong place.** The markup now has
   `disabled={presenter.status === "deleting"}` instead of
   `disabled={presenter.isDeleteDisabled}`. The change is undone and the value is
   computed in the presenter.
2. **The earlier stage was incomplete.** The story needs an error message and the
   view has no place for it. The view stage is reopened: the message, its contract
   value, its preview and its view scenario are added, preferably in a PR of their
   own. The stage closes again through its own gate and review, the gates of the
   later stages run again, and core continues.
3. **The change is harmless**, such as a missing test id. It is accepted, with the
   reason in the process record.

Reopened scenarios or entities need a new human approval.

To find these changes, the orchestrator lists the changed files that hold closed
parts. If a file holds other code too, the reviewer looks at the diff to see
which part changed.

### When it stops for a human

- Scenarios are written.
- Entities and their placement are defined.
- A stage failed three rounds.
- The story or design leaves something open, such as a state without a design.
- The backend can't provide something the core needs.

### What the project provides

- commands for each gate
- a way for tests to answer `gateway<I>` with entities
- framework, design system and naming conventions
- a place for the process record

If one of these is missing, the orchestrator says so before it starts.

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

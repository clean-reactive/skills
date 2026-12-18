---
name: clean-reactive-architecture
description: >
  Clean Reactive Architecture for reactive (observer pattern) client apps: its
  units (user interface, presenter, controller, use case, selector, transaction,
  effect, entities, gateway, external resource), allowed dependencies,
  boundaries, the read/write flow and composition roots.  Framework- and
  language-agnostic. Use whenever assessing whether a reactive client codebase
  or feature (web, mobile, desktop) is built well: reviewing code or a design,
  auditing a feature, deciding which unit a piece of logic or state belongs to,
  or checking whether a dependency is allowed - even if the user doesn't say
  "architecture".
---

# Clean Reactive Architecture

The architecture is a set of **units**, each with one responsibility, and the
dependencies allowed between them. A dependency that isn't listed isn't allowed.

Units are runtime responsibilities, not files or folders. A unit keeps its
responsibility even when its code is inlined in another function or class.  Map
each unit onto whatever the stack offers (component, hook, class, function,
store, provider) and judge the result by responsibilities and dependencies, not
by naming or folder layout.

## Units

| Unit | Responsibility |
| --- | --- |
| `user interface` | Displays what the presenter prepared; captures user input and passes it to the controller. |
| `presenter` | Converts entity data into the format most convenient for the user interface. |
| `controller` | Converts user interface input into the format most convenient for use cases and entities. |
| `use case` | Orchestrates the flow of data to entities and directs them to apply their rules to reach a user's goal. |
| `selector` | Derives values or aggregates from entities without modifying them. |
| `transaction` | Moves entities from one valid state to another, keeping business rules. |
| `effect` | Manages I/O flows to, from and across gateways (sequential, parallel) and derives data from them. |
| `entities` | Hold business data and the rules that keep it valid. |
| `gateway` | Encapsulates access to an external resource. |
| `external resource` | Anything outside the app with an API: services, databases, storage, devices, libraries. |

`<I>` marks a contract: `presenter<I>`, `controller<I>`, `gateway<I>`. The
consuming unit owns it and the implementation conforms: the user interface
declares `presenter<I>` and `controller<I>`, the use case declares `gateway<I>`.

## Entities

Entities hold two kinds of business data and rules:

- **Enterprise** - would exist even without the application (orders, users,
  prices).
- **Application** - exist only because of this application: persistent,
  observable state with its own validity rules, outliving any single use case
  call. Examples:
  - operation state - `idle` / `loading` / `error`, per operation
  - initialization state - `uninitialized` / `initializing` / `ready`
  - session state - `authenticated` / `refreshing` / `expired`
  - route state - current route, parameters, back stack
  - form state - values, dirty flags, validation, submission lifecycle
  - connectivity state - `online` / `offline` / `metered`
  - selection state - selected items, expansion flags, focus

**State** is the entities' data at a point in time. A **valid state** is one
of a finite set the rules allow - e.g. `idle` carries no error message, and
`error` reaches `loading` only through an explicit retry. Presenters read this
state; use cases transition it.

### Source of truth

Entities are the source of truth (SOT) for the state the app shows and acts
on.

- Each piece of state has exactly one owning entity. Other units read it or
  change it through that entity; none keeps a copy.
- Derived values aren't stored; selectors compute them from the SOT.
- State owned by a framework or library - router (route state), server-cache
  library (fetched data and its operation state), form or toast library - is
  an entity and the SOT. It isn't mirrored into another entity.
- A repository is the SOT for the entities it holds. It may hide caching,
  refresh and invalidation; readers take its value as current.

## Dependencies

Boundaries surround the `user interface`, the `entities`, and the `gateway` +
`external resource`. Only primitives or plain data structures (DTOs, plain
objects) cross a boundary.

```mermaid
graph TD
subgraph B1["Boundary"]
  G["Gateway"]
  ER["External Resource"]
end
subgraph B2["Boundary"]
  UI["User Interface"]
end
subgraph B3["Boundary"]
  E["Entities"]
end
P["Presenter"]
C["Controller"]
PI["Presenter < I >"]
CI["Controller < I >"]
GI["Gateway < I >"]
UC["Use Case"]
SE["Selector"]
TR["Transaction"]
EF["Effect"]

P -. implements .-> PI
C -. implements .-> CI
G -. implements .-> GI

UI -- depends --> PI
UI -- depends --> CI
C -- depends --> UC
P -- depends --> SE
UC -- depends --> SE
UC -- depends --> EF
UC -- depends --> TR
UC -- depends --> E
UC -- depends --> GI
SE -- depends --> E
EF -- depends --> SE
EF -- depends --> E
EF -- depends --> GI
TR -- depends --> SE
TR -- depends --> E
SE -- depends --> SE
TR -- depends --> TR
EF -- depends --> EF
GI -- depends --> E
G -- depends --> ER
```

The same as a list:

```text
user interface -> presenter<I>, controller<I>
presenter      -> selector (or entities)       implements presenter<I>
controller     -> use case                     implements controller<I>
use case       -> selector, effect, transaction, entities, gateway<I>
selector       -> selector, entities
transaction    -> transaction, selector, entities
effect         -> effect, selector, entities, gateway<I>
gateway<I>     -> entities
gateway        -> external resource            implements gateway<I>
```

What follows from it:

- The user interface knows only `presenter<I>` and `controller<I>`.
- The presenter only reads. It has no path to a use case, transaction, effect
  or gateway.
- The controller only hands input to a use case. It has no path to the
  presenter.
- The use case knows `gateway<I>`, never a concrete gateway or external
  resource.
- Selectors never modify entities.
- `gateway<I>` speaks in entity types, so external formats stay inside the
  gateway.

Units of the same kind:

- `selector`, `transaction`, `effect` may depend on others of their kind.
- `use case`, `presenter`, `controller`, `gateway`, `external resource` may
  not. Shared logic moves into a selector, transaction or effect.

## Flow

```text
write: user interface -> controller -> use case -> (effect -> gateway) -> transaction -> entities
read:  entities -> selector -> presenter -> user interface
```

The two paths meet only at the entities. No unit between the user interface and
the entities sits on both, so the flow never crosses or reverses, and no write
decision is ever made from data prepared for display.

## Composition root

A composition root assembles units and wires them along the allowed
dependencies. It applies recursively:

```text
main                 bootstrap composition root
└── App              component composition root
    └── Orders       component composition root
        └── Order    component composition root
```

- **Bootstrap root** assembles app-wide dependencies, connects the app to the
  host lifecycle and activates the root component(s).
- **Component root** wires that component's units, including its user
  interface. Units are created locally or supplied as dependencies.
- A component declares the inputs and dependencies it needs; a parent or a
  test harness activates it by supplying them.
- Composition is a responsibility, not a unit. Passing supplied presenter
  values and controller callbacks to a user interface is composition too.
- Units several components share are owned higher up

## Inlined units

A unit doesn't need its own file, function or class. Its code may be inlined
in another unit or in a composition root, e.g. one component that holds every
unit of a feature:

```text
OrdersScreen                                         composition root
  rows        = selectOrders(state).map(toRow)       presenter
  onDelete    = (event) => deleteOrder(event.id)     controller
  deleteOrder = (id) => removeOrder(id) then update  use case
  removeOrder = (id) => http.delete(`/orders/${id}`) gateway
  render rows, call onDelete on click                user interface
```

- An inlined unit is still that unit: its responsibility and its allowed
  dependencies stay the same. An inline event handler is a controller, so it
  still may not read presenter values.
- One function may hold several inlined units; each line still belongs to one
  unit and follows that unit's dependencies. An event handler that has no
  input to convert is a pass-through controller around an inlined use case:
  its calls to transactions, effects and entities are use case dependencies.
- `<I>` contracts may stay implicit: the shape of the values and callbacks the
  user interface uses is `presenter<I>` and `controller<I>`.

## Related shapes

- **ViewModel** - the plain value a presenter property returns: no behavior,
  lifecycle or identity. Each presenter property returns its own ViewModel,
  primitive (`userName: string`) or structured (`books: BookItem[]`).
- **Repository** - not a unit but a composite of `gateway` + `entities`: one
  implementation that satisfies `gateway<I>` and holds the entities it serves.
  It may carry the `gateway<I>` declaration, but the contract is defined by
  its consumer, never by the repository.
- **Driver** - anything that exercises the core through a controller, observes
  it through a presenter, or both: the user interface, a test harness, a
  notification, a deep link, a socket listener. Each driver has its own
  controllers and presenters; the shared core is use cases, entities and
  `gateway<I>`. A socket can be both a driver (inbound, via a controller) and an
  external resource (outbound, via a gateway).

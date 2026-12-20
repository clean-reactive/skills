---
name: clean-reactive-architecture
description: >
  Clean Reactive Architecture for reactive (observer pattern) client apps: its
  units (user interface, presenter, controller, use case, selector, transaction,
  effect, entities, gateway, external resource), allowed dependencies,
  boundaries, the read/write flow and composition roots. Framework- and
  language-agnostic. Use whenever building, changing, reviewing or assessing a
  reactive client codebase or feature (web, mobile, desktop): deciding which unit
  a piece of logic or state belongs to, where state lives, or whether a
  dependency is allowed - even if the user doesn't say "architecture".
---

# Clean Reactive Architecture

The architecture is a set of **units**, each with one responsibility, and the
dependencies allowed between them. A dependency that isn't in the diagram below
isn't allowed.

Units are runtime responsibilities, not files or folders. A unit keeps its
responsibility even when its code is inlined in another function or class. Map
each unit onto whatever the stack offers (component, hook, class, function,
store, provider) and judge the result by responsibilities and dependencies, not
by naming or folder layout.

## Units

| Unit | Definition |
| --- | --- |
| `entities` | Maintains one or more enterprise business entities, application business entities, or a mix of both. |
| `use case interactor` | Orchestrates the flow of data to the entities, and directs those entities to use their business rules to achieve the goals of the use case. |
| `gateway` | Encapsulates access to an external system or resource. |
| `controller` | Handles input data from the user interface and converts it into a format most convenient for the use cases and entities. |
| `presenter` | Converts data from entities into a format most convenient for the user interface. |
| `user interface` | Displays information to the user based on the data prepared by the presenter, and captures user input and transfers it to the controller. |
| `external system or resource` | Represents external systems or resources the application interacts with, e.g., services, databases, storage, or other applications and libraries with an API. |
| `selector` | Derives values or aggregates data structures from the entities without modifying them. |
| `transaction` | Transitions entities between two valid states, ensuring business rules are maintained. |
| `effect` | Manages I/O data flows to, from, and across gateways (sequential, parallel, etc.) and derives data structures from them. |

## Entities

- **Enterprise Business Entity**: An entity that encapsulates enterprise
  business rules and data.
- **Enterprise Business Rules and Data**: Rules and data that would exist even
  if the application didn't exist. These enterprise-wide rules are independent of
  any specific application.
- **Application Business Entity**: An entity that encapsulates
  application-specific business rules and data.
- **Application Business Rules and Data**: Rules and data specific to the
  application's functionality. These are application-wide rules that don't
  exist outside the context of a particular application.
- **Valid State**: One of a finite number of states considered valid according
  to the enterprise and application business rules.

An **application** business entity is persistent, observable state with its own
validity rules and lifetime. It exists only in the context of a particular
application. The entity holds what the application itself needs to know.
Examples: async operation (`idle` / `loading` / `error`), initialization,
session, route, form, connectivity, selection state, etc.

### Source of truth

The `entities` are the source of truth. The `user interface` displays their
projection.

Nothing is duplicated. All data and every business rule has exactly one owning
entity, and other units reach it through that entity.

Derived values aren't stored; selectors compute them.

Entities can live in a framework or library: the current route in a router, field
values in a form library, fetched data and its status in a server cache. There is
no need to duplicate them in a store of your own.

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

`<I>` marks a contract. The unit that depends on it declares it, with only what
it uses, and the implementation conforms.

`selector`, `transaction` and `effect` are units of generalization: they sit
between other units and can be extracted to share logic. They are always there,
extracted or inlined:

- a `presenter` that reads `entities` directly in code has a `selector` inside;
- a `use case` that changes `entities` directly has a `transaction` inside;
- a `use case` that calls a `gateway` directly has an `effect` inside.

Only these three may depend on their own kind.

## Flow

```text
write: user interface -> controller -> use case -> effect -> gateway
                                               -> transaction -> entities
read:  entities -> selector -> presenter -> user interface
```

The `controller` and the `presenter` are never connected to each other. They
share only the `entities`, where one path writes and the other reads. No single
unit (hub) sits on both paths, so no write decision is ever made from data
prepared for display.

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
- **Component root** wires that component's units, including the user interface,
  which may be an integral part of the component.
- Units are created locally or supplied as dependencies. A unit shared by several
  components is lifted up to their closest common root.
- A composition root is a responsibility, not a unit.

## Inlined units

A unit doesn't need its own file, function, name or marker. What each line does
tells which unit it belongs to. A component can hold every unit of a feature:

```text
OrdersScreen                                     composition root
  [orders, setOrders] = state                    entities
  rows = orders.map(toRow)                       presenter
  onDeleteClick = async (event) => {             controller
    id = event.target.value                      controller
    await http.delete(`/orders/${id}`)           use case: effect, gateway
    setOrders(orders.filter(o => o.id !== id))   use case: transaction
  }
  render rows, call onDeleteClick on click       user interface
```

- An inlined unit is still that unit: its responsibility and its allowed
  dependencies stay the same. An inline event handler is a controller, so it
  still may not read presenter values.
- One function may hold several inlined units; each line still belongs to one
  unit and follows that unit's dependencies. A handler with no input to convert
  is a pass-through controller around an inlined use case.
- A gateway call written directly in a handler is fine: the effect and the
  gateway are inlined too.
- `<I>` contracts may stay implicit: the shape of the values and callbacks the
  user interface uses is `presenter<I>` and `controller<I>`.
- A unit that only forwards one call and has a single caller has no
  responsibility of its own. It belongs inlined in its caller.

## Related shapes

- **ViewModel** - the plain value a presenter property returns, primitive or
  structured. It has no behavior, lifecycle or identity.
- **Repository** - a composite of `gateway` + `entities`, not a unit. It
  implements `gateway<I>`, which its consumer defines, and holds the entities it
  serves. It may hide loading, caching, refresh and invalidation; readers take its
  value as current.
- **Driver** - anything that exercises the core through a controller, observes
  it through a presenter, or both, for example, the user interface, a test
  harness, or socket listener. Each driver has its own controllers and
  presenters; the core (use cases, entities and `gateway<I>`) is shared.

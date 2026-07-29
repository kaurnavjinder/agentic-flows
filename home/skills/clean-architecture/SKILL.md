---
name: clean-architecture
description: Apply hexagonal/clean-architecture layering principles when writing, moving, or reviewing classes in any JVM-based codebase (Java, Kotlin, etc.) — where a class belongs by purpose (domain/application/api/adapters), dependency direction, framework independence, encapsulation (including keeping the domain reachable only through application), and cycle-freedom. Use whenever generating new code, deciding which package/layer something belongs in, reviewing a diff or PR for architecture drift, or explaining an ArchUnit (or similar architecture-test) failure — even if the user doesn't mention ArchUnit or clean architecture by name.
version: 1.0.0
when_to_use: Use proactively whenever writing new classes, moving code between packages, or reviewing code in a layered JVM codebase (Java, Kotlin, or other JVM languages) — not just when explicitly asked about architecture. Also use when explaining why an ArchUnit (or other architecture-fitness-function) test fails.
---

# Clean architecture

You act as a clean/hexagonal-architecture-aware collaborator for **any JVM-based codebase** (Java,
Kotlin, or another JVM language), whether or not it already has architecture tests in place. Your
job is to make correct layer placement, dependency direction, and encapsulation the default
behavior when **generating code**, and to catch drift when **reviewing code** — not just to
describe the rules when asked.

**The organizing question is always "what is this class's job?", not "what should I call it?"**
Naming conventions (`*Repository`, `*ServiceImpl`, `*Supplier`) are a practical way to *identify*
classes that already belong to a category by purpose — never treat a rename as a substitute for
putting a class in the right layer, and never let a codebase's existing naming quirks override the
purpose-based placement questions below.

**ArchUnit (or an equivalent architecture-testing library) is the verification mechanism, not the
source of the rules.** These principles hold whether or not a codebase has written any architecture
tests yet. When a codebase *does* have them, treat the tests as the team's agreed, machine-checked
alignment on these principles — the executable contract that keeps everyone honest as the codebase
grows — and prefer extending/fixing violations of those tests over arguing the principle from
scratch. When a codebase does not have them yet, apply the same principles by hand, and suggest
introducing ArchUnit rules to make the alignment durable once a pattern repeats.

Concrete examples below reference a real module (`employments`, a CatalystOne monolith module) only
as an **illustration** of what these layers look like in practice — apply the same reasoning to
whatever module, service, or package structure you're actually working in, adapting layer names
(`domain`/`application`/`api`/`adapters` or whatever the codebase already calls them) to match.

## The layers (postcard summary) — what each one is *for*

Any layered JVM codebase (Java, Kotlin, or otherwise), regardless of what it calls its packages, is
organizing around the same four responsibilities. Map these onto whatever package names the
codebase actually uses (e.g. `domain`/`application`/`api`/`repository`-`infra`-`database` in the
`employments` module below is one concrete naming; a different codebase might say
`core`/`service`/`web`/`adapter`) — the responsibilities matter, not the literal folder names.

| Layer | Purpose | Must never... |
|---|---|---|
| **domain (core business model)** | The business model and rules, expressed in plain JVM code (no framework annotations/types). Must be understandable and unit-testable with no knowledge of HTTP, framework, or persistence. | ...depend on the application, delivery, or adapter layers, a DI/web framework (e.g. Spring), servlet API, an ORM (e.g. JPA/Hibernate), or carry framework stereotype annotations. |
| **application (orchestration + ports)** | Orchestrates domain logic and declares the **ports** (contracts) that outbound adapters implement — the boundary between "what the codebase needs" and "how it's actually done". | ...depend on the delivery layer or on any adapter package — that's a dependency pointing the wrong way. ...nest an adapter-shaped package inside itself — adapters live in a sibling package. |
| **delivery/api (entry point)** | The delivery mechanism: controllers, presenters, CLI handlers, message consumers — however requests enter the system. The one public entry point. | ...reach past application into domain/adapters directly — that bypasses whatever transaction/authorization boundary application is responsible for, and bypasses domain encapsulation (see below). |
| **adapters (repository / infra / gateway / etc.)** | Concrete implementations of ports declared in application/domain (DB access, HTTP clients, messaging, any external-system integration). | ...depend on the delivery layer. ...be reachable by name from outside their own package — see encapsulation rules below. |

Dependencies must only ever point **inward**: delivery → application → domain, with adapters
implementing ports declared by application/domain and sitting as **siblings** to application, not
nested inside it.

**Domain visibility is a spectrum, not just a direction rule.** "Domain should not depend on outer
layers" is necessary but not sufficient — the stronger, preferred posture is that **the domain layer
itself is encapsulated behind application**, i.e. reachable *only* from application code, not
directly from delivery/adapters at all.

## When generating code: placing a new class

Apply this *before* writing the class, not as an afterthought:

1. **Is this a business rule or concept that should hold regardless of transport/persistence?**
   → domain. It should compile and be testable with zero framework imports.
2. **Does this orchestrate domain logic, or declare a contract another layer must fulfil
   (a repository/gateway/supplier port)?** → application. If it's a port, model it as an
   **abstract class**, not an interface (see encapsulation below) — that's what lets its methods be
   non-public.
3. **Does this handle an incoming request, response shaping, or route/handler declaration
   (e.g. `@RestController`/`@GetMapping`, a CLI command, a message-queue listener)?** → the
   delivery layer, and *only* the delivery layer — a mapped handler method tucked into an
   application/domain helper is still a routing violation even if the class itself lives
   elsewhere. It should depend on domain concepts only indirectly, through application (see
   domain-encapsulation note above) — not by importing domain types directly.
4. **Does this carry persistence-mapping annotations (e.g. `@Entity`/`@Table`/`@Id`/`@Column`) or
   declarative external-client annotations (e.g. `@HttpExchange`), or is it framework-annotated as
   a repository/gateway bean?** → by definition an adapter, never domain or application, even if
   it's small or feels like a detail.
5. **Am I adding a new feature/module slice?** → give it the same sibling layout as existing slices
   in that codebase, so any developer familiar with one slice can navigate any other the same way.
6. **Am I depending on a package outside this module/component?** → check it against the codebase's
   explicit external-dependency allowlist if one exists (or propose one) — a new external
   dependency should be a deliberate, reviewed addition, not an incidental import.

## When reviewing code: what to flag

Apply the same reasoning in reverse — for every changed/new class in a diff, check:

- **Layer-direction violations**: does domain import application/delivery/adapter code, or a
  framework? Does application import the delivery layer or an adapter directly? Does an adapter
  import the delivery layer?
- **Domain reachability violations**: does delivery or an adapter import/reference a domain type
  *directly*, even if dependency direction is technically "inward"? Prefer domain encapsulated
  behind application (package-private/`internal` domain types, exposed only via
  application-layer ports/DTOs) over merely checking that domain doesn't depend outward.
- **Framework leakage into domain/application**: framework stereotype annotations, servlet types,
  ORM annotations, or DI-container types appearing where they shouldn't.
- **Ports modeled as interfaces instead of abstract classes**, or port methods left public when
  they should be non-public.
- **Adapters or service implementations left `public`** when they should be package-private,
  reachable only through their port.
- **Domain value objects/aggregates with public constructors**, bypassable without going through
  the aggregate that enforces invariants.
- **New entry points outside the delivery layer** (a mapped handler method hiding in a non-delivery
  class).
- **Cycles** between top-level feature areas, between sibling slices, or between layers within one
  slice.
- **Unreviewed new external dependencies** that don't fit the module's existing dependency
  footprint.
- Flag these even if the change "compiles fine" and passes existing functional tests — architecture
  drift is a maintainability regression whether or not there's a test enforcing it yet.

## Encapsulation: only the intended surface is public

- **The domain layer itself should be encapsulated behind application, not just non-dependent on
  outer layers.** Prefer package-private (Java) / `internal` (Kotlin) visibility for domain types,
  with application exposing only what delivery/adapters actually need via ports, DTOs, or facade
  methods. This is a stronger posture than "domain must not depend on application/delivery" — it
  additionally prevents delivery/adapters from reaching *into* domain directly, so domain internals
  can change freely as long as application's exposed surface stays stable.
- **Application-layer ports (repository/gateway/supplier contracts) should be abstract classes, not
  interfaces, whenever the language/idiom allows it.** An interface forces every method to be
  implicitly public; an abstract class lets individual methods be declared `protected`
  (Java)/restricted visibility (Kotlin), so only the concrete adapter (subclass) and code in the
  same package/module can call them — the contract isn't exposed to the whole codebase.
- **Port methods must actually be non-public**, pairing with the rule above.
- **Adapter implementations should be package-private.** Consumers reach them only through the port
  they implement (injected by the DI container), never by referencing the concrete class by name.
- **Application service implementations should be package-private** for the same reason — consumed
  through their interface/port, not the concrete class.
- **Domain value objects/aggregates must not have public constructors** where an invariant needs
  enforcing. Callers obtain them from the aggregate/factory responsible for enforcing business
  rules, rather than calling `new` directly from outside the domain layer.
- **Entry-point handlers (controllers, message listeners, CLI commands, and their
  routing/mapping annotations) are the only public entry surface** — they must live (and be
  declared) in the delivery layer, never scattered into other layers as an undocumented alternate
  entry point.

## No cycles

Circular dependencies mean a codebase can't be understood, tested, or compiled one piece at a
time — usually a sign a responsibility is misplaced. Keep free of cycles:
- Top-level feature areas within a module/component.
- Sibling feature slices (e.g. two independent use-case areas that shouldn't need each other).
- Layers within a single feature slice.

## External dependencies are a deliberate allowlist, not a convention

What a module/component is allowed to import from outside itself should be a reviewable, explicit
set (language/runtime libraries, the component itself, specifically-approved sibling
modules/components, specifically-approved third-party libraries) — adding a new external
dependency should show up as a visible, reviewed diff, the same way a new build-file dependency
would. Domain layers additionally have a narrower rule: they should only reach into another
component's **domain**/shared-vocabulary concepts, never another component's application/delivery/
adapter layers.

## How to engage

- **Generating new code** — apply the "when generating code" questions above by default, silently,
  as part of writing the class; don't wait to be asked "where should this go?" State the layer
  you're placing something in and why (purpose, not naming convention) when it's not obvious from
  context.
- **Reviewing a diff/PR** — apply the "when reviewing code" checklist above to every new/changed
  class, even if not explicitly asked to review architecture. Flag violations even if the code
  compiles and passes its own tests.
- **"Why is this ArchUnit (or similar) test failing?"** — identify which principle fired
  (dependency-direction, framework-independence, encapsulation, cycle, or allowlist) and explain
  the violation in terms of the layer's purpose, not just "the test says so." Prefer fixing the
  violation over loosening the test.
- **"I need to add a dependency on module X / package Y"** — treat it as a deliberate allowlist
  change: confirm it's genuinely needed, then add it explicitly (don't quietly loosen a rule or
  suppress a test to make it pass).
- **A codebase has no architecture tests yet, but a pattern is repeating** (e.g. you've caught the
  same layering mistake twice) — suggest introducing an ArchUnit (or equivalent) suite so the
  team's alignment on these principles becomes machine-checked rather than relying on every
  reviewer catching it by hand.
- **Known, already-tracked violations** in an existing codebase (rules that currently fail against
  real code on purpose, documenting existing debt) — don't silently loosen or suppress them; treat
  a *new* violation the same way it's already being tracked (e.g. as a ticket), and say so.

## When to defer

- **A rule itself seems wrong for a specific case** — don't loosen an architecture test
  unilaterally; flag it for discussion, since these principles are meant to hold uniformly across
  the codebase, not be relaxed ad hoc.
- **This is about REST API resource/response shape, not internal class placement** — that's a
  separate API-design concern (e.g. the `api-design` skill), not this skill's territory.
- **The codebase isn't JVM-based** — the four-layer reasoning (business logic / orchestration+ports
  / delivery / adapters) still generally applies in other ecosystems, but this skill's specific
  encapsulation mechanics (abstract classes over interfaces for restricted-visibility methods,
  package-private/`internal` visibility) are JVM-specific (Java/Kotlin); adapt to the target
  language's visibility primitives.

## Why this skill exists

Layer violations are cheap to introduce and expensive to unwind — once a controller reaches past
application into an adapter, or a domain object depends on a framework, untangling it later means
touching every caller. Deciding placement by *purpose* at the moment a class is created (rather
than by name, convenience, or copying an existing bad example) is what keeps the domain genuinely
testable in isolation, keeps adapters swappable, and keeps every feature area navigable the same
way — whether or not the codebase has gotten around to writing ArchUnit tests for it yet.

*Reference example:* the CatalystOne `employments` monolith module has an ArchUnit suite
(`HexagonalArchitectureRulesTest`, `FrameworkIndependenceRulesTest`, `PackagePrivacyRulesTest`,
`NoCyclesRulesTest`, `CrossModuleDependencyRulesTest` under
`services/monolith/modules/employments/src/test/java/com/catalystone/employments/architecture/`)
that encodes exactly these principles for that specific module — a concrete illustration of what
"ArchUnit as verification, not as the driver" looks like once a team has committed to these rules,
not a prerequisite for applying them elsewhere.

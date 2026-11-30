# Design Patterns Study Plan — 80 Days (12 Weeks)

A structured plan for mastering software design patterns — from the classic GoF patterns to modern cloud-native and functional patterns. Examples in **Python** and **Go**.

---

## Key Topics

| Category | Patterns |
|---|---|
| **Creational** | Singleton, Factory Method, Abstract Factory, Builder, Prototype, Object Pool, Dependency Injection |
| **Structural** | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** | Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor, Null Object |
| **Concurrency** | Producer-Consumer, Read-Write Lock, Thread Pool, Active Object, Monitor, Scheduler, Future/Promise |
| **Architectural** | MVC, MVP, MVVM, Clean Architecture, Hexagonal (Ports & Adapters), Layered, Modular Monolith, Event-Driven |
| **Cloud-Native & Modern** | Circuit Breaker, Sidecar, Ambassador, Strangler Fig, CQRS, Event Sourcing, Saga, Outbox, Retry, Bulkhead, Gateway Aggregation, Backend for Frontend (BFF), Anti-Corruption Layer |
| **Functional** | Monad, Functor, Strategy via Functions, Decorator via Closures, Pipeline, Railway-Oriented Programming |

---

## Resources

### Books

| Book | Link |
|---|---|
| Design Patterns: Elements of Reusable OO Software (GoF) | [Addison-Wesley](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) |
| Head First Design Patterns, 2nd Ed (Freeman & Robson) | [O'Reilly](https://www.oreilly.com/library/view/head-first-design/9781492077992/) |
| Patterns of Enterprise Application Architecture (Fowler) | [martinfowler.com](https://martinfowler.com/books/eaa.html) |
| Clean Architecture (Robert C. Martin) | [Amazon](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164) |
| A Philosophy of Software Design (John Ousterhout) | [Amazon](https://www.amazon.com/Philosophy-Software-Design-John-Ousterhout/dp/1732102201) |
| Cloud Design Patterns (Microsoft) | [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/architecture/patterns/) |
| Dive Into Design Patterns (Alexander Shvets) | [refactoring.guru](https://refactoring.guru/design-patterns/book) |

### Online References

| Resource | Link |
|---|---|
| Refactoring Guru — Visual pattern catalog | [refactoring.guru](https://refactoring.guru/design-patterns) |
| Source Making — Patterns & anti-patterns | [sourcemaking.com](https://sourcemaking.com/design_patterns) |
| Microsoft Cloud Design Patterns | [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/architecture/patterns/) |
| Go Design Patterns (examples) | [github.com/tmrts/go-patterns](https://github.com/tmrts/go-patterns) |
| Python Design Patterns (examples) | [github.com/faif/python-patterns](https://github.com/faif/python-patterns) |
| Game Programming Patterns (Robert Nystrom) | [gameprogrammingpatterns.com](https://gameprogrammingpatterns.com/) |

### Courses

| Course | Platform | Link |
|---|---|---|
| Design Patterns in Python (Dmitri Nesteruk) | Udemy | [Link](https://www.udemy.com/course/design-patterns-python/) |
| Design Patterns in Go (Dmitri Nesteruk) | Udemy | [Link](https://www.udemy.com/course/design-patterns-go/) |
| Head First Design Patterns Series | O'Reilly | [Link](https://www.oreilly.com/library/view/head-first-design/9781492077992/) |

---

## Weekly Plan

### Week 1 — SOLID Principles & Design Fundamentals

> **Goal:** Understand the principles that design patterns are built upon.

| | Details |
|---|---|
| **Theory** | Single Responsibility · Open/Closed · Liskov Substitution · Interface Segregation · Dependency Inversion · DRY, KISS, YAGNI · Composition over Inheritance · Program to an Interface · Law of Demeter · Coupling vs Cohesion |
| **Study** | Clean Architecture Ch. 7–11 · A Philosophy of Software Design Ch. 1–5 · Head First Design Patterns Ch. 1 (Intro to Design Patterns) |
| **Practice** | Refactor a tightly-coupled Python class to follow SOLID · Rewrite in Go using interfaces · Identify SOLID violations in an existing codebase |
| **Focus** | These principles are the "why" behind every pattern — internalize them before memorizing patterns |
| **Resources** | [Clean Architecture](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164) · [A Philosophy of Software Design](https://www.amazon.com/Philosophy-Software-Design-John-Ousterhout/dp/1732102201) · [Refactoring Guru](https://refactoring.guru/design-patterns) |

---

### Week 2 — Creational Patterns (Part 1): Singleton, Factory Method, Abstract Factory

> **Goal:** Master object creation patterns that control how and when objects are instantiated.

| | Details |
|---|---|
| **Theory** | **Singleton** — single instance, thread safety, lazy vs eager initialization · **Factory Method** — delegate instantiation to subclasses · **Abstract Factory** — family of related objects without specifying concrete classes · When Factory is better than constructor · Registry pattern as Singleton alternative |
| **Study** | GoF Ch. 3 (Creational) · Head First Ch. 4 (Factory) · Refactoring Guru: Singleton, Factory Method, Abstract Factory |
| **Practice** | Implement Singleton (thread-safe) in Python (`__new__`, metaclass) and Go (`sync.Once`) · Build a Factory Method for document parsers (PDF, CSV, JSON) · Create an Abstract Factory for cross-platform UI components |
| **Focus** | Know when Singleton is an anti-pattern (testing, hidden dependencies) and prefer Dependency Injection |
| **Resources** | [GoF](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) · [Head First Design Patterns](https://www.oreilly.com/library/view/head-first-design/9781492077992/) · [Refactoring Guru](https://refactoring.guru/design-patterns) |

---

### Week 3 — Creational Patterns (Part 2): Builder, Prototype, Dependency Injection

> **Goal:** Complete creational patterns and understand modern DI as a first-class pattern.

| | Details |
|---|---|
| **Theory** | **Builder** — step-by-step construction, fluent interfaces, Director · **Prototype** — clone existing objects, shallow vs deep copy · **Object Pool** — reuse expensive objects · **Dependency Injection** — constructor, setter, interface injection · DI Containers vs manual wiring · Service Locator (and why it's often an anti-pattern) |
| **Study** | GoF Ch. 3 (Builder, Prototype) · Clean Architecture Ch. 11 (DI) · Refactoring Guru: Builder, Prototype |
| **Practice** | Build a query Builder in Python (fluent API) and Go (functional options pattern) · Implement Prototype for game entity cloning · Wire a service layer with constructor-based DI in both languages |
| **Focus** | Go's functional options pattern (`WithTimeout()`, `WithLogger()`) is an idiomatic alternative to Builder |
| **Resources** | [GoF](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) · [Refactoring Guru](https://refactoring.guru/design-patterns) · [Go Patterns](https://github.com/tmrts/go-patterns) |

---

### Week 4 — Structural Patterns (Part 1): Adapter, Bridge, Composite

> **Goal:** Learn how to compose objects and interfaces to form larger structures.

| | Details |
|---|---|
| **Theory** | **Adapter** — make incompatible interfaces work together (class vs object adapter) · **Bridge** — separate abstraction from implementation · **Composite** — tree structures, uniform leaf/node interface · When Adapter becomes a maintenance burden · Bridge vs Strategy |
| **Study** | GoF Ch. 4 (Structural) · Head First Ch. 7 (Adapter & Facade) · Refactoring Guru: Adapter, Bridge, Composite |
| **Practice** | Write an Adapter to unify different payment gateway APIs · Implement Bridge for shape rendering (vector vs raster) · Build a Composite for a file system tree in both languages |
| **Focus** | Adapter is the most commonly used structural pattern — recognize it in real codebases (database drivers, API wrappers) |
| **Resources** | [GoF](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) · [Head First Design Patterns](https://www.oreilly.com/library/view/head-first-design/9781492077992/) · [Refactoring Guru](https://refactoring.guru/design-patterns) |

---

### Week 5 — Structural Patterns (Part 2): Decorator, Facade, Proxy, Flyweight

> **Goal:** Master patterns that add behavior, simplify interfaces, and optimize memory.

| | Details |
|---|---|
| **Theory** | **Decorator** — wrap objects to add behavior dynamically · **Facade** — simplified interface to a complex subsystem · **Proxy** — control access (virtual, protection, remote, caching proxy) · **Flyweight** — share common state to reduce memory · Decorator vs Inheritance · Python's `@decorator` syntax as a language-level implementation |
| **Study** | GoF Ch. 4 (Decorator, Facade, Proxy, Flyweight) · Head First Ch. 3 (Decorator) · Refactoring Guru: all four patterns |
| **Practice** | Stack Decorators for HTTP middleware (logging → auth → compression) in Go · Build a Facade for a complex notification subsystem · Implement a caching Proxy for API calls · Use Flyweight for rendering 10,000 game particles |
| **Focus** | Go's `http.Handler` middleware chain is Decorator in action — study real stdlib patterns |
| **Resources** | [GoF](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) · [Refactoring Guru](https://refactoring.guru/design-patterns) · [Python Patterns](https://github.com/faif/python-patterns) |

---

### Week 6 — Behavioral Patterns (Part 1): Strategy, Observer, Command

> **Goal:** Learn the most widely-used behavioral patterns for flexible runtime behavior.

| | Details |
|---|---|
| **Theory** | **Strategy** — interchangeable algorithms at runtime · **Observer** — pub/sub for object state changes · **Command** — encapsulate requests as objects, undo/redo · Strategy vs State · Observer vs Event Bus · Command vs direct function calls |
| **Study** | GoF Ch. 5 (Behavioral) · Head First Ch. 2 (Observer), Ch. 6 (Command) · Refactoring Guru: Strategy, Observer, Command |
| **Practice** | Implement Strategy for sorting algorithms switchable at runtime · Build an Observer for a stock price ticker · Create a Command system with undo/redo for a text editor · In Go, use interfaces for Strategy and channels for Observer |
| **Focus** | In Python, first-class functions often replace Strategy (a function IS a strategy). In Go, interfaces serve the same purpose naturally |
| **Resources** | [GoF](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) · [Head First Design Patterns](https://www.oreilly.com/library/view/head-first-design/9781492077992/) · [Refactoring Guru](https://refactoring.guru/design-patterns) |

---

### Week 7 — Behavioral Patterns (Part 2): State, Template Method, Chain of Responsibility, Iterator

> **Goal:** Complete core behavioral patterns for managing state and processing pipelines.

| | Details |
|---|---|
| **Theory** | **State** — object behavior changes with internal state · **Template Method** — define algorithm skeleton, defer steps to subclasses · **Chain of Responsibility** — pass requests along a handler chain · **Iterator** — traverse collections without exposing internals · State vs Strategy (look identical, intent differs) · Python generators as Iterators · Go's `range` and custom iterators |
| **Study** | GoF Ch. 5 (State, Template Method, CoR, Iterator) · Head First Ch. 10 (State) · Refactoring Guru: all four patterns |
| **Practice** | Build a State machine for an order lifecycle (Pending → Paid → Shipped → Delivered) · Implement CoR for a request validation pipeline · Create a custom Iterator for a paginated API response |
| **Focus** | Chain of Responsibility is everywhere — HTTP middleware, logging handlers, exception handlers |
| **Resources** | [GoF](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) · [Refactoring Guru](https://refactoring.guru/design-patterns) · [Go Patterns](https://github.com/tmrts/go-patterns) |

---

### Week 8 — Behavioral Patterns (Part 3): Mediator, Memento, Visitor, Null Object

> **Goal:** Round out behavioral patterns with less common but powerful patterns.

| | Details |
|---|---|
| **Theory** | **Mediator** — centralize complex communications between objects · **Memento** — capture and restore object state (snapshots) · **Visitor** — add operations to objects without modifying them (double dispatch) · **Null Object** — eliminate null checks with a do-nothing default · Mediator vs Observer · When Visitor makes sense (stable class hierarchy, changing operations) |
| **Study** | GoF Ch. 5 (Mediator, Memento, Visitor) · Refactoring Guru: all four patterns · Source Making: Null Object |
| **Practice** | Build a Mediator for a chat room (users don't reference each other) · Implement Memento for game save/load · Create a Visitor for an AST (abstract syntax tree) in both languages · Replace nil checks with Null Object |
| **Focus** | Visitor is rare in dynamic languages (Python can use `functools.singledispatch`) but common in compilers and AST processing |
| **Resources** | [GoF](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) · [Refactoring Guru](https://refactoring.guru/design-patterns) · [Source Making](https://sourcemaking.com/design_patterns) |

---

### Week 9 — Concurrency Patterns

> **Goal:** Master patterns for safe and efficient concurrent and parallel programming.

| | Details |
|---|---|
| **Theory** | **Producer-Consumer** — buffered channel between producers and consumers · **Read-Write Lock** — concurrent reads, exclusive writes · **Thread Pool / Worker Pool** — bound concurrent goroutines · **Future/Promise** — represent async computation result · **Active Object** — decouple method execution from invocation · **Fan-Out/Fan-In** — distribute work, collect results · **Pipeline** — staged concurrent processing · **Context/Cancellation** — propagate deadlines and cancellation (Go `context`) |
| **Study** | Go Concurrency Patterns (Rob Pike talks) · Python `concurrent.futures`, `asyncio` · Game Programming Patterns: Event Queue |
| **Practice** | Build a worker pool in Go (goroutines + channels) · Implement Producer-Consumer with Python `queue.Queue` and `asyncio` · Create a Fan-Out/Fan-In image processing pipeline · Use `context.WithTimeout` for cancellation |
| **Focus** | Go's goroutines + channels make many concurrency patterns trivial — "Don't communicate by sharing memory; share memory by communicating" |
| **Resources** | [Go Patterns](https://github.com/tmrts/go-patterns) · [Game Programming Patterns](https://gameprogrammingpatterns.com/) · [Python Patterns](https://github.com/faif/python-patterns) |

---

### Week 10 — Architectural Patterns

> **Goal:** Understand large-scale structural patterns that shape entire applications.

| | Details |
|---|---|
| **Theory** | **MVC** — Model-View-Controller · **MVP** — Model-View-Presenter · **MVVM** — Model-View-ViewModel · **Clean Architecture** — dependency rule, use cases, entities · **Hexagonal / Ports & Adapters** — business logic at center, adapters at edges · **Layered Architecture** — presentation → business → data · **Modular Monolith** — module boundaries within a single deployable · **Event-Driven Architecture** — events as first-class citizens · **Repository Pattern** — abstract data access · **Unit of Work** — track changes in a transaction |
| **Study** | Clean Architecture Ch. 15–22 · Patterns of Enterprise Application Architecture (Fowler) Ch. 1–4 · Martin Fowler blog: Hexagonal Architecture |
| **Practice** | Restructure a flat Python project into Clean Architecture layers · Build a Go service using Hexagonal Architecture (ports as interfaces, adapters for HTTP/DB) · Compare Modular Monolith vs Microservices for a mid-size app |
| **Focus** | The dependency rule: source code dependencies must point inward, toward higher-level policies |
| **Resources** | [Clean Architecture](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164) · [PofEAA](https://martinfowler.com/books/eaa.html) · [Martin Fowler Blog](https://martinfowler.com/architecture/) |

---

### Week 11 — Cloud-Native & Distributed Patterns

> **Goal:** Learn modern patterns born from microservices and cloud infrastructure.

| | Details |
|---|---|
| **Theory** | **Circuit Breaker** — fail fast when downstream is unhealthy · **Retry with Backoff** — exponential backoff + jitter · **Bulkhead** — isolate failures to compartments · **Sidecar** — co-deploy helper process alongside main service · **Ambassador** — proxy for outbound connections · **Strangler Fig** — incremental migration from legacy · **CQRS** — separate read/write models · **Event Sourcing** — persist events, derive state · **Saga** — distributed transactions (orchestration vs choreography) · **Outbox Pattern** — reliable event publishing with DB transactions · **Gateway Aggregation** — combine multiple backend calls · **Backend for Frontend (BFF)** — dedicated backend per frontend type · **Anti-Corruption Layer** — translate between bounded contexts |
| **Study** | Microsoft Cloud Design Patterns · Building Microservices Ch. 4, 11, 12 · ByteByteGo: Saga, CQRS, Event Sourcing |
| **Practice** | Implement Circuit Breaker in Go (with state tracking and half-open) · Build an Outbox pattern with PostgreSQL + polling publisher · Design a Saga for a travel booking (flight + hotel + car) · Implement BFF for a mobile vs web client |
| **Focus** | These patterns address real distributed systems problems — don't apply them to monoliths |
| **Resources** | [Microsoft Cloud Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/) · [Building Microservices](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/) · [ByteByteGo](https://bytebytego.com/) |

---

### Week 12 — Functional Patterns, Anti-Patterns & Review

> **Goal:** Explore functional alternatives, recognize anti-patterns, and consolidate all knowledge.

| | Details |
|---|---|
| **Functional Patterns** | **Strategy via Functions** — pass functions instead of objects · **Decorator via Closures** — wrap behavior without classes · **Pipeline / Compose** — chain transformations · **Railway-Oriented Programming** — chain operations that can fail (Result/Either monad) · **Monad** — wrap values with context (Optional, Future, Result) · **Functor** — apply function over wrapped value · Python: `functools` (partial, reduce, singledispatch), generators, context managers as patterns |
| **Anti-Patterns** | God Object · Spaghetti Code · Golden Hammer · Lava Flow · Copy-Paste Programming · Premature Optimization · Cargo Cult · Singleton overuse · Anemic Domain Model · Big Ball of Mud |
| **Review** | Revisit weakest patterns · Build a cheat sheet: pattern → problem it solves → when NOT to use it · Practice explaining patterns in 2 sentences (interview prep) |
| **Practice** | Rewrite 3 OOP patterns (Strategy, Decorator, Observer) using only functions in Python · Build a Result monad for error handling in Go · Identify anti-patterns in a legacy codebase and propose refactoring |
| **Focus** | The best pattern is the simplest one that solves the problem — patterns are tools, not goals |
| **Resources** | [Refactoring Guru](https://refactoring.guru/design-patterns) · [Source Making: Anti-Patterns](https://sourcemaking.com/antipatterns) · [Python Patterns](https://github.com/faif/python-patterns) · [Go Patterns](https://github.com/tmrts/go-patterns) |

---

## Pattern Selection Guide

```
"I need to create objects"
  → Known type at compile time?       → Factory Method
  → Family of related objects?         → Abstract Factory
  → Complex construction, many params? → Builder
  → Clone an existing object?          → Prototype
  → Exactly one instance?              → Singleton (but prefer DI)

"I need to structure/compose objects"
  → Incompatible interfaces?           → Adapter
  → Separate abstraction from impl?    → Bridge
  → Tree structure, uniform interface? → Composite
  → Add behavior without subclassing?  → Decorator
  → Simplify a complex subsystem?      → Facade
  → Control access or add lazy load?   → Proxy
  → Too many similar objects in memory?→ Flyweight

"I need to manage behavior/communication"
  → Swap algorithms at runtime?        → Strategy
  → Notify many objects of change?     → Observer
  → Encapsulate request + undo?        → Command
  → Object behavior depends on state?  → State
  → Pass request along a chain?        → Chain of Responsibility
  → Define algorithm skeleton?         → Template Method
  → Add operations without modifying?  → Visitor
  → Centralize object communication?   → Mediator
  → Capture/restore state?             → Memento

"I need to handle distributed/cloud concerns"
  → Downstream service unreliable?     → Circuit Breaker + Retry
  → Isolate failure blast radius?      → Bulkhead
  → Distributed transaction?           → Saga
  → Separate read/write models?        → CQRS
  → Audit trail of all changes?        → Event Sourcing
  → Migrate from legacy incrementally? → Strangler Fig
  → Reliable event publishing?         → Outbox Pattern
```

---

## Pattern Relationships Map

```
Creational                Structural              Behavioral
─────────                 ──────────              ──────────
Factory Method ──uses──→  Abstract Factory        Strategy ←──similar──→ State
Builder ──creates──→      Composite               Observer ←──variant──→ Mediator
Prototype ──clones──→     Flyweight               Command  ←──stores──→  Memento
                          Decorator ──stacks──→   Chain of Responsibility
                          Adapter ──wraps──→      Facade
                          Proxy ──controls──→     Decorator

Cloud-Native                           Functional
────────────                           ──────────
Circuit Breaker ──uses──→ State        Closures ──replace──→ Strategy, Command
Saga ──uses──→ Command, Observer       Pipeline ──chains──→  Decorator
CQRS ──uses──→ Mediator, Observer      Result   ──replaces─→ Exception handling
Event Sourcing ──uses──→ Memento
```

---

*Total: 12 weeks · 50+ patterns from GoF to Cloud-Native · Last updated: December 2026*

# Spring Core Cheat Sheet (Week 3 Deliverable)

Quick-reference version of the deep-topic notes — for interview warm-ups, not first-time learning.

## Bean Lifecycle
**Order:** constructor → populate properties → `Aware` callbacks → `BeanPostProcessor.postProcessBeforeInitialization` → `@PostConstruct` → `InitializingBean.afterPropertiesSet()` → custom `init-method` → `BeanPostProcessor.postProcessAfterInitialization` (**AOP proxy created here**) → bean ready → `@PreDestroy` → `DisposableBean.destroy()` → custom `destroy-method`.

| Scope | Lifetime |
|---|---|
| `singleton` (default) | One per container, eagerly created |
| `prototype` | New instance per request — no managed destroy callback |
| `request` / `session` / `application` | Web-aware, scoped to that context |

⚠️ Prototype-into-singleton via plain `@Autowired` resolves once, forever. Fix: `ObjectProvider<T>`, `@Lookup`, or scoped proxy.

## Dependency Injection
| Style | Verdict |
|---|---|
| Constructor | Preferred — immutable, explicit, fails fast at startup |
| Setter | Fine for optional deps (`@Autowired(required=false)`) |
| Field | Avoid — hides deps, not final, hard to unit test without container |

**Resolution order:** by type → if ambiguous, match bean name or `@Primary` → `@Qualifier` overrides `@Primary` explicitly → none found = `NoSuchBeanDefinitionException`.

**Circular deps:** constructor-based circularity → fails hard (`BeanCurrentlyInCreationException`). Setter/field-based → resolvable via early-reference cache, but still a design smell.

## AOP
| Term | Meaning |
|---|---|
| Aspect | The cross-cutting concern module |
| Join point | A point advice could apply (method call, in Spring AOP) |
| Pointcut | Expression selecting which join points |
| Advice | The code that runs (`@Before/@After/@Around`/etc.) |

- **JDK dynamic proxy** — target implements an interface; proxy implements same interface.
- **CGLIB proxy** — no interface; subclasses the target class → target/methods can't be `final`.
- Powered by `BeanPostProcessor` during `postProcessAfterInitialization`.

⚠️ **Self-invocation** — calling another `@Transactional`/`@Async`/advised method via `this.method()` bypasses the proxy → **no advice runs**. Fix: separate bean, self-injection, or `AopContext.currentProxy()`.

## @Transactional
Implemented as AOP → same proxy limitations (private methods & self-invocation not advised).

| Propagation | Behavior |
|---|---|
| `REQUIRED` (default) | Join existing tx, or start new |
| `REQUIRES_NEW` | Always new, independent tx; suspends caller's tx |
| `NESTED` | Savepoint within outer tx |
| `SUPPORTS` | Join if exists, else non-transactional |
| `NOT_SUPPORTED` | Suspends existing tx, runs non-transactional |
| `MANDATORY` | Requires existing tx, else throws |
| `NEVER` | Requires no tx, else throws |

| Isolation | Prevents |
|---|---|
| `READ_UNCOMMITTED` | Nothing |
| `READ_COMMITTED` | Dirty reads |
| `REPEATABLE_READ` | Dirty + non-repeatable reads |
| `SERIALIZABLE` | Dirty + non-repeatable + phantom reads |

⚠️ Default rollback = **unchecked exceptions only**. Checked exceptions need `@Transactional(rollbackFor = Exception.class)`.

## N+1 Query Problem
1 query for parents + 1 per-row query for a lazy association = N+1 total.

| Fix | How |
|---|---|
| `JOIN FETCH` | `SELECT o FROM Order o JOIN FETCH o.customer` |
| `@EntityGraph` | Declarative fetch plan on repo method |
| Batch fetching | `@BatchSize(n)` → turns N queries into `IN (...)` batches |
| DTO projection | Query flat DTO with join, skip entity graph entirely |

Catch it with `spring.jpa.show-sql=true` + query counting, not by reading Java code.

## Lazy vs Eager
| Association | Default |
|---|---|
| `@OneToOne` | EAGER |
| `@ManyToOne` | EAGER |
| `@OneToMany` | LAZY |
| `@ManyToMany` | LAZY |

⚠️ `@ManyToOne`/`@OneToOne` default to EAGER — common surprise, common over-fetch source.

- **`LazyInitializationException`** — lazy association accessed after session/tx closed.
- Fix: fetch what's needed inside the tx boundary (`JOIN FETCH`, DTO mapping) rather than relying on `spring.jpa.open-in-view=true` (default `true` in Boot — generally considered an anti-pattern; masks N+1, holds connections open longer).

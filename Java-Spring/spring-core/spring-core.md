# Week 3 Deep Topic — Spring Core (Bean Lifecycle, DI, AOP, Transactions, N+1)

**Suggested split:** ~40 min Bean Lifecycle/DI internals, ~25 min AOP, ~25 min @Transactional, ~20 min N+1/lazy-eager, then self-test.

---

## 1. Spring Bean Lifecycle

### 1.1 The full sequence

Spring doesn't just `new` up your objects — a managed bean goes through a defined pipeline from definition to destruction:

When you declare a bean using annotations (@Component) or configuration (@Bean), Spring takes full control over it.
Here’s the typical lifecycle flow:

1. **Bean Instantiation** — container calls the constructor (or a factory method/`@Bean` method).
2. **Dependency Injection/ Populate properties** — Required dependencies are injected into the bean’s fields, setters, or constructors.).
3. **Aware Interfaces (Optional)** `BeanNameAware` / `BeanFactoryAware` / `ApplicationContextAware` — if the bean implements these, Spring calls the relevant `setXxx()` so the bean can access its own name, the factory, or the context.
4. **BeanPostProcessor – Before Initialization** `BeanPostProcessor.postProcessBeforeInitialization()`— runs for *every* bean in the container, before init callbacks. Any registered BeanPostProcessor cab manipulate the bean before initialization. This is the extension point that powers things like `@Autowired`, `@PostConstruct`, and AOP proxy creation.
5. **Initialization Phase** `@PostConstruct`** → **`InitializingBean.afterPropertiesSet()`** → custom `init-method` (in that order, if more than one is present).
6. **BeanPostProcessor – After Initialization** Beans may be wrapped / enhanced after init `BeanPostProcessor.postProcessAfterInitialization()` — runs after init callbacks. **This is where AOP proxies actually get created** — the bean you get back from the container may be a proxy wrapping your real object, not the object itself.
7. **Bean is ready** — lives in the singleton cache, used by the application.
8. **Shutdown:** `@PreDestroy` → `DisposableBean.destroy()` → custom `destroy-method`, triggered when the context closes (`ConfigurableApplicationContext.close()`, or JVM shutdown hook if registered).

```java
@Component
public class ExampleBean implements InitializingBean, DisposableBean {

    @Autowired
    private SomeDependency dependency;   // step 2: populated before any callback

    @PostConstruct
    public void postConstruct() {
        System.out.println("1. @PostConstruct");
    }

    @Override
    public void afterPropertiesSet() {
        System.out.println("2. InitializingBean.afterPropertiesSet()");
    }

    @PreDestroy
    public void preDestroy() {
        System.out.println("1. @PreDestroy");
    }

    @Override
    public void destroy() {
        System.out.println("2. DisposableBean.destroy()");
    }
}
```

**Interview line to have ready:** *"`@PostConstruct` always fires before `InitializingBean.afterPropertiesSet()`, and both fire before any custom `init-method`. Mixing all three in one bean is a smell — pick one, `@PostConstruct` is the conventional default."*

### 1.2 Why `BeanPostProcessor` matters more than it looks

`BeanPostProcessor` is the mechanism underneath most "magic" Spring features:
- `AutowiredAnnotationBeanPostProcessor` — processes `@Autowired`/`@Value`.
- `CommonAnnotationBeanPostProcessor` — processes `@PostConstruct`/`@PreDestroy`/`@Resource`.
- `AnnotationAwareAspectJAutoProxyCreator` — wraps beans in AOP proxies in `postProcessAfterInitialization`.

This is *why* self-invocation breaks `@Transactional`/`@Async`/AOP in general — see §3.4.

### 1.3 Bean scopes

| Scope | Lifetime | Notes |
|---|---|---|
| `singleton` (default) | One instance per Spring container | Eagerly created at context startup by default (unless `lazy-init`/`@Lazy`) |
| `prototype` | New instance every time the bean is requested | Spring does **not** manage the full lifecycle after creation — no automatic `destroy` callback |
| `request` | One instance per HTTP request | Web-aware contexts only |
| `session` | One instance per HTTP session | Web-aware contexts only |
| `application` | One instance per `ServletContext` | Web-aware contexts only |

**Classic trip-up:** injecting a `prototype`-scoped bean into a `singleton`-scoped bean via normal field/constructor injection only resolves it **once**, at the singleton's creation time — you get the same prototype instance forever, defeating the purpose. Fix with `ObjectProvider<T>`/`ObjectFactory<T>`, a `@Lookup` method, or a scoped proxy (`proxyMode = ScopedProxyMode.TARGET_CLASS`).

```java
@Component
@Scope("singleton")
public class SingletonConsumer {

    @Autowired
    private ObjectProvider<PrototypeBean> provider;  // correct: resolves fresh each call

    public void doWork() {
        PrototypeBean fresh = provider.getObject();   // new instance every call
    }
}
```

---

## 2. Dependency Injection Internals

### 2.1 Injection styles

```java
// Constructor injection — preferred: enables immutable (final) fields,
// makes required dependencies explicit, and fails fast at startup if something's missing
@Component
public class OrderService {
    private final PaymentClient paymentClient;

    public OrderService(PaymentClient paymentClient) {   // @Autowired optional if only one constructor
        this.paymentClient = paymentClient;
    }
}

// Setter injection — for optional dependencies
@Component
public class ReportService {
    private NotifierClient notifier;

    @Autowired(required = false)
    public void setNotifier(NotifierClient notifier) {
        this.notifier = notifier;
    }
}

// Field injection — avoid in production code: hides dependencies, can't be final,
// makes the class impossible to construct without the Spring container (breaks plain unit testing)
@Component
public class LegacyService {
    @Autowired
    private SomeDependency dependency;
}
```

**Interview line to have ready:** *"Constructor injection is the recommended default — it makes dependencies explicit and immutable, and it's the only style that fails fast at container startup rather than at first use. Field injection is a common code-review flag."*

### 2.2 How autowiring actually resolves a bean

1. **By type** — if exactly one bean of the required type exists, inject it.
2. **Multiple candidates of the same type** → Spring looks for a bean whose **name matches the field/parameter name**, or one marked `@Primary`.
3. Still ambiguous → use `@Qualifier("beanName")` to disambiguate explicitly.
4. No candidate found → `NoSuchBeanDefinitionException` at context startup (constructor injection) — this fail-fast behavior is one of constructor injection's biggest practical advantages over field injection, where the failure can surface later at first use.

```java
public interface PaymentGateway {}

@Component("stripeGateway")
public class StripeGateway implements PaymentGateway {}

@Component("paypalGateway")
@Primary                                    // wins when type alone is ambiguous
public class PaypalGateway implements PaymentGateway {}

@Component
public class CheckoutService {
    private final PaymentGateway gateway;

    public CheckoutService(@Qualifier("stripeGateway") PaymentGateway gateway) {
        this.gateway = gateway;             // @Qualifier overrides @Primary explicitly
    }
}
```

### 2.3 Circular dependency handling

- Constructor injection with a circular dependency (A needs B, B needs A) → `BeanCurrentlyInCreationException` at startup. Spring **cannot** resolve this — there's no partially-constructed object to hand over mid-constructor.
- Setter/field injection *can* resolve simple circular dependencies, because Spring can instantiate A (raw, properties not yet set), stash the reference in an early-exposure cache, hand that reference to B, then finish populating A. This works, but most teams treat it as a design smell to fix (typically by introducing a third collaborator or restructuring) rather than a feature to rely on.
- **Interview trip-up:** don't say "Spring can't handle circular dependencies" unqualified — it's specifically constructor-based circularity that fails; setter-based circularity is resolvable via the three-tier singleton cache (the "early reference" mechanism), though relying on it is a smell.

---

## 3. AOP (Aspect-Oriented Programming) Basics

### 3.1 Core vocabulary

| Term | Meaning |
|---|---|
| **Aspect** | The modularized cross-cutting concern itself (e.g., logging, security, transactions) |
| **Join point** | A point in execution where an aspect *could* apply (Spring AOP: always a method call) |
| **Pointcut** | An expression that selects *which* join points an advice applies to |
| **Advice** | The actual code that runs — `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around` |
| **Weaving** | The process of linking aspects into the target code |

```java
@Aspect
@Component
public class LoggingAspect {

    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceLayer() {}

    @Around("serviceLayer()")
    public Object logExecutionTime(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = pjp.proceed();               // must call proceed() or the target never runs
        System.out.println(pjp.getSignature() + " took " + (System.currentTimeMillis() - start) + "ms");
        return result;
    }
}
```

### 3.2 How Spring AOP actually weaves — proxies, not bytecode magic

Spring AOP uses **runtime proxying**, created by a `BeanPostProcessor` (§1.2) during `postProcessAfterInitialization`. Two proxy strategies:

- **JDK dynamic proxy** — used when the target class implements at least one interface. The proxy implements the same interface(s); calls go through `InvocationHandler`. Requires the bean to be **injected/referenced by its interface type** — the proxy is not an instance of the concrete class.
- **CGLIB proxy** — used when the target class has no interface (or `proxyTargetClass = true` is forced). CGLIB generates a runtime subclass of the target class and overrides methods. This is why the target class **can't be `final`**, and why `final` methods on it silently don't get advised (you can't override a final method).

**This is fundamentally different from AspectJ**, which does true compile-time or load-time bytecode weaving and doesn't have the proxy limitations below — Spring AOP trades that power for simplicity, at the cost of the self-invocation gap.

### 3.3 What this means practically

- Only **public method calls made from outside the bean, through the proxy**, get advised. Calls to `private` methods are never proxied.
- `@Transactional`, `@Async`, `@Cacheable`, and custom `@Aspect` advice **all share this exact same limitation** — this is one mechanism, not four separate ones.

### 3.4 Self-invocation — the single most common Spring AOP trip-up

```java
@Service
public class OrderService {

    public void placeOrder(Order order) {
        // BUG: calling saveOrder() through 'this' bypasses the proxy entirely —
        // the @Transactional advice on saveOrder() will NOT run.
        saveOrder(order);
    }

    @Transactional
    public void saveOrder(Order order) {
        // ... persistence logic
    }
}
```

Why: `this` inside `placeOrder` refers to the **raw target object**, not the proxy the container handed out to callers. The advice only fires when the call comes in *through the proxy from the outside*. Internal calls skip the proxy layer entirely, so no advice — transactional or otherwise — is applied.

**Fixes, in order of general preference:**
1. Restructure — move `saveOrder` into a separate collaborator bean and call it via an injected reference (goes through *that* bean's proxy correctly).
2. Self-inject: autowire the proxy of the class into itself (`@Autowired private OrderService self;`) and call `self.saveOrder(order)` — works but reads oddly and can create a chicken-and-egg wiring issue.
3. `AopContext.currentProxy()` (requires `exposeProxy = true`) — grab the current proxy explicitly and call through it. Functional but generally considered the least clean option.

**Interview line to have ready:** *"Self-invocation is the classic Spring AOP gotcha — it explains why `@Transactional` 'randomly doesn't work' for engineers who haven't hit it before. The fix is always some version of 'route the call back through the proxy' rather than calling `this.method()` directly."*

---

## 4. `@Transactional` — Propagation & Isolation

### 4.1 How it's implemented

`@Transactional` is AOP under the hood (§3) — the proxy wraps the method call in `begin transaction → proceed() → commit` or `begin transaction → proceed() → rollback` on exception. This is *why* it inherits every proxy limitation from §3.3/3.4: private methods and self-invoked calls are never wrapped.

### 4.2 Propagation — what happens when a `@Transactional` method calls another `@Transactional` method

| Propagation | Behavior |
|---|---|
| `REQUIRED` (default) | Join the existing transaction if one exists; otherwise start a new one |
| `REQUIRES_NEW` | Always start a new, independent transaction — suspends the caller's transaction until this one completes |
| `NESTED` | Runs within a savepoint of the outer transaction (if one exists) — a rollback here can roll back to that savepoint without necessarily rolling back the whole outer transaction (requires a JDBC driver/DB that supports savepoints) |
| `SUPPORTS` | Join a transaction if one exists; run non-transactionally if not |
| `NOT_SUPPORTED` | Suspend any existing transaction and run non-transactionally |
| `MANDATORY` | Must run inside an existing transaction — throws if none exists |
| `NEVER` | Must run **without** a transaction — throws if one exists |

**Most interview-relevant contrast:** `REQUIRED` vs `REQUIRES_NEW`. With `REQUIRED`, an exception in the inner call marks the *shared* transaction for rollback — even if the outer method catches the exception, the whole thing still rolls back at commit time (`UnexpectedRollbackException` if you try to commit a transaction already marked rollback-only). With `REQUIRES_NEW`, the inner transaction commits or rolls back completely independently of the outer one — useful for something like an audit-log write that must persist even if the surrounding business operation later fails.

```java
@Service
public class AuditingOrderService {

    @Autowired private AuditLogService auditLogService;

    @Transactional  // REQUIRED (default)
    public void placeOrder(Order order) {
        auditLogService.log("order placed");   // runs in its own independent transaction
        process(order);                         // if this throws, the audit log entry
                                                  // still commits, because it was REQUIRES_NEW
    }
}

@Service
public class AuditLogService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void log(String message) { /* insert */ }
}
```

### 4.3 Isolation levels

| Level | Prevents | Allows |
|---|---|---|
| `READ_UNCOMMITTED` | Nothing | Dirty reads, non-repeatable reads, phantom reads |
| `READ_COMMITTED` | Dirty reads | Non-repeatable reads, phantom reads |
| `REPEATABLE_READ` | Dirty reads, non-repeatable reads | Phantom reads |
| `SERIALIZABLE` | All of the above | Fully serial execution — highest consistency, lowest concurrency |

- **Dirty read** — reading another transaction's uncommitted change.
- **Non-repeatable read** — re-reading the same row within one transaction gives a different value because another transaction committed a change in between.
- **Phantom read** — re-running the same query within one transaction returns a different *set of rows* (new rows inserted/deleted by another committed transaction).
- Default isolation is generally whatever the underlying database's default is (`DEFAULT` in Spring) — for most relational databases in common configurations that's `READ_COMMITTED`. Spring rarely needs to override this; it's more of an "I know this exists and can name the trade-off" fact than something to hand-tune casually.

### 4.4 Rollback rules — the other classic trip-up

By default, `@Transactional` only rolls back on **unchecked exceptions** (`RuntimeException` and `Error`) — a checked exception does **not** trigger rollback unless explicitly configured:

```java
@Transactional(rollbackFor = Exception.class)   // needed if you throw checked exceptions
public void riskyOperation() throws Exception {
    // ...
}
```

**Interview line to have ready:** *"`@Transactional`'s default rollback policy only covers unchecked exceptions — if your method throws a checked exception, the transaction commits anyway unless you add `rollbackFor`. This trips people up constantly when wrapping legacy checked-exception APIs."*

---

## 5. The N+1 Query Problem

### 5.1 What it is

Fetching a list of N parent entities, then lazily triggering one additional query *per entity* to fetch an associated collection or reference — 1 query for the parents + N queries for the children = N+1 total, instead of one (or two) well-joined queries.

```java
// N+1 in action
List<Order> orders = orderRepository.findAll();   // query #1
for (Order order : orders) {
    System.out.println(order.getCustomer().getName());  // triggers 1 extra SELECT per order
                                                          // if Customer is a lazy @ManyToOne
}
// Total: 1 + N queries, where N = orders.size()
```

### 5.2 Fixes

| Fix | How |
|---|---|
| `JOIN FETCH` (JPQL) | `SELECT o FROM Order o JOIN FETCH o.customer` — pulls the association in the same query |
| `@EntityGraph` | Declarative alternative to `JOIN FETCH`, defined on the repository method |
| Batch fetching | `@BatchSize(n)` (Hibernate) or `hibernate.default_batch_fetch_size` — turns N single-row queries into ceil(N/batchSize) `IN (...)` queries; not as good as a join, but a big improvement with minimal code change |
| DTO projection | Query directly into a flat DTO with a join, bypassing entity association traversal entirely |

```java
// JOIN FETCH — one query instead of N+1
@Query("SELECT o FROM Order o JOIN FETCH o.customer")
List<Order> findAllWithCustomer();

// @EntityGraph — same effect, declarative
@EntityGraph(attributePaths = {"customer"})
List<Order> findAll();
```

**Interview line to have ready:** *"N+1 is invisible in the code — the danger is that `order.getCustomer().getName()` looks like a free in-memory field access, but it's a lazy proxy silently issuing a new query. Catching it requires actually looking at generated SQL (`show-sql`, or a tool like p6spy/datasource-proxy), not just reading the Java."*

### 5.3 How to actually catch it

- Turn on `spring.jpa.show-sql=true` (or better, a SQL logging library) during development and count queries for a given code path.
- Tools like Hibernate's statistics (`SessionFactory.getStatistics()`) or APM tooling can flag suspiciously high query counts per request.

---

## 6. Lazy vs Eager Loading

### 6.1 Defaults by association type

| Association | Default fetch type |
|---|---|
| `@OneToOne` | EAGER |
| `@ManyToOne` | EAGER |
| `@OneToMany` | LAZY |
| `@ManyToMany` | LAZY |

**Interview trip-up:** people often assume everything defaults to lazy — it doesn't. `@ManyToOne` and `@OneToOne` default to **EAGER**, which is itself a common accidental source of N+1 or over-fetching if not explicitly overridden.

```java
@Entity
public class Order {

    @ManyToOne(fetch = FetchType.LAZY)      // override the EAGER default — common best practice
    private Customer customer;

    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY)   // already lazy by default
    private List<OrderItem> items;
}
```

### 6.2 Lazy loading mechanics

- A lazy association isn't loaded until first accessed; Hibernate returns a **proxy** (or, for collections, a proxy collection) that triggers a query on first method call.
- **`LazyInitializationException`** — the classic failure mode: accessing a lazy association *after* the persistence context/session has already closed (e.g., in a view/controller layer, after the `@Transactional` service method has returned). The proxy has no active session to use to fetch the data.

```java
@Transactional
public Order getOrder(Long id) {
    return orderRepository.findById(id).orElseThrow();
}   // session closes here when the transaction ends

// later, in a controller or view:
order.getCustomer().getName();   // LazyInitializationException — no active session
```

**Fixes:**
1. Fetch what you need eagerly for that specific use case (`JOIN FETCH`/`@EntityGraph`) rather than relying on default laziness.
2. Access the lazy data while still inside the transactional boundary (e.g., map to a DTO inside the `@Transactional` service method).
3. Open Session In View (`spring.jpa.open-in-view`, **true** by default in Spring Boot) — keeps the Hibernate session open through the view-rendering layer, masking the problem. **Generally considered an anti-pattern for anything beyond small apps** — it hides N+1 problems, holds DB connections open longer than necessary, and moves query execution timing out of your control. A senior-level answer usually mentions explicitly disabling this and being deliberate about fetching instead.

### 6.3 Eager loading trade-off

- Eager loading guarantees the data is always available (no `LazyInitializationException`), but pulls it on **every** load of the parent — even code paths that never touch the association — which is wasted I/O and a common source of over-fetching and N+1 amplification when combined with collections.
- General guidance: default associations to `LAZY` and fetch eagerly *per query* (`JOIN FETCH`/`@EntityGraph`) only where that specific use case actually needs the association — rather than baking eagerness into the entity mapping globally.

---

## Resources

**Bean lifecycle & DI**
- [Customizing the Nature of a Bean — Spring Framework official docs](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html) — the primary source on `InitializingBean`/`DisposableBean`, and confirms `BeanPostProcessor` is what actually drives these callbacks internally.
- [Spring Bean Lifecycle — Spring Framework Guru](https://springframework.guru/spring-bean-lifecycle/) — walks the `Aware` interfaces and both `BeanPostProcessor` hooks with runnable examples; good for seeing the exact call order in practice.

**AOP & proxying**
- [Proxying Mechanisms — Spring Framework official docs](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html) — the authoritative source on JDK dynamic proxy vs. CGLIB selection, and the `final`-class/`final`-method limitation.
- [AOP Proxies — Spring Framework official docs](https://docs.spring.io/spring-framework/reference/core/aop/introduction-proxies.html) — background on why Spring AOP is proxy-based rather than true bytecode weaving, and how that trade-off shows up in practice (self-invocation, public-method-only advice).

**@Transactional propagation & isolation**
- [Transaction Propagation and Isolation in Spring @Transactional — Baeldung](https://www.baeldung.com/spring-transactional-propagation-isolation) — clear side-by-side coverage of all seven propagation types and four isolation levels, plus a note that Spring ignores `@Transactional` on internally-routed calls (ties directly into §3.4).
- Spring Framework reference docs, Transaction Management chapter — confirms the defaults precisely: `PROPAGATION_REQUIRED`, `ISOLATION_DEFAULT`, rollback on unchecked exceptions only.

**N+1 & lazy/eager loading**
- [N+1 Query Problem with JPA and Hibernate — Vlad Mihalcea](https://vladmihalcea.com/n-plus-1-query-problem/) — widely regarded as the definitive treatment of this topic; explains why N+1 doesn't show up in a slow-query log (each query individually is fast) and why `FetchType.LAZY` should be the default over `EAGER`.
- Spring Data JPA docs on `@EntityGraph` — the declarative alternative to `JOIN FETCH`, worth skimming once to see the attribute-paths syntax cold.

---

## Self-Test Questions

1. Put these in order: `@PostConstruct`, `BeanPostProcessor.postProcessAfterInitialization()`, constructor call, `InitializingBean.afterPropertiesSet()`.
2. Why does injecting a `prototype`-scoped bean into a `singleton`-scoped bean via plain `@Autowired` usually not do what people expect, and what's the fix?
3. Why does calling a `@Transactional` method from another method in the *same* class silently skip the transaction advice?
4. What's the practical difference between `Propagation.REQUIRED` and `Propagation.REQUIRES_NEW`, and give a real scenario where you'd want `REQUIRES_NEW`.
5. Does `@Transactional` roll back on a checked exception by default? How do you change that?
6. Which JPA association types default to `EAGER`, and why does that surprise people?
7. Explain the N+1 problem in your own words and name two distinct fixes.
8. What causes `LazyInitializationException`, and why is leaving `spring.jpa.open-in-view=true` considered a workaround rather than a real fix?
9. What's the actual mechanical difference between a JDK dynamic proxy and a CGLIB proxy in Spring AOP, and why does it matter that a proxied class can't be `final`?

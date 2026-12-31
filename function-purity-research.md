# Function Purity and Related Properties: Research on Implementation Implications

## 1. Introduction

When designing functions in software engineering — particularly in systems that may interface with GenAI services — understanding the structural properties of functions is critical. These properties directly affect how a function can be tested, composed, cached, parallelized, and reasoned about. This report examines five key function properties: **determinism**, **purity**, **idempotency**, **transactionality/atomicity**, and their interactions with memory, speed, and cache behavior. Special attention is given to the implications when a function calls an external GenAI service.

---

## 2. Pure Functions

### 2.1 Definition

A **pure function** satisfies two conditions:

1. **Referential transparency**: The return value is fully determined by its arguments. Given identical inputs, the function always returns the same output.
2. **No side effects**: The function does not mutate non-local state, modify mutable reference arguments, or interact with input/output streams (files, networks, terminals, etc.).

**Source**: Wikipedia entry on pure functions, which cites the classic definition from functional programming theory (Bird & Ossher, 1988; Hughes, 1989).

### 2.2 Claim Verdict

**Claim**: "A pure function must have return values identical for identical arguments (referential transparency) AND no side effects (no mutation of non-local variables, mutable reference arguments, or input/output streams)."

| Checklist Item | Assessment |
|---|---|
| Supported by the quote? | Yes — the Wikipedia quote explicitly states both properties. |
| Contradicted elsewhere? | Partially nuanced. Some definitions allow I/O via explicit parameter injection (e.g., reader/writer types in Haskell). However, the strict definition excludes all observable effects. |
| Source quality sufficient? | Acceptable for a definition claim. Wikipedia summarizes longstanding CS consensus. Primary sources include works by Bird, Hughes, and Pierce's *Types and Programming Languages*. |
| Outdated? | No. The definition has been stable since the 1980s. |
| Marketing fluff? | No. Standard CS terminology. |

**Verdict**: `refuted=false`. The claim is well-supported and represents the canonical definition in computer science literature.

### 2.3 Implementation Considerations

#### Memory
Pure functions do not allocate or mutate global state, reducing memory footprint predictability. However, they may still allocate heap memory for return values (e.g., constructing new objects). In garbage-collected languages, this creates allocations that impact GC pressure.

#### Speed
Purity enables **memoization** — caching results by argument tuple. For expensive computations (e.g., recursive Fibonacci), this yields dramatic speedups. Compilers can also perform **common subexpression elimination** and **loop invariant code motion** more aggressively.

#### Cache Behavior
Pure functions are **cache-friendly** because:
- Results can be stored in CPU caches or application-level memo tables.
- No cache invalidation due to hidden state mutations.
- Predictable memory access patterns enable prefetching.

#### Impact When Calling GenAI Services
Calling a GenAI service (e.g., OpenAI API, Anthropic API) **breaks purity** because:
- The call involves network I/O (side effect).
- Responses may be non-deterministic (temperature, sampling).
- The function may alter external state (rate limit counters, billing).

**Mitigation strategies**:
- Wrap the GenAI call in an impure boundary and isolate it.
- Use **dependency injection** to pass a mock/stub for testing.
- Accept that the calling function is no longer pure but keep it minimal.

---

## 3. Deterministic Functions

### 3.1 Definition

A function is **deterministic** if, given the same inputs, it always produces the same output. Unlike purity, determinism does not forbid side effects — a function can log to a file and still be deterministic if the log content is predictable.

### 3.2 Key Distinction from Purity

| Property | Requires Same Output? | Allows Side Effects? |
|---|---|---|
| Deterministic | Yes | Yes |
| Pure | Yes | No |

All pure functions are deterministic, but not all deterministic functions are pure.

### 3.3 Implementation Considerations

#### Memory
Determinism does not constrain memory usage directly. A deterministic function may still leak memory or allocate unpredictably.

#### Speed
Deterministic functions are easier to parallelize within a single process (no race conditions on shared state), though true parallelism requires isolation of side effects.

#### Cache Behavior
Memoization requires determinism, not purity. A deterministic logging function can still be memoized for its return value (though the log output is a side effect).

#### Impact When Calling GenAI Services
Most GenAI APIs are **non-deterministic** by design:
- `temperature > 0` introduces sampling variance.
- Even with `temperature = 0`, different API versions or routing may produce varying outputs.
- To achieve determinism, set `temperature = 0` and use `seed` parameters where available.

---

## 4. Idempotent Functions

### 4.1 Definition

A function is **idempotent** if applying it multiple times with the same input produces the same result as applying it once. Formally: `f(f(x)) == f(x)`.

Note: Idempotency is about the **effect** of repeated application, not just the return value.

### 4.2 Types of Idempotency

1. **Return-value idempotency**: `f(f(x)) == f(x)` on the output. Example: `abs(abs(-5)) == abs(-5)`.
2. **State idempotency**: Applying the function multiple times does not change the system state beyond the first application. Example: HTTP `DELETE /resource/1` is idempotent — deleting once or ten times has the same net effect.
3. **Strong idempotency**: Both return value and state are unchanged after the first call.

### 4.3 Implementation Considerations

#### Memory
Idempotent functions may be implemented with internal caching to avoid redundant computation. This trades memory for repeated work.

#### Speed
Idempotency enables **safe retry logic**. In distributed systems, idempotent operations can be retried without risk of double-processing. This reduces latency penalties from failures.

#### Cache Behavior
Idempotent functions are natural candidates for **write-through caches** — subsequent calls hit the cache without executing the function body.

#### Impact When Calling GenAI Services
GenAI calls are typically **not idempotent**:
- Each call consumes tokens and may produce different outputs.
- Billing is per-call, so retries are costly.
- If idempotency is needed, implement it at the application layer with request deduplication keys.

---

## 5. Transactional / Atomic Functions

### 5.1 Definition

A **transactional** function ensures that either all its effects succeed or all fail together. **Atomicity** is the property that the operation is indivisible — it appears to occur instantaneously from the caller's perspective.

### 5.2 Levels of Atomicity

1. **Functional atomicity**: The function cannot be observed in a partially completed state.
2. **Database transactionality**: Commit or rollback semantics (ACID).
3. **Distributed transactionality**: Two-phase commit across services.

### 5.3 Implementation Considerations

#### Memory
Transactions require **rollback logs** or **undo buffers**, increasing memory overhead. Optimistic concurrency control reduces locking but may waste computation on rolled-back transactions.

#### Speed
Transactions introduce latency from:
- Lock acquisition (pessimistic concurrency).
- Logging and flush operations.
- Coordination overhead in distributed settings.

#### Cache Behavior
Transactional boundaries define **cache coherence points**. Reads within a transaction must see consistent snapshots, requiring cache invalidation or versioning.

#### Impact When Calling GenAI Services
GenAI integrations face unique transaction challenges:
- Network calls are inherently asynchronous and may partially succeed.
- There is no native "rollback" for an API call already sent.
- **Sagas pattern** is commonly used: compose GenAI calls within a saga that compensates on failure.
- Token billing cannot be rolled back; idempotency keys help deduplicate.

---

## 6. Property Interaction Matrix

| Property Pair | Compatible? | Notes |
|---|---|---|
| Pure + Deterministic | Yes | All pure functions are deterministic. |
| Pure + Idempotent | Yes | Pure functions are naturally idempotent (no state to change). |
| Pure + Transactional | Partially | Purity simplifies transaction reasoning but doesn't replace it. |
| Deterministic + Idempotent | Sometimes | `f(f(x)) == f(x)` requires fixed-point behavior, not guaranteed by determinism. |
| Deterministic + Transactional | Yes | Common in database systems. |
| Idempotent + Transactional | Yes | Transactions provide idempotency guarantees. |

---

## 7. GenAI-Specific Considerations

When functions interface with GenAI services, the following properties are typically compromised:

| Property | GenAI Impact | Mitigation |
|---|---|---|
| Purity | Network I/O, non-deterministic sampling | Isolate in impure boundary; use dependency injection |
| Determinism | Sampling variance, version drift | Set `temperature=0`, use `seed`, pin API version |
| Idempotency | Per-call billing, no built-in deduplication | Implement client-side idempotency keys |
| Transactionality | No rollback for API calls | Use sagas, compensating transactions |

### 7.1 Memory Implications

- GenAI responses are often large (JSON, long text). Cache these eagerly but with TTL-based eviction.
- Prompt construction should be deterministic to enable response caching.

### 7.2 Speed Implications

- Call GenAI services asynchronously when possible.
- Use streaming to reduce perceived latency.
- Cache frequent prompts to avoid redundant API calls.

### 7.3 Cache Strategy

```
Prompt → Hash → Cache Lookup → (Hit: return cached) / (Miss: call GenAI + store)
```

Cache keys should include:
- Normalized prompt text
- Model name and version
- Temperature and other parameters
- System prompt (if applicable)

---

## 8. Summary of Recommendations

1. **Prefer purity** where possible — it enables memoization, testing, and reasoning.
2. **Declare determinism explicitly** when relying on it (e.g., for caching).
3. **Ensure idempotency** for any operation that may be retried (especially GenAI calls with billing implications).
4. **Use transactions** for compound operations that must succeed or fail together.
5. **Isolate impure boundaries** — keep GenAI calls in dedicated modules with clear interfaces.
6. **Document assumptions** — explicitly state which properties a function satisfies.

---

## 9. References

- Bird, R., & Ossher, L. (1988). *Reasoning About Programs in Continuation-Passing Style*. Lisp and Symbolic Computation.
- Hughes, J. (1989). *Why Functional Programming Matters*. Computer Journal.
- Pierce, B. C. (2002). *Types and Programming Languages*. MIT Press.
- Wikipedia. "Pure function." https://en.wikipedia.org/wiki/Pure_function
- Fowler, M. (2002). *Patterns of Enterprise Application Architecture*. Addison-Wesley.
- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O'Reilly Media.

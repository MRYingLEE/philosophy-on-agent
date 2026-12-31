<p align="center">
  <img src="./distributed-function-logo.svg" alt="A function node connected to three distributed service nodes" width="144">
</p>

<h1 align="center">An Agent Is a Distributed Function</h1>

<p align="center"><strong>A simple interface for work that is effectful, long-running, and distributed.</strong></p>

> **The model:** treat an agent like a function at its boundary; treat its execution like a distributed process inside that boundary.

An agent is easier to build, combine, and understand when we treat it as a
function: it accepts an input, works within a defined context and set of
capabilities, and produces an output. For GenAI agents, this is a programming
model—not a claim that the work is pure, predictable, or even confined to one
process.

The function model gives agent systems a familiar shape. We can name their
inputs and outputs, compose them, control their effects, and decide how they
run. The distributed-systems perspective then helps us handle the parts that
ordinary local functions do not: network delays, non-deterministic results,
retries, persistence, and partial failure.

## 🧩 Mapping agent concepts to function concepts

Many common agent patterns have a useful function-based interpretation:

| Agent concept | Function analogy | What the analogy suggests |
|---|---|---|
| 🧩 Sub-agent | Sub-function | A parent invokes a smaller unit with a specific task and consumes its result. |
| 🕸️ Agent swarm | An array of functions | Invoke independent functions, often concurrently, then collect or reduce their results. |
| 🔗 Agent workflow | Function composition and control flow | Pass results between calls, branch on outcomes, and make sequencing explicit. |
| 🔒 Context isolation | Invocation-local variables or scope | Give each invocation its own working context so concurrent calls do not accidentally share transient state. |
| 📦 Context compaction | State serialization or checkpointing | Preserve a bounded representation of a long-running invocation. Compaction is lossy summarization, however, not exact variable isolation. |
| ⚡ Active or event-driven agent | Event-handler function | Run a function in response to an event, rather than only when a user directly calls it. |
| 🛠️ Tool call | Function call or effect | Give an agent a defined capability to perform an operation and return its result. |
| 🧠 Agent memory | Closure or external state store | Preserve information beyond one invocation, with its lifetime and ownership made explicit. |

These are mappings, not identities. A sub-agent may have a different model,
permissions, or failure behavior from an ordinary sub-function. A swarm also
needs coordination, result aggregation, and resource limits that a simple
array does not provide by itself. The value of the analogy is that it gives
these behaviors a familiar structure and makes their boundaries easier to
design.

## ⚖️ A GenAI agent is not an ordinary pure function

A mathematical function returns the same value for the same arguments. A pure
software function also has no observable side effects. An agent that calls a
model or tools generally satisfies neither property:

- Model output can vary, including across requests with nominally identical
  prompts and settings.
- A call crosses a service boundary and depends on external systems, model
  versions, and runtime conditions.
- Tools can change files, call APIs, spend money, or modify other state.
- An invocation can time out or stop after some effects have already happened.

So the useful contract is not simply `f(input) -> output`. It is closer to:

```text
agent(input, context, capabilities) -> outcome
```

The outcome may include a result, a failure, progress, and a record of effects.
The exact shape depends on the agent: a chat agent might return text, while a
coding agent may also change files. Treating the agent as a function does not
make it deterministic or pure. It makes the inputs, outputs, and effects
available to specify.

This distinction matters when applying familiar function techniques. Pure,
deterministic preparation steps—such as formatting a prompt or validating a
request—can be tested independently and are good candidates for caching. A
model call is an external effect: caching its result is a product decision
about freshness, while retrying it may incur cost or produce a different
answer. Operations that may be retried need an explicit policy, such as
request deduplication or idempotent downstream effects. No transaction can
undo a model request that has already been sent.

## 🧪 Four function properties that shape agent design

These properties answer different questions; none alone makes an agent
reliable. Making them explicit helps define what callers can safely expect:

| Property | The question it answers | Design implication for agents |
|---|---|---|
| 🎲 **Determinism** | Do the same inputs always produce the same result? | Model calls are generally not guaranteed to be reproducible across sampling, model versions, or serving conditions. Avoid assuming that a repeated call will return the same answer. |
| 🧼 **Purity** | Does the result depend only on the inputs, with no observable side effects? | Keep deterministic preparation and validation logic separate from model calls and tools. Explicit dependencies make the effectful boundary easier to test. |
| 🔁 **Idempotency** | Does repeating a logical operation have the same net effect as doing it once? | Design retryable state changes with deduplication or idempotent operations. This is about repeated effects, not simply returning the same value. |
| ⚛️ **Atomicity** | Is a multi-step state change all-or-nothing to its observers? | Use transactions for state the system controls. A transaction cannot roll back a model request, external tool action, or charge that has already occurred. |

Purity and determinism are related but distinct: a deterministic function may
still write a predictable log, while a pure function cannot produce an
observable side effect. Idempotency is distinct from both; a function may
return a predictable result yet apply a state change every time it runs.
Atomicity concerns partial completion, not whether an operation is repeatable.

### 🧱 Keep the functional core clear

Build prompts, validate inputs, and shape outputs in small, testable functions
where practical. Put model and tool interactions behind explicit
dependencies, so those effectful operations can be replaced with fakes in
tests. This functional-core/imperative-shell approach keeps ordinary logic
easy to reason about without pretending the whole agent is pure.

### 🗃️ Treat model-response caching as a product choice

Caching a generated response trades freshness for reuse; it does not make the
underlying model call deterministic. If reuse is appropriate, a cache key
should account for every input that can change the result, including the
prompt and context, model identifier, and relevant generation settings.
Versioning and expiration policy then determine how long a cached answer
remains acceptable.

### 🛡️ Make retries safe at the effect boundary

A timeout does not prove that a remote operation never happened. Retrying a
generation request can repeat work and cost, and may return a different
answer. Deduplicating a logical request can prevent duplicate downstream
changes, but it cannot reverse a request or charge already accepted by an
external service. For workflows that span model calls and persistent writes,
record progress and partial outcomes; use compensating actions only where
they are meaningful and available.

## 🌐 Why “distributed function” is a useful description

An agent often behaves like a long-running remote function. The caller submits
a request, waits for work performed by a model and possibly other services,
and receives an outcome later. The work may outlive a process, emit
intermediate progress, or fail partway through.

That makes distributed-systems concerns part of agent design:

- ⏱️ **Timeouts and cancellation:** Define what the caller sees when work takes
  too long or is no longer needed.
- 🔁 **Retries and duplicate delivery:** Decide whether to retry, and protect
  state-changing operations from accidental repetition.
- 💾 **Persistence:** Save enough execution state to resume work when a process
  or connection disappears.
- 🧵 **Concurrency:** Isolate per-invocation context and coordinate shared
  resources.
- 🔎 **Observability:** Track inputs, model and tool calls, progress, effects, and
  final outcomes so a run can be understood.

The function abstraction remains useful even when execution is remote or
durable. A caller should not need to know whether an agent runs inline, in a
worker, or on another service in order to call it. The runtime can choose
those details while preserving a clear contract.

## 💾 Durable execution is a meeting point

Some agent runtimes, including Pi Durable, explore how to preserve and resume
agent work. Cloudflare Durable Objects offer a related server-side model in
which an addressable unit can handle events while retaining state. They are
not interchangeable abstractions, but both point toward an important design
idea: an agent can be represented as a callable unit whose execution and state
have a managed lifetime.

This perspective encourages us to separate the agent's interface from its
execution strategy. A function-like agent can be invoked synchronously for a
short task, dispatched to a worker for a longer one, or resumed from a
checkpoint after interruption. Durability then becomes a runtime property of
the invocation, rather than a special shape of agent that every caller must
understand.

## 🔌 A simpler integration boundary

If agents are exposed as functions, other software can use them through
ordinary composition. A workflow can call one agent, inspect its result, and
call another. A notebook, web application, or automation can invoke the same
agent through an adapter suited to that host. The host needs to understand the
agent's contract, not its internal prompt loop or orchestration framework.

This is also a practical way to extend an agent system:

1. Define the input and output types, including how failures are reported.
2. Declare the capabilities and external effects the agent may use.
3. Keep invocation-local context separate from durable memory and shared
   resources.
4. Choose an execution policy—inline, asynchronous, or durable—without
   changing the caller-facing contract.
5. Compose agents and ordinary functions using the same workflow mechanisms.

The `@agent` command described in `ai-agents-private/docs/agenten.md` is a
small example of this direction: a named callable can be invoked with prompt
text, and its result is made available to the surrounding notebook execution.
It presents an agent as something a program can call, rather than requiring a
separate agent-specific way to structure every task.

## 🖥️ Coding agents and their filesystem

A coding agent can often be understood as a function with access to a
filesystem:

```text
coding_agent(request, workspace) -> response + filesystem effects
```

The request and response are primarily text: instructions go in, and an
explanation, proposed changes, or a completion report comes out. The
filesystem is an important part of the execution environment, though. It is
an effectful capability, not merely an invisible implementation detail.
Making the workspace explicit helps callers reason about permissions,
isolation, persistence, and what changed during a run.

This description should not be mistaken for a limit on all agents. An agent
for images, audio, robotics, or data analysis may have rich structured or
multimodal inputs and outputs. The general function model accommodates those
types; text is common for coding agents, not a requirement of the abstraction.

## 🎯 The guiding principle

Treat an agent as a function at the boundary, and treat its execution as a
distributed, effectful process inside that boundary. This keeps the core
model simple while leaving room for the realities of GenAI: variable results,
external tools, long-running work, and persistent state.

For DataX.now, this is a useful reference point for agent integration. Agents
can be registered, called, composed, and adapted like other capabilities.
Their runtime may grow more sophisticated, but the basic contract remains
approachable: provide an input and context, execute within declared
capabilities, and return an outcome.
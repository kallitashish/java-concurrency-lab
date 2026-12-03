# Java Concurrency Lab

Hands-on experiments in Java concurrency, from fundamental correctness problems to production-oriented engineering trade-offs.

## Goals

- Reproduce concurrency failures **before** fixing them.
- Explain *why* a fix works using the Java Memory Model and happens-before relationships.
- Compare alternatives in terms of **safety, liveness, performance, and maintainability**.
- Progress from Java 8 fundamentals to Java 21/25 features, including virtual threads.

## Learning areas

| Area | Topics |
| --- | --- |
| Thread safety | Race conditions, atomicity, invariants, synchronization |
| Sharing state | Visibility, safe publication, immutability, object escape |
| Coordination | Locks, atomics, concurrent collections, cancellation, interruption |
| Engineering challenges | Concurrent cache, rate limiter, blocking queue, task scheduling |
| Modern Java | Virtual threads, structured concurrency, scoped values (where supported) |

## How experiments are documented

Each experiment should answer:

1. **Problem** — What behavior should be correct?
2. **Broken example** — How can the failure be reproduced? (Some races are nondeterministic.)
3. **Observation** — What actually happened, and under what conditions?
4. **Root cause** — Which atomicity, visibility, ordering, or liveness guarantee is missing?
5. **Fix** — What is the smallest correct change?
6. **Trade-offs** — What would be preferable in production, and why?

Code samples are intentionally small and independent. Broken examples are educational and **must not be copied into production systems**.

## Current focus: visibility and sharing objects

The first experiments explore stopping a worker thread using a shared boolean:

- A plain `boolean` has no cross-thread visibility guarantee without a happens-before relationship.
- A `volatile boolean` provides the needed visibility for a simple stop flag.
- `AtomicBoolean.get()` and `set()` provide volatile read/write semantics.
- Busy spinning is retained only to make the visibility experiment easy to observe; production cancellation normally uses interruption or blocking coordination.

Java 8 is sufficient for the foundational experiments. Modern Java exercises will be added separately as they are implemented.

## Repository organization

Experiments can be organized by concept, with package paths matching Java source directories. For example:

```text
src/
  ch3/
    visibilityfailure/
      VisibilityFailureFixByAtomicBoolean.java
```

Additional directories will be introduced as exercises are completed rather than creating empty placeholders.

## References

The foundational exercises are informed by *Java Concurrency in Practice* (Brian Goetz et al.), the Java Language Specification, and Java platform documentation. This repository contains independent learning implementations and explanations, **not reproduced book content**.

## Status

Work in progress — experiments and explanations are added incrementally.

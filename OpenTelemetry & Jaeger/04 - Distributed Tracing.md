---
title: 04 - Distributed Tracing
chapter: 4
section: Tracing
tags: [tracing, span, trace]
created: 2026-12-19
---

# 04 — Distributed Tracing

> [!abstract] Tracing
> Distributed tracing follows one logical request across processes and services.

## Trace and Span
A **Trace** is the end-to-end journey of an operation. A **Span** is a timed operation within that trace.

A span commonly contains a Trace ID, Span ID, optional Parent Span ID, operation name, start time, duration, attributes, events, and status.

```text
Trace: POST /orders
└── OMS server span
    ├── Validate order
    ├── HTTP client span: Investor API
    │   └── Investor API server span
    └── SQL client span: Save order
```

## Identifiers
- **Trace ID:** identifies the whole trace.
- **Span ID:** identifies one span.
- **Parent Span ID:** identifies the direct parent.

Identifiers support correlation; they are not secrets or authorization tokens.

## Latency
A parent span's duration often includes time spent in child operations. Do not add parent and child durations as independent elapsed time; that can double-count.

> [!warning] Incomplete traces
> Sampling, dropped telemetry, process crashes, and export failures can cause traces or spans to be missing.

---
**Next:** [[05 - Context Propagation]]

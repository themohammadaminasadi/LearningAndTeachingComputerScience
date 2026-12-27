---
title: 03 - Telemetry Signals
chapter: 3
section: Foundations
tags: [traces, metrics, logs]
created: 2026-12-19
---

# 03 — Telemetry Signals

> [!abstract] Foundations
> Traces, metrics, and logs describe different aspects of system behavior.

## Traces
A trace represents the journey of one operation through a system. It contains spans, which are timed units of work and their relationships. Use traces for request paths, dependency calls, latency breakdowns, and distributed failures.

## Metrics
Metrics are measurements recorded over time.

| Instrument | Meaning | Example |
|---|---|---|
| Counter | Increasing total | Orders submitted |
| UpDownCounter | Value can rise or fall | Active sessions |
| Histogram | Distribution of values | HTTP request duration |

In .NET, metric instruments are created with `System.Diagnostics.Metrics.Meter`.

## Logs
A log record describes an event at a point in time. OpenTelemetry can collect .NET `ILogger` records and export them. Logs can include trace context to connect an event to a trace.

## Choosing a signal

| Question | Useful signal |
|---|---|
| Is the service becoming slower? | Metric |
| Which dependency slowed this request? | Trace |
| What error message occurred? | Log |
| What happened during this particular failure? | Trace + Logs |

> [!warning] Metric cardinality
> Avoid unique order IDs, customer IDs, email addresses, and arbitrary URLs as metric attributes. They can create huge numbers of time series. Use traces or logs for request-specific details, subject to privacy rules.

## Jaeger
Jaeger is primarily a tracing backend. Do not assume it is also your metrics and logs backend.

---
**Next:** [[04 - Distributed Tracing]]

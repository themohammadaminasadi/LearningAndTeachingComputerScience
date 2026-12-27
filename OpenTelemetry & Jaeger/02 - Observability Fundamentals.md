---
title: 02 - Observability Fundamentals
chapter: 2
section: Foundations
tags: [observability, monitoring]
created: 2026-12-19
---

# 02 — Observability Fundamentals

> [!abstract] Foundations
> Observability is the ability to understand a system's internal state by examining the outputs it produces.

## Monitoring vs. Observability
Monitoring checks known conditions: availability, CPU usage, error rate, or latency thresholds. Observability helps investigate questions that were not anticipated when dashboards were designed.

They are complementary: monitoring detects symptoms; observability helps explain them.

## The common telemetry signals

| Signal | Describes | Typical question |
|---|---|---|
| Traces | A request's path and timing across components | Where was time spent? |
| Metrics | Numeric measurements aggregated over time | Is latency or error rate increasing? |
| Logs | Timestamped event records | What happened and why? |

These are often called the three pillars. Profiles and other diagnostic data can also be useful.

## Example investigation
A user says order submission is slow:
1. A metric shows increased latency on the order endpoint.
2. A trace shows most time was spent calling Investor API.
3. Correlated logs show a timeout during account eligibility validation.

> [!warning] Telemetry is not automatically an audit trail
> Operational telemetry is designed for diagnosis. Financial or compliance audit records may require separate durable storage, integrity, access, and retention controls.

## Important terms
- **Correlation:** connecting records about the same operation.
- **Cardinality:** number of distinct values an attribute can have.
- **Backend:** system that stores and queries telemetry.

---
**Next:** [[03 - Telemetry Signals]]

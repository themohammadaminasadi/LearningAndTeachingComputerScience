---
title: 11 - Jaeger Architecture and UI
chapter: 11
section: Jaeger
tags: [jaeger, ui, backend, storage]
created: 2026-12-19
---

# 11 — Jaeger Architecture and UI

> [!abstract] Jaeger
> Jaeger is an open-source distributed tracing backend for receiving, storing, querying, and visualizing traces.

## What Jaeger does
- Receives trace data.
- Writes spans to configured storage.
- Queries traces.
- Displays timelines, span hierarchies, and service relationships.

Jaeger is not the OpenTelemetry SDK and is not a general-purpose metrics/logs backend.

## Jaeger v2 and all-in-one
Jaeger v2 is built on the OpenTelemetry Collector framework. Its all-in-one mode combines receiving and query/UI roles. The default in-memory storage is for development and testing; data is lost after restart.

## Common ports

| Port | Purpose |
|---|---|
| `16686` | Jaeger UI |
| `4317` | OTLP/gRPC receiver |
| `4318` | OTLP/HTTP receiver |

## Inspect a trace
1. Open `http://localhost:16686`.
2. Select a service and time range.
3. Open a trace.
4. Inspect span hierarchy, duration, attributes, events, and errors.

## Version distinction
Jaeger v2 uses `jaegertracing/jaeger`. Older Jaeger v1 examples often use `jaegertracing/all-in-one`. Do not mix major-version configuration examples without checking compatibility.

> [!warning] Production storage
> In-memory all-in-one storage is volatile. Production requires persistent storage, capacity planning, access controls, retention, and backups.

---
**Next:** [[12 - ASP.NET Core Setup]]

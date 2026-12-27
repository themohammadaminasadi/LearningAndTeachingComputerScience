---
title: 01 - What is OpenTelemetry?
chapter: 1
section: Foundations
tags: [opentelemetry, foundations]
created: 2026-12-19
---

# 01 — What is OpenTelemetry?

> [!abstract] Foundations
> OpenTelemetry (OTel) is an open, vendor-neutral framework and set of standards for generating, collecting, processing, and exporting telemetry.

## Definition
OpenTelemetry provides APIs, SDKs, instrumentation libraries, semantic conventions, and OTLP. It standardizes how applications produce and transmit telemetry to observability backends.

**OpenTelemetry is not** a database, dashboard, or complete monitoring product. Jaeger, for example, is a backend that can receive and display traces.

## Why it exists
Without a common standard, applications can become tightly coupled to one monitoring vendor's SDK and data model. OpenTelemetry allows application code to remain vendor-neutral while exporters or a Collector route data to different backends.

## Main building blocks

| Building block | Responsibility |
|---|---|
| API | Types used by application and library code |
| SDK | Records, samples, processes, and exports telemetry |
| Instrumentation | Captures telemetry from frameworks, libraries, or custom code |
| Semantic conventions | Standard names and meanings for attributes |
| OTLP | OpenTelemetry Protocol for data transport |
| Collector | Optional service for receiving, processing, and forwarding telemetry |
| Backend | Stores and visualizes telemetry |

## Typical flow
```text
Application → Instrumentation → OpenTelemetry SDK
            → OTLP Exporter → (Collector) → Backend → UI
```

## Why it matters
A request can travel through multiple APIs, HTTP clients, message brokers, and databases. OpenTelemetry provides a consistent way to connect these operations and investigate where time and failures occur.

> [!tip] Start with traces
> Learn request tracing first, then add metrics and logs and correlate them when useful.

## References
- [OpenTelemetry overview](https://opentelemetry.io/docs/what-is-opentelemetry/)
- [.NET observability](https://learn.microsoft.com/dotnet/core/diagnostics/observability-with-otel)

---
**Next:** [[02 - Observability Fundamentals]]

---
title: 10 - OpenTelemetry Collector
chapter: 10
section: Architecture
tags: [collector, receiver, processor, pipeline]
created: 2026-12-19
---

# 10 — OpenTelemetry Collector

> [!abstract] Architecture
> The Collector is a vendor-neutral service that receives, processes, and exports telemetry.

## Pipeline components

| Component | Responsibility |
|---|---|
| Receiver | Accepts telemetry |
| Processor | Batches, filters, samples, or enriches telemetry |
| Exporter | Sends telemetry to a destination |
| Connector | Connects pipelines when needed |

```text
Application → Receiver → Processor(s) → Exporter → Backend
```

## Why use it?
A Collector can centralize export configuration, route data to multiple destinations, batch and filter data, and keep backend credentials out of application processes.

## Collector vs. Jaeger
The OpenTelemetry Collector is a general telemetry pipeline for traces, metrics, and logs when configured with suitable components. Jaeger is primarily a tracing backend. Jaeger v2 is built on the OpenTelemetry Collector framework and includes Jaeger-specific storage and query components.

A separate Collector is optional for a simple local .NET-to-Jaeger setup, but useful for advanced routing and processing.

---
**Next:** [[11 - Jaeger Architecture and UI]]

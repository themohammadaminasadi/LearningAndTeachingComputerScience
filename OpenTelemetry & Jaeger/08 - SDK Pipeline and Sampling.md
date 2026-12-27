---
title: 08 - SDK Pipeline and Sampling
chapter: 8
section: Architecture
tags: [sdk, sampling, resource, processor]
created: 2026-12-19
---

# 08 — SDK Pipeline and Sampling

> [!abstract] Architecture
> The SDK controls what telemetry is recorded, how it is processed, and how it is exported.

## Resource
A Resource describes the entity producing telemetry. Common attributes include `service.name`, `service.version`, and deployment environment. Give each independently deployed service a stable service name.

## Providers
- TracerProvider manages tracing.
- MeterProvider manages metrics.
- LoggerProvider manages log records.

## Processors
Processors act between recording and export. A batch processor buffers and exports telemetry in groups to reduce network overhead. Other processors can filter or enrich data.

## Sampling
Sampling chooses which traces are recorded or exported.

| Strategy | Behavior |
|---|---|
| AlwaysOn | Record all eligible traces |
| AlwaysOff | Record none |
| ParentBased | Follow the parent sampling decision |
| TraceIdRatioBased | Sample using a trace-ID ratio |

**Head sampling** decides near the beginning of a trace. **Tail sampling** decides after spans reach a Collector and can consider the completed trace; it requires suitable buffering and Collector configuration.

> [!warning] Consistency
> Distributed services should propagate sampling decisions. Independent conflicting decisions can create incomplete traces.

---
**Next:** [[09 - OTLP and Exporters]]

---
title: OpenTelemetry & Jaeger
section: Meta
tags:
  - opentelemetry
  - jaeger
  - index
created: 2026-12-19
---
---

title: OpenTelemetry & Jaeger
description: A comprehensive learning path covering Observability, OpenTelemetry, Distributed Tracing, Metrics, Logs, .NET instrumentation, OTLP, OpenTelemetry Collector, Jaeger, Docker and real-world ASP.NET Core implementations.
tags:

- opentelemetry

- jaeger

- observability

- distributed-tracing

- dotnet
    created: 2026-12-19


---

> [!abstract]
> A complete, chapter-by-chapter reference to understanding, implementing and operating modern observability solutions using OpenTelemetry and Jaeger in distributed .NET applications.

# OpenTelemetry & Jaeger

Observability is an essential part of modern software engineering. As applications evolve from simple monolithic systems into distributed architectures, understanding what happens inside an application becomes increasingly important.

This learning path explains the concepts, architecture, tools and practical techniques required to observe, monitor, troubleshoot and understand distributed applications.

It starts with the fundamentals of observability and telemetry, continues through OpenTelemetry architecture and instrumentation, and explores Jaeger as a distributed tracing backend.

The practical chapters focus on .NET, ASP.NET Core, Docker Compose and real-world distributed application scenarios.

## Learning Objectives

After completing this learning path, you should be able to:

- Understand observability and its differences from traditional monitoring.

- Explain the three main telemetry signals: Traces, Metrics and Logs.

- Understand distributed tracing and context propagation.

- Describe the architecture and components of OpenTelemetry.

- Configure OpenTelemetry in .NET and ASP.NET Core applications.

- Create custom activities, spans, attributes and metrics.

- Understand sampling, exporters and OTLP.

- Deploy and configure OpenTelemetry Collector.

- Understand Jaeger architecture and analyze distributed traces.

- Integrate OpenTelemetry and Jaeger into Docker-based environments.

- Troubleshoot distributed applications using telemetry data.

- Apply observability principles to real-world distributed systems.


## Learning Path

### 01 — Foundations

|Chapter|Topic|
|---|---|
|01|[[01 - What is OpenTelemetry?]]|
|02|[[02 - Observability Fundamentals]]|
|03|[[03 - Telemetry Signals]]|
|04|[[04 - Distributed Tracing]]|
|05|[[05 - Context Propagation]]|

### 02 — OpenTelemetry Architecture

|Chapter|Topic|
|---|---|
|06|[[06 - .NET Diagnostics APIs]]|
|07|[[07 - Instrumentation]]|
|08|[[08 - SDK Pipeline and Sampling]]|
|09|[[09 - OTLP and Exporters]]|
|10|[[10 - OpenTelemetry Collector]]|

### 03 — Jaeger

|Chapter|Topic|
|---|---|
|11|[[11 - Jaeger Architecture and UI]]|

### 04 — .NET Implementation

|Chapter|Topic|
|---|---|
|12|[[12 - ASP.NET Core Setup]]|
|13|[[13 - Custom Spans and Attributes]]|

### 05 — Docker and Practical Integration

|Chapter|Topic|
|---|---|
|14|[[14 - Docker Compose Lab]]|

### 06 — Production and Real-World Applications

|Chapter|Topic|
|---|---|
|15|[[15 - Troubleshooting and Production]]|
|16|[[16 - BrokeragePlatform Case Study]]|

## Prerequisites

The following knowledge is recommended before starting:

- Basic C# and .NET programming.

- ASP.NET Core Web API fundamentals.

- Dependency Injection and application configuration.

- HTTP and REST API concepts.

- Basic Docker and Docker Compose knowledge.

- Basic understanding of distributed systems.


You do not need previous experience with OpenTelemetry or Jaeger.

## Technology Stack

|Technology|Purpose|
|---|---|
|OpenTelemetry|Vendor-neutral observability framework|
|.NET|Application runtime and diagnostics|
|ASP.NET Core|Web API instrumentation|
|Jaeger|Distributed tracing backend and visualization|
|OpenTelemetry Collector|Telemetry collection and processing|
|OTLP|Telemetry transport protocol|
|Docker Compose|Local infrastructure orchestration|
|SQL Server|Database instrumentation examples|

## Official Documentation

- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)

- [OpenTelemetry .NET Documentation](https://opentelemetry.io/docs/languages/dotnet/)

- [.NET Observability with OpenTelemetry](https://learn.microsoft.com/dotnet/core/diagnostics/observability-with-otel)

- [Jaeger Documentation](https://www.jaegertracing.io/docs/)

- [Jaeger v2 Architecture](https://www.jaegertracing.io/docs/2.23/architecture/)


## Version and Compatibility Notes

Jaeger v2 uses the `jaegertracing/jaeger` container image and is based on the OpenTelemetry Collector architecture.

Older Jaeger v1 tutorials may use `jaegertracing/all-in-one`.

The all-in-one configuration is convenient for local development and learning. Production deployments require appropriate storage, retention, security, scaling and operational configurations.

Jaeger primarily focuses on distributed tracing. For complete observability, it can be used alongside other systems for metrics and logs.

---

**Style:** [[Style Snippet]]
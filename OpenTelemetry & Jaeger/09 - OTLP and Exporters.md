---
title: 09 - OTLP and Exporters
chapter: 9
section: Architecture
tags: [otlp, exporter, grpc, http]
created: 2026-12-19
---

# 09 — OTLP and Exporters

> [!abstract] Architecture
> OTLP is the vendor-neutral protocol commonly used to transport OpenTelemetry data.

## Exporter
An exporter sends telemetry from an SDK or Collector to a destination. It is not the storage backend itself.

## OTLP transports and ports
- OTLP/gRPC commonly uses port `4317`.
- OTLP/HTTP commonly uses port `4318`.
- HTTP signal paths commonly include `/v1/traces`, `/v1/metrics`, and `/v1/logs`.

## .NET package and example
```bash
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
```

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter());
```

Common environment variables:
```text
OTEL_SERVICE_NAME=BrokeragePlatform.OMS
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```

## Docker networking
From the host, `localhost:4317` can reach a published Jaeger port. From another container, use the Compose service DNS name, for example `http://jaeger:4317`.

> [!warning] Container localhost
> Inside a container, localhost refers to that same container, not another container.

---
**Next:** [[10 - OpenTelemetry Collector]]

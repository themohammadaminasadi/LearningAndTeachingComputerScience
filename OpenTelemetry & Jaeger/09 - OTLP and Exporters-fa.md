---
title: 09 - OTLP and Exporters-fa
chapter: 9
section: Architecture
tags: [otlp, exporter, grpc, http, persian]
created: 2026-12-19
---

# 09 — OTLP و Exporterها

> [!abstract] معماری
> OTLP پروتکل مستقل از Vendor است که معمولاً برای انتقال داده OpenTelemetry استفاده می‌شود.

## Exporter
Exporter داده Telemetry را از SDK یا Collector به مقصد می‌فرستد. Exporter خودش Backend ذخیره‌سازی نیست.

## Transport و Portهای OTLP
- OTLP/gRPC معمولاً از Port `4317` استفاده می‌کند.
- OTLP/HTTP معمولاً از Port `4318` استفاده می‌کند.
- مسیرهای HTTP برای Signalها معمولاً شامل `/v1/traces`، `/v1/metrics` و `/v1/logs` هستند.

## Package و مثال .NET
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

Environment Variableهای رایج:
```text
OTEL_SERVICE_NAME=BrokeragePlatform.OMS
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```

## شبکه Docker
از Host، مقدار `localhost:4317` می‌تواند به Port منتشرشده Jaeger برسد. از Container دیگر باید از نام DNS سرویس Compose استفاده کنید؛ مثلاً `http://jaeger:4317`.

> [!warning] localhost در Container
> داخل یک Container، localhost به همان Container اشاره می‌کند، نه Container دیگر.

---
**بعدی:** [[10 - OpenTelemetry Collector-fa]]

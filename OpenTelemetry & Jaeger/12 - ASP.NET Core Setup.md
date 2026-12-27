---
title: 12 - ASP.NET Core Setup
chapter: 12
section: .NET
tags: [aspnetcore, dotnet, setup, otlp]
created: 2026-12-19
---

# 12 — ASP.NET Core Setup

> [!abstract] .NET
> Configure tracing in ASP.NET Core and export spans through OTLP.

## Packages
```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
```
Use compatible stable package versions for your target framework.

## Program.cs
```csharp
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);

var serviceName = builder.Configuration["OTEL_SERVICE_NAME"]
                  ?? builder.Environment.ApplicationName;

builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService(serviceName: serviceName))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter());

var app = builder.Build();
app.MapGet("/", () => "OpenTelemetry is running.");
app.Run();
```

This enables incoming ASP.NET Core and outgoing HttpClient tracing. It does not automatically instrument every database or messaging library.

## Environment
```text
OTEL_SERVICE_NAME=BrokeragePlatform.OMS
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```
For an API container sharing a Compose network with Jaeger, use `http://jaeger:4317`.

## Verify
Start Jaeger, start the API, call an endpoint, then search for the configured service name in Jaeger UI.

> [!warning] A successful API response does not prove export succeeded
> Check exporter logs, endpoint reachability, protocol, service name, and receiver configuration.

---
**Next:** [[13 - Custom Spans and Attributes]]

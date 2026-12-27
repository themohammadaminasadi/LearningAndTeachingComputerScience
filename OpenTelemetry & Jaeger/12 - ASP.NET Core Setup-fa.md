---
title: 12 - ASP.NET Core Setup-fa
chapter: 12
section: .NET
tags: [aspnetcore, dotnet, setup, otlp, persian]
created: 2026-12-19
---

# 12 — راه‌اندازی در ASP.NET Core

> [!abstract] .NET
> در این فصل Tracing را در ASP.NET Core تنظیم می‌کنیم و Spanها را با OTLP ارسال می‌کنیم.

## Packageها
```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
```
از نسخه‌های Stable و سازگار با Target Framework استفاده کنید.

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

این کد Tracing درخواست‌های ورودی ASP.NET Core و درخواست‌های خروجی HttpClient را فعال می‌کند. تمام کتابخانه‌های Database و Messaging به‌صورت خودکار Instrument نمی‌شوند.

## Environment
```text
OTEL_SERVICE_NAME=BrokeragePlatform.OMS
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```
برای APIای که در Container و در شبکه مشترک Compose با Jaeger اجرا می‌شود، از `http://jaeger:4317` استفاده کنید.

## بررسی
Jaeger را اجرا کنید، API را بالا بیاورید، یک Endpoint را فراخوانی کنید و سپس نام Service تنظیم‌شده را در Jaeger UI جست‌وجو کنید.

> [!warning] پاسخ موفق API اثبات موفقیت Export نیست
> Logهای Exporter، دسترسی Endpoint، Protocol، نام Service و تنظیمات Receiver را بررسی کنید.

---
**بعدی:** [[13 - Custom Spans and Attributes-fa]]

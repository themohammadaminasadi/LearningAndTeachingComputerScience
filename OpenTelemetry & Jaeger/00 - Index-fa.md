---
title: OpenTelemetry & Jaeger
section: Meta
tags:
  - opentelemetry
  - jaeger
  - index
  - persian
created: 2026-12-19
---

# OpenTelemetry و Jaeger

> [!abstract] مسیر یادگیری
> راهنمای دوزبانه Observability با OpenTelemetry، .NET، ASP.NET Core، Docker و Jaeger.

## فصل‌ها
1. [[01 - What is OpenTelemetry?-fa]]
2. [[02 - Observability Fundamentals-fa]]
3. [[03 - Telemetry Signals-fa]]
4. [[04 - Distributed Tracing-fa]]
5. [[05 - Context Propagation-fa]]
6. [[06 - .NET Diagnostics APIs-fa]]
7. [[07 - Instrumentation-fa]]
8. [[08 - SDK Pipeline and Sampling-fa]]
9. [[09 - OTLP and Exporters-fa]]
10. [[10 - OpenTelemetry Collector-fa]]
11. [[11 - Jaeger Architecture and UI-fa]]
12. [[12 - ASP.NET Core Setup-fa]]
13. [[13 - Custom Spans and Attributes-fa]]
14. [[14 - Docker Compose Lab-fa]]
15. [[15 - Troubleshooting and Production-fa]]
16. [[16 - BrokeragePlatform Case Study-fa]]

## منابع رسمی
- [مستندات OpenTelemetry](https://opentelemetry.io/docs/)
- [مستندات OpenTelemetry برای .NET](https://opentelemetry.io/docs/languages/dotnet/)
- [.NET observability](https://learn.microsoft.com/dotnet/core/diagnostics/observability-with-otel)
- [مستندات Jaeger](https://www.jaegertracing.io/docs/)
- [معماری Jaeger v2](https://www.jaegertracing.io/docs/2.23/architecture/)

## نکات نسخه‌ای
Jaeger v2 از `jaegertracing/jaeger` استفاده می‌کند؛ آموزش‌های قدیمی v1 ممکن است `jaegertracing/all-in-one` داشته باشند. راه‌اندازی All-in-one با Storage از نوع In-memory برای توسعه محلی است، نه ذخیره‌سازی پایدار Production. Jaeger در درجه اول Backend مربوط به Trace است.

---
**استایل:** [[Style Snippet-fa]]

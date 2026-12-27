---
title: 03 - Telemetry Signals-fa
chapter: 3
section: Foundations
tags: [traces, metrics, logs, persian]
created: 2026-12-19
---

# 03 — Signalهای Telemetry

> [!abstract] مبانی
> Trace، Metric و Log جنبه‌های متفاوت رفتار سیستم را توصیف می‌کنند.

## Trace
یک Trace مسیر یک عملیات را در سیستم نشان می‌دهد. Trace شامل Spanهایی است که واحدهای کاری زمان‌دار و روابط بین آن‌ها را نمایش می‌دهند. از Trace برای بررسی مسیر درخواست، فراخوانی Dependency، تقسیم Latency و خطاهای توزیع‌شده استفاده می‌کنیم.

## Metric
Metric اندازه‌گیری‌ای است که در طول زمان ثبت می‌شود.

| Instrument | مفهوم | مثال |
|---|---|---|
| Counter | مقدار تجمعی افزایشی | تعداد سفارش‌های ثبت‌شده |
| UpDownCounter | مقداری که افزایش یا کاهش می‌یابد | Sessionهای فعال |
| Histogram | توزیع مقادیر | مدت درخواست HTTP |

در .NET، Instrumentهای Metric با `System.Diagnostics.Metrics.Meter` ساخته می‌شوند.

## Log
یک Log Record رویدادی را در یک زمان مشخص توصیف می‌کند. OpenTelemetry می‌تواند رکوردهای `ILogger` در .NET را جمع‌آوری و ارسال کند. Log می‌تواند Trace Context داشته باشد تا به Trace مربوط متصل شود.

## انتخاب Signal

| پرسش | Signal مفید |
|---|---|
| آیا سرویس کندتر شده است؟ | Metric |
| کدام Dependency درخواست را کند کرده؟ | Trace |
| چه پیام خطایی رخ داده؟ | Log |
| در این خطای مشخص چه اتفاقی افتاده؟ | Trace + Logs |

> [!warning] Cardinality در Metric
> شناسه سفارش، مشتری، ایمیل و URL دلخواه را به‌عنوان Metric Attribute استفاده نکنید. این کار می‌تواند تعداد بسیار زیادی Time Series ایجاد کند. جزئیات مختص درخواست را با رعایت حریم خصوصی در Trace یا Log قرار دهید.

## Jaeger
Jaeger در درجه اول Backend مربوط به Tracing است. فرض نکنید Backend مربوط به Metric و Log نیز هست.

---
**بعدی:** [[04 - Distributed Tracing-fa]]

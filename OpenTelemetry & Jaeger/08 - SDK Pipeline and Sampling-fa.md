---
title: 08 - SDK Pipeline and Sampling-fa
chapter: 8
section: Architecture
tags: [sdk, sampling, resource, processor, persian]
created: 2026-12-19
---

# 08 — Pipeline مربوط به SDK و Sampling

> [!abstract] معماری
> SDK تعیین می‌کند چه Telemetryای ثبت، چگونه پردازش و چگونه ارسال شود.

## Resource
Resource موجودیت تولیدکننده Telemetry را توصیف می‌کند. Attributeهای رایج شامل `service.name`، `service.version` و محیط Deployment هستند. برای هر سرویس مستقلاً Deployشده یک نام پایدار تعیین کنید.

## Providerها
- TracerProvider مدیریت Tracing را بر عهده دارد.
- MeterProvider مدیریت Metricها را بر عهده دارد.
- LoggerProvider مدیریت Log Recordها را بر عهده دارد.

## Processor
Processor بین ثبت و Export عمل می‌کند. Batch Processor داده را موقتاً نگه می‌دارد و گروهی ارسال می‌کند تا سربار شبکه کم شود. Processorهای دیگر می‌توانند داده را فیلتر یا غنی کنند.

## Sampling
Sampling انتخاب می‌کند کدام Traceها ثبت یا ارسال شوند.

| روش | رفتار |
|---|---|
| AlwaysOn | ثبت تمام Traceهای واجد شرایط |
| AlwaysOff | ثبت هیچ Trace |
| ParentBased | پیروی از تصمیم Parent |
| TraceIdRatioBased | نمونه‌گیری بر اساس نسبت Trace ID |

**Head Sampling** نزدیک ابتدای Trace تصمیم می‌گیرد. **Tail Sampling** پس از رسیدن Spanها به Collector تصمیم می‌گیرد و می‌تواند Trace کامل را بررسی کند؛ این روش به Buffering و تنظیم Collector نیاز دارد.

> [!warning] سازگاری
> سرویس‌های توزیع‌شده باید تصمیم Sampling را منتقل کنند. تصمیم‌های مستقل و متناقض ممکن است Trace ناقص ایجاد کنند.

---
**بعدی:** [[09 - OTLP and Exporters-fa]]

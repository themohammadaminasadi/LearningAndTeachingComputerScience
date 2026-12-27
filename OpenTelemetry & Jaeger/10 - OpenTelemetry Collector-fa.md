---
title: 10 - OpenTelemetry Collector-fa
chapter: 10
section: Architecture
tags: [collector, receiver, processor, pipeline, persian]
created: 2026-12-19
---

# 10 — OpenTelemetry Collector

> [!abstract] معماری
> Collector سرویسی مستقل از Vendor است که Telemetry را دریافت، پردازش و ارسال می‌کند.

## اجزای Pipeline

| جزء | مسئولیت |
|---|---|
| Receiver | دریافت Telemetry |
| Processor | Batch، Filter، Sampling یا غنی‌سازی داده |
| Exporter | ارسال داده به مقصد |
| Connector | اتصال Pipelineها در صورت نیاز |

```text
Application → Receiver → Processor(s) → Exporter → Backend
```

## چرا از آن استفاده کنیم؟
Collector می‌تواند تنظیمات Export را متمرکز کند، داده را به چند مقصد بفرستد، آن را Batch و Filter کند و Credentialهای Backend را از Process برنامه خارج نگه دارد.

## تفاوت Collector و Jaeger
OpenTelemetry Collector یک Pipeline عمومی برای Trace، Metric و Log است؛ البته به شرط پیکربندی اجزای مناسب. Jaeger در درجه اول Backend مربوط به Tracing است. Jaeger v2 بر پایه چارچوب OpenTelemetry Collector ساخته شده و اجزای اختصاصی Storage و Query خود را دارد.

برای اتصال ساده .NET به Jaeger در محیط محلی، Collector جداگانه اختیاری است؛ اما برای Routing و پردازش پیشرفته مفید خواهد بود.

---
**بعدی:** [[11 - Jaeger Architecture and UI-fa]]

---
title: 01 - What is OpenTelemetry?-fa
chapter: 1
section: Foundations
tags: [opentelemetry, foundations, persian]
created: 2026-12-19
---

# 01 — OpenTelemetry چیست؟

> [!abstract] مبانی
> OpenTelemetry یا OTel مجموعه‌ای از استانداردها و ابزارهای متن‌باز و مستقل از Vendor برای تولید، جمع‌آوری، پردازش و ارسال داده‌های Telemetry است.

## تعریف
OpenTelemetry شامل API، SDK، کتابخانه‌های Instrumentation، قراردادهای معنایی (Semantic Conventions) و پروتکل OTLP است. این مجموعه روش تولید و انتقال داده‌های تله‌متری از برنامه به Backendهای مشاهده‌پذیری را استاندارد می‌کند.

**OpenTelemetry خودش** پایگاه داده، داشبورد یا محصول کامل Monitoring نیست. برای مثال Jaeger یک Backend است که می‌تواند Traceها را دریافت و نمایش دهد.

## چرا به وجود آمده است؟
بدون استاندارد مشترک، برنامه ممکن است به SDK و مدل داده اختصاصی یک شرکت مانیتورینگ وابسته شود. OpenTelemetry کمک می‌کند کد برنامه مستقل از Vendor باقی بماند و Exporter یا Collector داده را به Backendهای مختلف هدایت کند.

## اجزای اصلی

| جزء | مسئولیت |
|---|---|
| API | انواعی که کد برنامه و کتابخانه‌ها استفاده می‌کنند |
| SDK | ثبت، Sampling، پردازش و ارسال Telemetry |
| Instrumentation | جمع‌آوری داده از Framework، کتابخانه یا کد سفارشی |
| Semantic Conventions | نام و معنای استاندارد Attributeها |
| OTLP | پروتکل انتقال داده OpenTelemetry |
| Collector | سرویس اختیاری برای دریافت، پردازش و ارسال Telemetry |
| Backend | ذخیره‌سازی و نمایش داده‌ها |

## جریان معمول
```text
Application → Instrumentation → OpenTelemetry SDK
            → OTLP Exporter → (Collector) → Backend → UI
```

## اهمیت آن
یک درخواست ممکن است از چند API، HTTP Client، Message Broker و Database عبور کند. OpenTelemetry روش یکسانی برای مرتبط‌کردن این عملیات فراهم می‌کند تا بتوان زمان صرف‌شده و محل خطا را بررسی کرد.

> [!tip] با Trace شروع کنید
> ابتدا Tracing مسیر درخواست را یاد بگیرید؛ سپس Metrics و Logs را اضافه و در صورت نیاز با هم مرتبط کنید.

## منابع
- [معرفی OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/)
- [.NET observability](https://learn.microsoft.com/dotnet/core/diagnostics/observability-with-otel)

---
**بعدی:** [[02 - Observability Fundamentals-fa]]

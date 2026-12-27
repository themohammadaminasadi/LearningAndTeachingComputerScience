---
title: 11 - Jaeger Architecture and UI-fa
chapter: 11
section: Jaeger
tags: [jaeger, ui, backend, storage, persian]
created: 2026-12-19
---

# 11 — معماری و رابط Jaeger

> [!abstract] Jaeger
> Jaeger یک Backend متن‌باز Distributed Tracing برای دریافت، ذخیره، جست‌وجو و نمایش Trace است.

## Jaeger چه کاری انجام می‌دهد؟
- داده Trace را دریافت می‌کند.
- Spanها را در Storage تنظیم‌شده می‌نویسد.
- Traceها را جست‌وجو می‌کند.
- Timeline، سلسله‌مراتب Span و ارتباط Serviceها را نمایش می‌دهد.

Jaeger نه OpenTelemetry SDK است و نه Backend عمومی Metric و Log.

## Jaeger v2 و All-in-one
Jaeger v2 بر پایه چارچوب OpenTelemetry Collector ساخته شده است. حالت All-in-one نقش دریافت داده و Query/UI را ترکیب می‌کند. Storage پیش‌فرض In-memory برای توسعه و آزمایش است و پس از Restart داده‌ها از بین می‌روند.

## Portهای رایج

| Port | کاربرد |
|---|---|
| `16686` | رابط Jaeger |
| `4317` | دریافت OTLP/gRPC |
| `4318` | دریافت OTLP/HTTP |

## بررسی یک Trace
1. آدرس `http://localhost:16686` را باز کنید.
2. Service و بازه زمانی را انتخاب کنید.
3. یک Trace را باز کنید.
4. سلسله‌مراتب Span، مدت اجرا، Attribute، Event و خطا را بررسی کنید.

## تفاوت نسخه‌ها
Jaeger v2 از `jaegertracing/jaeger` استفاده می‌کند. مثال‌های قدیمی Jaeger v1 اغلب از `jaegertracing/all-in-one` استفاده می‌کنند. تنظیمات Major Versionهای مختلف را بدون بررسی سازگاری ترکیب نکنید.

> [!warning] Storage در Production
> Storage از نوع In-memory در All-in-one پایدار نیست. Production به Storage پایدار، برنامه ظرفیت، کنترل دسترسی، Retention و Backup نیاز دارد.

---
**بعدی:** [[12 - ASP.NET Core Setup-fa]]

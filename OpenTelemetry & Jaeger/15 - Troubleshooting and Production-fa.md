---
title: 15 - Troubleshooting and Production-fa
chapter: 15
section: Operations
tags: [troubleshooting, production, security, persian]
created: 2026-12-19
---

# 15 — عیب‌یابی و Production

> [!abstract] عملیات
> هر مرحله از Pipeline تله‌متری را جداگانه عیب‌یابی کنید و برای Production امنیت، هزینه و قابلیت اطمینان را در نظر بگیرید.

## هیچ Serviceای در Jaeger نیست
بررسی کنید:
- API درخواست دریافت می‌کند و Tracing فعال است.
- OTLP Exporter پیکربندی شده است.
- Endpoint از Host یا Container برنامه قابل دسترسی است.
- Protocol با Receiver مطابقت دارد.
- OTLP Receiver در Jaeger فعال است.
- داده توسط Sampling یا Filter حذف نشده است.

## Spanهای توزیع‌شده ناقص هستند
Context Propagation در مرز HTTP یا Messaging را بررسی کنید. مطمئن شوید Instrumentation در هر دو سرویس فعال است و Header یا Metadata پیام حذف نمی‌شود.

## Span سفارشی دیده نمی‌شود
تطابق نام ActivitySource با `.AddSource()`، اجرای مسیر کد، فعال بودن Provider و Dispose شدن Activity را بررسی کنید.

## چک‌لیست Production
- نام Service، نسخه و محیط پایدار.
- Sampling متناسب با ترافیک، هزینه و نیاز عیب‌یابی.
- تنظیم Batch و Timeout.
- عدم ثبت Credential، Token یا Payload حساس.
- TLS، Authentication و کنترل دسترسی در مرزهای اعتماد.
- Storage پایدار، Retention، Backup و برنامه ظرفیت.
- خطای Export نباید برای مدت نامحدود درخواست Business را متوقف کند.

> [!warning] Telemetry بیشتر همیشه بهتر نیست
> Span، Attribute و Log بیش از حد هزینه را افزایش می‌دهند و ممکن است اطلاعات حساس را افشا کنند. Storage از نوع In-memory در Jaeger برای Production مناسب نیست.

---
**بعدی:** [[16 - BrokeragePlatform Case Study-fa]]

---
title: 07 - Instrumentation-fa
chapter: 7
section: .NET
tags: [instrumentation, automatic, manual, persian]
created: 2026-12-19
---

# 07 — Instrumentation

> [!abstract] .NET
> Instrumentation داده Telemetry را از Framework، کتابخانه و کد برنامه تولید یا جمع‌آوری می‌کند.

## Automatic Instrumentation
Packageهای Instrumentation پشتیبانی‌شده می‌توانند برای عملیات رایج Telemetry تولید کنند:
- درخواست‌های ورودی ASP.NET Core
- فراخوانی‌های خروجی `HttpClient`
- عملیات کتابخانه‌های Database پشتیبانی‌شده

میزان پوشش به Package، نسخه و تنظیمات وابسته است.

## Manual Instrumentation
برای عملیات تجاری‌ای که Framework شناختی از آن‌ها ندارد Span سفارشی ایجاد کنید؛ مانند اعتبارسنجی سفارش، بررسی صلاحیت حساب یا محاسبه کارمزد.

برای Span از `ActivitySource` و برای Metric سفارشی از `Meter` استفاده کنید.

## چهار مفهوم متفاوت
- Instrumentation داده Telemetry را ایجاد یا جمع‌آوری می‌کند.
- API انواع لازم برای توصیف Telemetry را ارائه می‌دهد.
- SDK داده را ثبت، Sample و پردازش می‌کند.
- Exporter داده را به مقصد می‌فرستد.

> [!warning] داده حساس
> هرگز Password، Access Token، اطلاعات کامل پرداخت یا داده شخصی غیرضروری را در Span Attribute یا Log قرار ندهید.

---
**بعدی:** [[08 - SDK Pipeline and Sampling-fa]]

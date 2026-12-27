---
title: 05 - Context Propagation-fa
chapter: 5
section: Tracing
tags: [trace-context, propagation, w3c, persian]
created: 2026-12-19
---

# 05 — Context Propagation

> [!abstract] Tracing
> Context Propagation هویت Trace را از مرز Processها و شبکه عبور می‌دهد.

وقتی Service A سرویس B را فراخوانی می‌کند، سرویس B باید بداند عملیاتش متعلق به همان Trace است. Propagator اطلاعات Context را در درخواست خروجی قرار می‌دهد و از درخواست ورودی استخراج می‌کند.

## W3C Trace Context
Headerهای رایج:
- `traceparent`: شامل Version، Trace ID، Parent Span ID و Trace Flags.
- `tracestate`: وضعیت اختیاری و اختصاصی Vendor.

ساختار ساده‌شده:

```text
00-<trace-id>-<parent-id>-<trace-flags>
```

در کد معمول برنامه این Headerها را دستی تولید یا Parse نکنید. اجازه دهید Propagator و Instrumentation تنظیم‌شده این کار را انجام دهند.

## HTTP و Messaging
Instrumentation مربوط به ASP.NET Core و `HttpClient` در صورت پیکربندی صحیح می‌تواند Context را منتقل کند. Integrationهای Messaging معمولاً Context را در Header پیام قرار می‌دهند و Consumer آن را استخراج می‌کند.

> [!warning] مرز امنیتی
> Trace Header ورودی از بیرون می‌آید. هرگز از Trace Context به‌عنوان مدرک هویت، مجوز یا عضویت Tenant استفاده نکنید.

---
**بعدی:** [[06 - .NET Diagnostics APIs-fa]]

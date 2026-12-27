---
title: 04 - Distributed Tracing-fa
chapter: 4
section: Tracing
tags: [tracing, span, trace, persian]
created: 2026-12-19
---

# 04 — Distributed Tracing

> [!abstract] Tracing
> Distributed Tracing مسیر یک درخواست منطقی را در Processها و Serviceهای مختلف دنبال می‌کند.

## Trace و Span
یک **Trace** مسیر End-to-End یک عملیات است. یک **Span** عملیات زمان‌دار مشخصی درون آن Trace است.

یک Span معمولاً Trace ID، Span ID، Parent Span ID اختیاری، نام عملیات، زمان شروع، مدت اجرا، Attribute، Event و Status دارد.

```text
Trace: POST /orders
└── OMS server span
    ├── Validate order
    ├── HTTP client span: Investor API
    │   └── Investor API server span
    └── SQL client span: Save order
```

## شناسه‌ها
- **Trace ID:** شناسه کل Trace.
- **Span ID:** شناسه یک Span.
- **Parent Span ID:** شناسه والد مستقیم.

این شناسه‌ها برای Correlation هستند؛ Secret یا Token احراز هویت نیستند.

## Latency
مدت Parent Span معمولاً زمان عملیات فرزند را نیز در بر می‌گیرد. مدت Parent و Child را به‌عنوان زمان مستقل با هم جمع نکنید؛ چون ممکن است زمان را دوبار حساب کنید.

> [!warning] Trace ناقص
> Sampling، حذف Telemetry، Crash شدن Process و خطای Export ممکن است باعث شوند Trace یا Spanهایی وجود نداشته باشند.

---
**بعدی:** [[05 - Context Propagation-fa]]

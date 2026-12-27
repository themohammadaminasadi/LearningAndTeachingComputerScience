---
title: 16 - BrokeragePlatform Case Study-fa
chapter: 16
section: Case Study
tags: [brokerageplatform, case-study, architecture, persian]
created: 2026-12-19
---

# 16 — مطالعه موردی BrokeragePlatform

> [!abstract] مطالعه موردی
> OpenTelemetry را در یک پلتفرم کارگزاری با چند ASP.NET Core API پیاده‌سازی کنید.

## توپولوژی نمونه
- Investor API
- OMS API
- Market Simulator API
- پایگاه داده‌های مستقل SQL Server
- Jaeger برای نمایش محلی Trace

جدا بودن Containerها به‌تنهایی تعیین نمی‌کند معماری Domain یک Modular Monolith است یا Microservices.

## نام سرویس‌ها

| API | مقدار پیشنهادی `service.name` |
|---|---|
| Investor API | `BrokeragePlatform.Investor` |
| OMS API | `BrokeragePlatform.OMS` |
| Market Simulator | `BrokeragePlatform.MarketSimulator` |

## درخواست نمونه
```text
Client → OMS API: POST /orders
       → Investor API: CheckOrderEligibility
       → OMS SQL Server: Save order
       → Market Simulator API (if applicable)
```

Instrumentation مربوط به ASP.NET Core و HttpClient را فعال کنید. برای ثبت سفارش و بررسی صلاحیت حساب Span سفارشی بسازید. کد ملی، شماره حساب، Credential و Payload کامل مشتری را در Telemetry قرار ندهید.

## ترتیب پیاده‌سازی
1. Resource Identity را در هر API تنظیم کنید.
2. Instrumentation مربوط به ASP.NET Core و HttpClient را فعال کنید.
3. نام ActivitySourceهای سفارشی را ثبت کنید.
4. OTLP را از طریق شبکه مشترک Compose به Jaeger بفرستید.
5. یک Trace کامل End-to-End را بررسی کنید.
6. Metric و Logهای مرتبط را اضافه کنید.
7. Sampling، Security و Storage پایدار Production را طراحی کنید.

> [!tip] یکپارچگی
> یک Extension Method مشترک می‌تواند تنظیمات عمومی را استاندارد کند؛ اما نام Source مخصوص هر سرویس را صریح نگه دارید.

---
**بازگشت به:** [[00 - Index-fa]]

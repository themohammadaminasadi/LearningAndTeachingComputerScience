---
title: 13 - Custom Spans and Attributes-fa
chapter: 13
section: .NET
tags: [activitysource, span, attributes, persian]
created: 2026-12-19
---

# 13 — Spanها و Attributeهای سفارشی

> [!abstract] .NET
> Span سفارشی اطلاعات Business را اضافه می‌کند که Instrumentation مربوط به Framework قادر به تشخیص آن نیست.

## ایجاد و ثبت Source
```csharp
using System.Diagnostics;

public static class BrokerageTelemetry
{
    public static readonly ActivitySource Source =
        new("BrokeragePlatform.OMS");
}
```
آن را با `.AddSource("BrokeragePlatform.OMS")` ثبت کنید.

## ایجاد Span
```csharp
public async Task<bool> SubmitOrderAsync(Order order)
{
    using var activity = BrokerageTelemetry.Source
        .StartActivity("orders.submit");

    activity?.SetTag("order.side", order.Side.ToString());

    var accepted = await ValidateAndSubmitAsync(order);

    if (!accepted)
        activity?.SetStatus(ActivityStatusCode.Error, "Order rejected");

    return accepted;
}
```
اگر Listenerای Activity را ثبت نکند، `StartActivity` ممکن است null برگرداند؛ فراخوانی‌های Null-conditional باعث ایمن ماندن Instrumentation می‌شوند.

## Attribute، Event و Status
Attribute اطلاعات کلید-مقداری است. Event لحظه مهمی را مشخص می‌کند. Status نتیجه عملیات را نشان می‌دهد. از نام‌های پایدار استفاده کنید و Secret یا داده شخصی غیرضروری را ثبت نکنید.

> [!tip] مرزهای Business را Instrument کنید
> برای عملیات تجاری مهم یا مرز Dependency Span بسازید، نه برای هر متد کمکی.

---
**بعدی:** [[14 - Docker Compose Lab-fa]]

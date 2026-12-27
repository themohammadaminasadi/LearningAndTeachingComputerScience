---
title: 13 - Custom Spans and Attributes
chapter: 13
section: .NET
tags: [activitysource, span, attributes]
created: 2026-12-19
---

# 13 — Custom Spans and Attributes

> [!abstract] .NET
> Custom spans add business context that framework instrumentation cannot infer.

## Create and register a source
```csharp
using System.Diagnostics;

public static class BrokerageTelemetry
{
    public static readonly ActivitySource Source =
        new("BrokeragePlatform.OMS");
}
```
Register it with `.AddSource("BrokeragePlatform.OMS")`.

## Create a span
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
`StartActivity` may return null when no listener records it; null-conditional calls keep instrumentation safe.

## Attributes, events, status
Attributes are key-value metadata. Events mark meaningful moments. Status indicates operation outcome. Use stable operation names and avoid secrets or unnecessary personal data.

> [!tip] Instrument business boundaries
> Prefer spans for meaningful business operations or dependency boundaries, not every helper method.

---
**Next:** [[14 - Docker Compose Lab]]

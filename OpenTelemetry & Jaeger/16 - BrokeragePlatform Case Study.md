---
title: 16 - BrokeragePlatform Case Study
chapter: 16
section: Case Study
tags: [brokerageplatform, case-study, architecture]
created: 2026-12-19
---

# 16 — BrokeragePlatform Case Study

> [!abstract] Case Study
> Apply OpenTelemetry to a brokerage platform with multiple ASP.NET Core APIs.

## Example topology
- Investor API
- OMS API
- Market Simulator API
- Separate SQL Server databases
- Jaeger for local trace visualization

Separate containers do not by themselves determine whether the domain architecture is a modular monolith or microservices.

## Service names

| API | Suggested `service.name` |
|---|---|
| Investor API | `BrokeragePlatform.Investor` |
| OMS API | `BrokeragePlatform.OMS` |
| Market Simulator | `BrokeragePlatform.MarketSimulator` |

## Example request
```text
Client → OMS API: POST /orders
       → Investor API: CheckOrderEligibility
       → OMS SQL Server: Save order
       → Market Simulator API (if applicable)
```

Enable ASP.NET Core and HttpClient instrumentation. Add custom spans around order submission and eligibility checks. Avoid national IDs, account numbers, credentials, and full customer payloads in telemetry.

## Implementation order
1. Configure resource identity in each API.
2. Enable ASP.NET Core and HttpClient instrumentation.
3. Register custom ActivitySource names.
4. Export OTLP to Jaeger over the shared Compose network.
5. Verify an end-to-end trace.
6. Add metrics and correlated logs.
7. Design production sampling, security, and persistent storage.

> [!tip] Consistency
> A shared extension method can standardize common configuration, but keep service-specific source names explicit.

---
**Back to:** [[00 - Index]]

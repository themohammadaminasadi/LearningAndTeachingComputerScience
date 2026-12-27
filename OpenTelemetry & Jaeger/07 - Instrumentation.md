---
title: 07 - Instrumentation
chapter: 7
section: .NET
tags: [instrumentation, automatic, manual]
created: 2026-12-19
---

# 07 — Instrumentation

> [!abstract] .NET
> Instrumentation produces or captures telemetry from frameworks, libraries, and application code.

## Automatic instrumentation
Supported instrumentation packages can create telemetry for common operations:
- Incoming ASP.NET Core requests
- Outgoing `HttpClient` calls
- Supported database client operations

Coverage depends on package, version, and configuration.

## Manual instrumentation
Add custom spans around business operations that frameworks cannot understand, such as order validation, account eligibility checks, or fee calculation.

Use `ActivitySource` for spans and `Meter` for custom metrics.

## Four distinct concepts
- Instrumentation captures or creates telemetry.
- API exposes the types used to describe telemetry.
- SDK records, samples, and processes telemetry.
- Exporter sends telemetry to a destination.

> [!warning] Sensitive data
> Never add passwords, access tokens, full payment details, or unnecessary personal data to span attributes or logs.

---
**Next:** [[08 - SDK Pipeline and Sampling]]

---
title: 15 - Troubleshooting and Production
chapter: 15
section: Operations
tags: [troubleshooting, production, security]
created: 2026-12-19
---

# 15 — Troubleshooting and Production

> [!abstract] Operations
> Diagnose each stage of the telemetry pipeline and design production telemetry for security, cost, and reliability.

## No service in Jaeger
Check that:
- The API receives requests and tracing is enabled.
- OTLP exporter is configured.
- Endpoint is reachable from the API container/host.
- Protocol and receiver match.
- Jaeger OTLP receiver is enabled.
- Data is not sampled or filtered out.

## Missing distributed spans
Check context propagation across HTTP or messaging boundaries. Ensure instrumentation is enabled on both services and headers/message metadata are not removed.

## Missing custom spans
Verify the ActivitySource name matches `.AddSource()`, the code path executes, a provider is active, and the activity is disposed.

## Production checklist
- Stable service name, version, and environment.
- Sampling aligned with traffic, cost, and diagnostic needs.
- Batching and timeouts configured.
- No credentials, tokens, or sensitive payloads in telemetry.
- TLS, authentication, and access controls at trust boundaries.
- Persistent storage, retention, backup, and capacity planning.
- Export failure does not block business requests indefinitely.

> [!warning] More telemetry is not always better
> Excessive spans, attributes, and logs increase cost and may expose sensitive information. Jaeger in-memory storage is not production storage.

---
**Next:** [[16 - BrokeragePlatform Case Study]]

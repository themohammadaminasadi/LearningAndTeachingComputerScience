---
title: 05 - Context Propagation
chapter: 5
section: Tracing
tags: [trace-context, propagation, w3c]
created: 2026-12-19
---

# 05 — Context Propagation

> [!abstract] Tracing
> Context propagation carries trace identity across process and network boundaries.

When Service A calls Service B, Service B needs to know that its work belongs to the same trace. A propagator injects context into outgoing requests and extracts it from incoming requests.

## W3C Trace Context
Common headers:
- `traceparent`: version, trace ID, parent span ID, and trace flags.
- `tracestate`: optional vendor-specific tracing state.

Simplified shape:

```text
00-<trace-id>-<parent-id>-<trace-flags>
```

Do not manually create or parse these headers in normal application code. Let configured propagators and instrumentation handle them.

## HTTP and messaging
ASP.NET Core and `HttpClient` instrumentation can propagate context when correctly configured. Messaging integrations commonly inject context into message headers and extract it in consumers.

> [!warning] Security boundary
> Incoming trace headers are external input. Never use trace context as proof of identity, authorization, or tenant membership.

---
**Next:** [[06 - .NET Diagnostics APIs]]

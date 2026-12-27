---
title: 14 - Docker Compose Lab
chapter: 14
section: Hands-on
tags: [docker, jaeger, compose, lab]
created: 2026-12-19
---

# 14 — Docker Compose Lab

> [!abstract] Hands-on
> Run Jaeger locally and connect a .NET API to its OTLP receiver.

## Jaeger v2
```yaml
services:
  jaeger:
    image: jaegertracing/jaeger:latest
    container_name: jaeger
    ports:
      - "16686:16686" # UI
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP
```

```bash
docker compose up -d
docker compose ps
docker compose logs -f jaeger
```

Open `http://localhost:16686`.

## Configure the API
When the API runs on the host:
```text
OTEL_SERVICE_NAME=BrokeragePlatform.OMS
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```
When the API runs in the same Compose network:
```text
OTEL_EXPORTER_OTLP_ENDPOINT=http://jaeger:4317
```

## Test
1. Start Jaeger.
2. Start the API.
3. Send an HTTP request.
4. Inspect exporter logs.
5. Search for the service in Jaeger.

> [!warning] Development only
> This simple setup uses in-memory storage. Pin an image version for repeatable environments; do not treat this configuration as production-ready. Jaeger v1 tutorials may use `jaegertracing/all-in-one`; Jaeger v2 uses `jaegertracing/jaeger`.

---
**Next:** [[15 - Troubleshooting and Production]]

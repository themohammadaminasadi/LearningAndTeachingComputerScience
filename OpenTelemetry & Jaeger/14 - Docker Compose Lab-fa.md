---
title: 14 - Docker Compose Lab-fa
chapter: 14
section: Hands-on
tags: [docker, jaeger, compose, lab, persian]
created: 2026-12-19
---

# 14 — آزمایشگاه Docker Compose

> [!abstract] عملی
> Jaeger را محلی اجرا کنید و یک API مبتنی بر .NET را به OTLP Receiver آن متصل کنید.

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

آدرس `http://localhost:16686` را باز کنید.

## تنظیم API
اگر API روی Host اجرا می‌شود:
```text
OTEL_SERVICE_NAME=BrokeragePlatform.OMS
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```
اگر API در همان شبکه Compose اجرا می‌شود:
```text
OTEL_EXPORTER_OTLP_ENDPOINT=http://jaeger:4317
```

## آزمایش
1. Jaeger را اجرا کنید.
2. API را اجرا کنید.
3. یک درخواست HTTP بفرستید.
4. Logهای Exporter را بررسی کنید.
5. نام Service را در Jaeger جست‌وجو کنید.

> [!warning] فقط برای توسعه
> این راه‌اندازی ساده از Storage نوع In-memory استفاده می‌کند. برای محیط قابل تکرار نسخه Image را ثابت کنید و این تنظیمات را Production-ready فرض نکنید. آموزش Jaeger v1 ممکن است از `jaegertracing/all-in-one` استفاده کند؛ Jaeger v2 از `jaegertracing/jaeger` استفاده می‌کند.

---
**بعدی:** [[15 - Troubleshooting and Production-fa]]

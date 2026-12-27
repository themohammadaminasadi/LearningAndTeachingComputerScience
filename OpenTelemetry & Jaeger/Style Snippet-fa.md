---
title: Style Snippet-fa
section: Meta
tags: [opentelemetry, jaeger, meta, css, persian]
---

# Style Snippet

این CSS اختیاری است. تم پیش‌فرض Obsidian کافی است؛ این Snippet فقط رنگ‌بندی Heading، Code Block، Table و Callout را هماهنگ می‌کند.

## نصب
1. Settings → Appearance → CSS snippets را باز کنید.
2. پوشه Snippets را باز کنید.
3. فایل `otel-jaeger-notes.css` را در آن قرار دهید.
4. Snippet را فعال کنید.

## قرارداد Calloutها
| Callout | کاربرد |
|---|---|
| `> [!abstract]` | خلاصه فصل |
| `> [!info]` | توضیح |
| `> [!example]` | مثال |
| `> [!tip]` | پیشنهاد |
| `> [!warning]` | هشدار |
| `> [!danger]` | ریسک جدی |
| `> [!quote]` | تعریف نقل‌قول‌شده |

یادداشت‌های انگلیسی و فارسی در پوشه‌های جدا هستند. قانون RTL سراسری را روی پوشه انگلیسی اعمال نکنید. استایل RTL فارسی را فقط به `OpenTelemetry-fa` محدود کنید و Code Block و Table را چپ‌به‌راست نگه دارید.

## Dataview
```dataview
TABLE chapter, section
FROM "OpenTelemetry-fa"
WHERE chapter
SORT chapter ASC
```

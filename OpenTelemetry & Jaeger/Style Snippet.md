---
title: Style Snippet
section: Meta
tags: [opentelemetry, jaeger, meta, css]
---

# Style Snippet

Optional CSS styling. Obsidian's default theme is sufficient; this snippet adds colour-coded headings, code blocks, tables, and callouts.

## Install
1. Open Settings → Appearance → CSS snippets.
2. Open the snippets folder.
3. Copy `otel-jaeger-notes.css` into it.
4. Enable the snippet.

## Callout convention
| Callout | Purpose |
|---|---|
| `> [!abstract]` | Chapter summary |
| `> [!info]` | Explanation |
| `> [!example]` | Example |
| `> [!tip]` | Recommendation |
| `> [!warning]` | Pitfall |
| `> [!danger]` | Serious risk |
| `> [!quote]` | Quoted definition |

English and Persian notes are in separate folders. Do not apply a global RTL rule to the English folder. Scope Persian RTL styling to `OpenTelemetry-fa` only, and keep code blocks/tables left-to-right.

## Dataview
```dataview
TABLE chapter, section
FROM "OpenTelemetry"
WHERE chapter
SORT chapter ASC
```

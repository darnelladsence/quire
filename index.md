---
title: Quire
layout: default
---

# Quire

A daily-driver Markdown editor for macOS. WYSIWYG editing, live JSON
Schema validation, runnable HTTP blocks, bash danger highlighting.

**Local-first. No telemetry. No account.**

[Download on the Mac App Store](#) · [Privacy Policy](privacy.html) · [Support](support.html)

---

## Why Quire

Most Markdown editors treat code blocks as styled text. Quire treats
them as first-class content with live feedback:

- **Live JSON / YAML validation** — precise error positions, red squiggle
  on the offending character
- **JSON Schema validation** — drop a `// @schema URL` directive, Quire
  fetches the schema, validates your data, highlights specific fields
- **Runnable HTTP requests** — `Run` button on `http` code blocks, sends
  from the Node side, shows status + headers + pretty-printed body
- **SQL formatting across dialects** — PostgreSQL, MySQL, SQL Server,
  BigQuery, SQLite, Snowflake; falls back to loose pretty-print mode
  so the Format button never feels broken
- **Bash danger highlighting** — `rm -rf`, `curl | sh`, `chmod 777`, fork
  bombs, `dd of=/dev/sda` get underlined before you run them
- **`$VAR` hover** — see resolved env values from a safe whitelist
- **JSON ↔ YAML conversion** — preserves your `@schema` directive

Plus everything a Markdown editor should have: KaTeX math, Mermaid
diagrams, wikilinks with autocomplete, workspace search (with CJK
substring support), multi-pane, file watcher, PDF / HTML export,
custom themes.

---

## Local-first

Your notes are plain `.md` files on disk. Open them in any editor. Sync
with Dropbox / iCloud / git. Quire never owns your content.

---

Made on macOS, for macOS. arm64 native.

---
title: Privacy Policy
layout: default
---

# Quire Privacy Policy

*Last updated: 2026-05-19*

[← Back to Quire](index.html)

---

Quire does not collect, transmit, or store any personal data. Your
documents are stored as plain text files on your local disk.

## Outbound network requests

Quire makes outbound HTTP requests only in two cases, and only at your
explicit initiation:

1. **HTTP code blocks** — when you click the **Run** button inside a
   `` ```http `` code block, the request goes directly from your machine
   to the URL you typed.
2. **JSON Schema fetch** — when a JSON or YAML code block has a
   `// @schema <URL>` or `# @schema <URL>` directive on its first line,
   that URL is fetched once and cached in memory so we can validate your
   data against the schema.

All requests are initiated by you. We do not relay, proxy, or otherwise
inspect this traffic.

## No analytics, no telemetry

Quire contains no usage analytics, crash reporting, or telemetry of any
kind. No identifiers are sent anywhere.

## No accounts

Quire does not require sign-in. There is no account system, no sync
server, no cloud storage on our side.

## Local file access

When you open a file or folder, macOS grants Quire scoped access to that
specific resource via the standard file-open dialog. Quire stores a
security-scoped bookmark in its preferences (inside
`~/Library/Containers/com.darnell.quire/Data/...`) so the next launch
can reopen recent items without re-prompting. Bookmarks stay on your
machine and are never transmitted.

## Contact

Questions or concerns: <darnell.dou@cybrave.com>

## Changes

If this policy ever changes, the date at the top of this page will
reflect the most recent update.

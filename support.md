---
title: Support
layout: default
---

# Quire Support

[← Back to Quire](index.html)

---

For bug reports, feature requests, or questions:

📧 **Email**: <darnell.dou@cybrave.com>

Reply times are usually within 48 hours. Quire is built and maintained
by an independent developer.

---

## Frequently asked

### Where are my files stored?

Wherever you put them. Quire reads and writes plain `.md` files from a
folder you select via **File → Open Folder…**. There is no proprietary
database and no server-side storage.

### Can I sync between Macs?

Yes. Put your workspace folder in Dropbox, iCloud Drive, Google Drive,
or any other sync tool. Quire watches the filesystem for external
changes and reloads tabs accordingly.

### Why don't I see tags / backlinks / daily notes?

Quire is positioned as a daily-driver editor, not a knowledge base. We
focus on making the Markdown editing experience excellent — especially
for code-heavy documents. For knowledge-base workflows, tools like
Obsidian or Logseq may be a better fit.

### Does Quire work offline?

Yes, fully. The only network requests are explicit (HTTP runner) or for
fetching JSON Schemas when you use the `@schema` directive. Everything
else runs locally.

### What macOS versions are supported?

macOS 12 (Monterey) and later. Apple Silicon (arm64) only at launch —
Intel build planned for a future release.

### Can I import from / export to other tools?

Quire reads any CommonMark or GitHub-Flavored Markdown file, so imports
from Typora, iA Writer, Bear, Obsidian, etc. work out of the box. Export
supports PDF and self-contained HTML.

### My JSON Schema URL keeps failing to load — why?

If the schema reference includes external `$ref`s, Quire fetches them
recursively. Make sure your network allows outbound HTTPS to those URLs.
Click the **↻ Retry** button next to the warning to re-fetch.

### Will my data ever be sent anywhere?

No. See the [Privacy Policy](privacy.html). Outbound traffic only
happens when you explicitly trigger it (Run button, schema fetch).

### Why does macOS show a "cannot verify" dialog when I first open a folder?

This is a routine macOS Sequoia (15+) behavior for every sandboxed
Electron app — Slack, Microsoft Teams, 1Password, and others all hit
the same warning. What you're seeing is XProtect Remediator scanning
Chromium's internal IPC handshake file the first time it appears in
Quire's sandbox temp directory.

**It is safe to dismiss.** Click **Move to Trash** in the dialog — the
file is no longer needed (Chromium's processes have already exchanged
the information they needed), Quire keeps working normally, and the
warning will not appear again.

This is a macOS behavior we cannot suppress from the application side.
We have filed feedback with Apple and are tracking upstream changes in
Chromium and Electron that may eventually remove the warning.

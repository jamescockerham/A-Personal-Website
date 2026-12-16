---
title: "788 handwritten notebook pages turned into searchable text"
slug: notebook-pages-searchable
date: 2026-12-12 06:47:00 -0500
summary: "After a one-page test, a local AI model read 788 scanned handwritten notebook pages into text I can search."
unlisted: false
project: builds
---

I keep a lot of handwritten notebooks. They're full of ideas, but handwriting on paper is hard to search. So I tried using a local AI model, Qwen, running on my own laptop, to read the scanned pages and turn them into text.

**The one-page test (Dec 11).** First, just one page was read. About 90% of the words came out right, which is good enough to search by, but there were a few mistakes, and the page's columns ran together. A retry with a better prompt fixed most of those mistakes and took about half as long. The result was good enough as a rough, searchable draft, but not something to trust without checking the page.

**The full run.** With that in mind, the full run started. It covered 788 pages from my notebooks. It ran overnight, at roughly 38 seconds a page, and paused on its own whenever the laptop was busy with another model, then picked back up. Plain note pages read better than calendar pages, where dates and entries came out mixed up.

**Done (Dec 12).** All 788 pages were transcribed, and the job finished on its own at 6:47 AM with no failures. A handful of pages hit a length limit and came out mostly as repeated junk, so those would need another look.

What I learned: local handwriting reading is good enough to find things in old notebooks, and it keeps private pages on my own hardware. It's a helper for searching, not a perfect copy.

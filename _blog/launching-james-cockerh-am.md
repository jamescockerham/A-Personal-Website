---
title: "Launching james.cockerh.am"
slug: launching-james-cockerh-am
date: 2025-11-17 21:12:00 -0500
summary: "My personal site went up on GitHub Pages under my own domain, written in Markdown and synced from Obsidian."
unlisted: false
project: site
---

This is where this site began. On the evening of Nov 17, 2025, the first commit landed in the site's repository on GitHub: a short README that said "Personal Site". A few minutes later came the CNAME file that points my own domain, james.cockerh.am, at the site, and a README update that welcomed visitors to "my little corner of the internet".

The site is hosted on GitHub Pages and built from Markdown files, the same plain-text format I write notes in. The next evening, Nov 18, I had my notes app, Obsidian, syncing with GitHub Pages. That meant I could write a page as a note and have it show up on the site.

It wasn't all smooth. The "Enforce HTTPS" setting stayed unavailable for more than 12 hours after setup. Then every page showed its content twice. After checking in three browsers, I found the cause: a line in the page template (a Liquid tag, `content | seo`, in double curly braces), which printed the page content a second time. Taking it out fixed it.

The early site had a simple menu with Projects, About, Now and Contact, a light and dark mode switch, and a footer that said "Built with Obsidian + GitHub Pages". It has changed a lot since then, but the basics are still the same: Markdown files, GitHub Pages, and my own domain.

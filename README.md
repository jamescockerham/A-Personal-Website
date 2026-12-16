# james.cockerh.am

Personal site of James Cockerham. Jekyll, built by GitHub Pages.

## Blog posts

Posts live at `https://james.cockerh.am/b/<slug>/`. To add one:

1. Create `_blog/<slug>.md` with front matter:
   ```yaml
   ---
   title: Lake Cumberland guide   # required
   slug: lake-cumberland          # required; lowercase, hyphens. Becomes /b/<slug>/ and must never change (QR codes point at it)
   date: 2026-10-23               # required; index is sorted newest first
   summary: One-sentence summary  # shown on /b/
   unlisted: false                # true = hidden from /b/ but still reachable by URL/QR
   ---
   ```
   Body is Markdown (GFM). Put images in `assets/blog/<slug>/` and link them as `/assets/blog/<slug>/file.jpg`.
2. Create the QR page stub `_blog_qr/<slug>.md` containing only:
   ```yaml
   ---
   slug: <same slug>
   ---
   ```
   This publishes a printable QR page at `/b/<slug>/qr/` (drawn locally by `assets/blog/qrcode.js`, MIT, no external calls).
3. Commit and push to `main`; GitHub Pages rebuilds in about a minute.

Never include home address, work schedule, or other personal details in posts. Don't rename or delete a slug once its QR code has been shared.

## Sessions

Public drawing sessions live at `https://james.cockerh.am/s/<slug>/` (list at `/s/`, file checker at `/s/verify/`). To add one, only with James's approval for that specific session:

1. Put the published files in `assets/sessions/<slug>/` (canvas PNG, target image, JSON log, and the `.ots` proofs). The SHA-256 hashes are over these exact published bytes, so never recompress, resize, re-save or edit them. `.gitattributes` keeps git from changing them.
2. Create `_sessions/<slug>.md` with front matter (write the times unquoted, ISO 8601 with offset):
   ```yaml
   ---
   title: Session title
   trn: "1234-5678"
   slug: <slug>                    # becomes /s/<slug>/; never change it once shared
   start_time: 2026-12-05T16:04:00-05:00
   lock_time: 2026-12-05T16:34:00-05:00
   time_display: exact             # or "date" to show dates only
   tags: [tag1, tag2]
   revealed: false                 # false = pre-reveal page: TRN, start time, target hash, target .ots only
   target_sha256: <hash committed at start>
   session_sha256: <hash at lock>  # shown once revealed: true
   canvas: canvas.png
   target: target.png
   log: session.json
   ots: [target.png.ots, canvas.png.ots]   # names are relative to assets/sessions/<slug>/
   target_ots: target.png.ots      # optional; the proof shown before reveal (default: the first .ots with "target" in its name)
   verify_url: /s/verify/          # optional
   summary: One sentence
   unlisted: false                 # true hides it from /s/ but keeps the URL working
   ---
   Optional notes in Markdown.
   ```
Pre-reveal pages (`revealed: false`) show only the TRN, start time, target hash and target proof; keep the body empty. The page description is a fixed generic line unless you set `description:`.
3. Commit and push to `main`. When revealing a session, set `revealed: true`; the files and hashes stay the same.

Don't put any example or test sessions in the repo. The `_sessions` folder doesn't exist until the first approved session.

## Farm projects wiki

The wiki lives at `https://james.cockerh.am/farms/wiki/`, inside the Farms section. The hub lists the topics and a second way to browse, "Start with the land you have". Topic pages are at `/farms/wiki/<topic>/`, and `/farms/wiki/landowners-developers/` is the page for landowners and developers.

All wiki text, topics, land types and outbound links are in one file: `_data/farm_wiki.yml`.

**Add a link to an existing topic.** Under that topic's `links:` list, add:
```yaml
      - title: Page title
        source: Appropedia        # the site it comes from
        url: https://www.appropedia.org/Example
        note: One short line on what the page offers.   # optional
```
Only link pages you have opened yourself and that load (HTTP 200). Don't invent links.

**Add a guide or recipe from this site to a topic.** Under that topic's `site_pages:` list, add:
```yaml
      - title: Page title
        url: /farms/recipes/example/
        kind: Recipe             # or Guide
        note: One short line.    # optional
```

**Add a new topic.**
1. Add a new entry to `topics:` in `_data/farm_wiki.yml`, copying an existing topic. Give it a new `slug` (lowercase-with-hyphens), a `title`, the next `order` number, a `summary`, an `intro` of 2-4 plain sentences, `land:` (any of `apartment`, `city-lot`, `acreage`, `hillside`), and its `site_pages:` and `links:`.
2. Create `_farm_wiki/<slug>.md` containing only:
   ```yaml
   ---
   topic: <slug>                 # must match the slug in _data/farm_wiki.yml
   title: "Topic title"           # used for the browser tab and search results
   description: "One sentence"    # optional; same as the topic summary
   ---
   ```
   This publishes the topic at `/farms/wiki/<slug>/`. Don't rename a slug once it has been shared.

**Land types.** The four land types are listed under `land_types:`. A topic shows up under each land type named in its `land:` list, and those land types appear as "Fits" tags on the topic page.

The wiki content is shared under CC BY-SA 4.0. Only publish wiki content James has approved. Never include home addresses, land or lot locations, family names, work details, contact details or homelab details.

**Topic page content.** Each topic's longer text (sections, cautions, sources) is the Markdown body of `_farm_wiki/<slug>.md`, below its front matter. The topic layout shows it between the intro and "From this site".

**Land type pages.** Each land type has its own page at `/farms/wiki/land/<id>/`, made from `_farm_wiki/land/<id>.md` with `layout: farm_wiki_land` and `land: <id>` (the land type id in `_data/farm_wiki.yml`). The hub's land cards link to these pages.

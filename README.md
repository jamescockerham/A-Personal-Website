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

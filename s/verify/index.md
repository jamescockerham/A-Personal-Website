---
title: Verify
layout: verify
permalink: /s/verify/
description: Check a file's SHA-256 fingerprint in your browser. Nothing is uploaded.
heading: Verify a file
lede: Pick a file and this page computes its SHA-256 fingerprint right in your browser. Nothing is uploaded. Compare it with the fingerprint on the session page.
---

## Checking the timestamp proof (.ots)

1. Download the file and its `.ots` proof from the session page. Don&apos;t edit or re-save the file; the proof only matches the exact original bytes.
2. Go to [opentimestamps.org](https://opentimestamps.org), open the **Stamp & Verify** tab, and drop the `.ots` file and the original file together.
3. It shows when the file&apos;s fingerprint was anchored in the Bitcoin blockchain. If it says the proof is still pending, check again later.

The fingerprint you compute here should match the one on the session page. For the target, that fingerprint was posted before the session started. For the locked session, it was posted before the reveal. A match means the file is unchanged. To check *when* it was stamped, use the `.ots` proof at OpenTimestamps, as above.
{: .note}

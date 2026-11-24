## Facts

- Done-means 1, 2, 4, 5 and 6 are verified (`done.md`).
- Done-means 3 is still open. A run where codex or agy changed but n8n, yt-dlp and ffmpeg
  didn't has not happened yet. So far both tool updates came together with n8n changes
  (`7f8835e`, `58056c4`), and each of those published both images, as designed.
  - yt-dlp nightlies land about once a day and runs come every 6 hours, so most runs see no
    yt-dlp change, and a codex-only run should show up within days.
  - Check: a lock commit whose message has only an "AI variant" part. The custom image's
    `published` and its Docker Hub tags must be unchanged by that run.
- Both attestation checks now retry for up to 15 minutes (`done.md`). Docker Hub's listing
  delay happens on both repositories and is common: the latest run needed 1–2 retries.
- `.work/` pushes never publish, because every record file is Markdown.
- This record update is on local branch `ai-variant-record-2`. It is not pushed yet; it can
  go to `main` at any time without publishing.

## Proposal

Wait for a codex- or agy-only run to confirm done-means
3. Then run the final independent check and close the work.

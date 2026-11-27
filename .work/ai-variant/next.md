## Facts

- Done-means 1, 2, 4, 5 and 6 are verified (`done.md`).
- Done-means 3 is still open. A run where codex or agy changed but n8n, yt-dlp and ffmpeg
  didn't has not happened yet. So far both tool updates came together with n8n changes
  (`7f8835e`, `58056c4`), and each of those published both images, as designed.
  - Checked 2026-11-27: three more runs (`a85d848`, `677b034`, `7314b2f`) again bundled
    agy with an n8n release. The timing explains it. GitHub only delivers about two
    scheduled runs a day (~08:20 and ~21:30 UTC). n8n's stable patches (~07:20–08:20 UTC)
    and agy's releases (~04:00–08:00 UTC) both land daily just before the morning run.
  - Likely chances: a weekend day with an agy release and no n8n release, or codex's next
    stable (0.174.0 is at alpha.8; 0.172.0 is still the latest stable) landing between runs.
  - Fallback if it doesn't happen within about a week: with the user's approval, start a
    manual run (`workflow_dispatch`) shortly after an agy release and before n8n's.
    Manual runs publish, so this needs the user's approval.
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

# CLAUDE.md

<!-- INDEX -->

**Chapters** — 4 sections (line numbers):

- **1** &middot; CLAUDE.md
  - **16** &middot; Why It Is Built This Way
  - **26** &middot; Hard Rules
  - **33** &middot; Update Discipline

<!-- /INDEX -->

Entry point for agents working on SlipStream 11727. Read this first, then open [SYSTEM_MEMORY.md](SYSTEM_MEMORY.md) for architecture and mechanics.

## Why It Is Built This Way

- **Single-file static app (`index.html`)**: Hosted on GitHub Pages with no build step so team members can edit and deploy directly from `main`.
- **Direct Firestore client + long-polling fallback**: `initializeFirestore(..., { experimentalAutoDetectLongPolling: true })` keeps live updates working on school/robotics-event networks that block WebChannel streaming.
- **Chunked attachment docs in `logs`**: Firestore caps documents at 1 MiB. Storing 10 MB of full-resolution JPEG/PDF attachments as `650 KB` `isAttachmentChunk` docs inside `logs` avoids hitting the cap and avoids requiring separate Firebase Storage rules.
- **Client-side JPEG translation**: Converting PNG/WebP/HEIC/etc. to full-resolution `image/jpeg` in the browser ensures every device can render uploaded photos without cropping or server-side transcoding.
- **No copy-selection on UI chrome**: `user-select: none` on the shell with `.selectable` on post bodies, recaps, rosters, and inputs keeps accidental drags from highlighting labels.
- **Layered modals via `elementsFromPoint`**: Checking the underlying DOM hit target when clicking the media lightbox backdrop lets a user return to an open post modal or dismiss straight to the page in one click.
- **Archive-only member deletion**: Roster entries are archived (`archived: true`) rather than deleted so historical hours, logs, and task assignments stay intact.

## Hard Rules

- **Verify before pushing**: Run `node --check` on every `<script>` block in `index.html` after edits. Never push broken JS to `main` (GitHub Pages deploys `main` automatically).
- **Preserve existing sign-in & passcode mechanics**: Do not alter roster sign-in or `ADMIN_PASSCODE` unless explicitly asked by the repo owner.
- **Do not leak internal plumbing to UI**: Keep Firebase/Firestore implementation terms out of user-facing copy and buttons.
- **Zero-BOM UTF-8**: Write files without a UTF-8 BOM.

## Update Discipline

- Keep this file **lean**: store *why* and *rules* here; store *how it works* in [SYSTEM_MEMORY.md](SYSTEM_MEMORY.md).
- Correct affected bullets **in place** when behavior changes; never append dated changelogs or session diaries.
- Recompute the `<!-- INDEX -->` line numbers at the top of any `.md` file after editing it.

# SYSTEM_MEMORY.md

<!-- INDEX -->

**Chapters** — 9 sections (line numbers):

- **1** &middot; SYSTEM_MEMORY.md
  - **21** &middot; Hosting & File Layout
  - **34** &middot; Design System & Dark Mode
  - **43** &middot; Authentication & Roles
  - **53** &middot; Firestore Sync & Data Model
  - **70** &middot; Attachment Pipeline & Chunking
  - **79** &middot; Views & Interactive Flows
  - **90** &middot; Layered Modals & Z-Index Stack
  - **101** &middot; Update Discipline

<!-- /INDEX -->

Current architecture and mechanics of **SlipStream 11727** (`FRC.doc.11727`). Reasons behind settled choices live in [CLAUDE.md](CLAUDE.md).

## Hosting & File Layout

- **Repository**: `anshishah11-lab/FRC.doc.11727` (`main` branch).
- **Live URL**: `https://anshishah11-lab.github.io/FRC.doc.11727/` (GitHub Pages serves `main` directly).
- **Single-file app**: [index.html](index.html) holds all HTML, CSS (`<style>`), Tailwind config, and JS (`<script>`).
- **External CDNs**:
  - Google Fonts (`Chakra Petch`, `IBM Plex Sans`, `JetBrains Mono`)
  - Tailwind CSS (`cdn.tailwindcss.com`)
  - Font Awesome `6.5.1`
  - `jsPDF` `2.5.1` + `jspdf-autotable` `3.8.2`
  - Firebase JS SDK `11.6.1` (`firebase-app.js`, `firebase-firestore.js`)
  - `heic2any` `0.0.4` (loaded lazily on demand only when `.heic`/`.heif` files are attached)

## Design System & Dark Mode

- **Theme ("Machined Slipstream")**: Blueprint grid background, graphite navbar, 4–6 px corners, signal orange (`#ff6b1a`) actions, cyan (`#19c3e6`) info accents, and custom SVG hex-nut + airflow logo mark.
- **Dark Mode**: Controlled via `data-theme="dark"` on `<html>`, persisted in `localStorage` under `slipstream_theme`, and initialized in `<head>` before first paint.
- **Toggle**: `#theme-toggle-btn` sits in the top navbar immediately left of the username button (`openEditProfileModal()`), toggling `toggleTheme()` and syncing `#theme-icon-sun` / `#theme-icon-moon`.
- **Copy Control**: `html, body { user-select: none; }`. Only `input`, `textarea`, `[contenteditable="true"]`, and `.selectable` containers (`#recap-content`, `#post-detail-body`, `#message-modal-body`, `#admin-roster-list`, `#stale-tasks-preview`, `#deadline-tasks-preview`, `#student-logs`) allow text selection.
- **Custom Dropdowns**: An IIFE UI script enhances every `<select>` (including dynamically added ones via `MutationObserver`) into a `.cs` wrapper with `.cs-trigger` and a portal `.cs-panel` appended to `document.body`. Supports keyboard navigation, typeahead, auto flip-up/down, and closes stale panels if underlying `<option>` nodes mutate.
- **Motion**: Staggered `.tab-content.enter` entry on tab switch (`playTabEnter`), count-up stat numbers (`animateNumber`), dragging tilt (`.task-card.dragging`), remote update pulse (`flashTasks`), and `prefers-reduced-motion` fallback.

## Authentication & Roles

- **Sign-in (`#auth-screen`)**: Roster-based lookup by email or full name (`#signin-form`) plus `#signin-quick-select` dropdown (`populateQuickSelectRoster`). No password gate on member sign-in.
- **Sign-up (`#signup-form`)**: Creates a `students` document with `role: 'student' | 'mentor'`, `subteam`, `subteams`, and optional `company` (for mentors).
- **Roles**:
  - `student`: Full access to Dashboard, Tasks, Log Hours, Hour Posts, and Leaderboard.
  - `mentor`: Blocked from manual hour logging (`updateRoleBasedUi` hides nav/dash buttons and shows `#mentor-log-blocked-notice`); hours are recorded via Admin End-of-Meeting.
  - `admin`: Unlocked in-session via `#admin-login-modal` (`ADMIN_PASSCODE`). Enables `#view-admin`.
- **Live Archive Guard**: If `currentUser` is marked `archived: true` via a live `students` snapshot, `startFirestoreListeners` logs them out immediately.

## Firestore Sync & Data Model

- **Project**: `frc-documentation` initialized via `initializeFirestore(firebaseApp, { experimentalAutoDetectLongPolling: true })`.
- **Listeners (`startFirestoreListeners`)**: Subscribes via `onSnapshot` to `students`, `projects`, `tasks`, `logs`, `mentorLogs`, `meetings`, and `settings/emailAutomation`. Re-enables network on `online` and `visibilitychange`.
- **Drag-safe Re-render (`renderLive`)**: Defers `renderAll()` while `window.__dragging` is `true` so live updates never cancel an in-progress Kanban drag. `drop()` explicitly resets `window.__dragging = false` before calling `renderAll()`.

| Collection | Key Fields |
|---|---|
| `students` | `id`, `name`, `email`, `role`, `company`, `subteam`, `subteams[]`, `archived`, `createdAt` |
| `projects` | `id`, `name` (auto-seeds `proj_robot` if empty) |
| `tasks` | `id`, `title`, `projectId`, `subteam`, `status` (`todo` / `in_progress` / `done`), `deadline`, `assignees[]`, `description`, `archived`, `createdAt`, `updatedAt` |
| `logs` | `id`, `title`, `studentId`, `studentName`, `subteam`, `projectId`, `taskId`, `date`, `hours`, `description`, `blockers`, `photos[]`, `attachmentsMeta[]`, `createdAt` |
| `logs` (chunks) | `id` (`{logId}__{attId}_{chunkIdx}`), `isAttachmentChunk: true`, `logId`, `attId`, `chunkIdx`, `data` |
| `mentorLogs` | `id`, `date`, `mentorId`, `mentorName`, `email`, `company`, `subteams[]`, `hours`, `note`, `createdAt` |
| `meetings` | `id`, `date`, `subteams[]`, `hours`, `note`, `studentCount`, `mentorCount`, `createdAt` |
| `settings/emailAutomation` | `relayUrl`, `autoSendStale`, `autoSendDeadline`, templates, `lastSent` |

## Attachment Pipeline & Chunking

- **Limit**: `MAX_LOG_ATTACHMENTS_BYTES` = 10 MB total per log post (`getPendingAttachmentBytes()`).
- **Translation (`translateAttachmentFile`)**:
  - **Images** (PNG, JPEG, WebP, GIF, BMP, AVIF, SVG): Drawn onto `<canvas>` at full `naturalWidth x naturalHeight` (no resizing or cropping) and exported as `image/jpeg` (`0.92` quality). Original `file.name` is preserved.
  - **HEIC / HEIF**: Lazy-loads `heic2any` from jsDelivr, converts to JPEG, then runs through `imageBlobToJpegDataUrl`.
  - **PDFs**: Read via `FileReader.readAsDataURL` and stored as `application/pdf` with original `file.name`.
- **Chunking**: On submit, each `dataUrl` is sliced into `CHUNK_CHAR_SIZE` (`650,000`) char chunks and written to `logs` with `isAttachmentChunk: true`. `applyLogsDocs()` separates chunks into `state.logChunks[logId][attId][chunkIdx]` and keeps real posts in `state.logs`. `getLogAttachments(log)` reassembles chunks (and falls back to legacy `log.photos`).

## Views & Interactive Flows

- **Dashboard (`#view-dashboard`)**: Animated totals (`stat-hours`, `stat-projects`, `stat-tasks`), `#dash-my-tasks`, and `#dash-recent-logs` (clickable to open `#post-detail-modal`).
- **Tasks (`#view-kanban`)**: 3-column Kanban (`todo`, `in_progress`, `done`), project filter, drag-and-drop, stale (>3 days) badge, CSV/PDF export, archive modal, and task editor modal.
- **Log Hours (`#view-log`)**: Full-width 2-column form (`md:grid-cols-12`):
  - **Left**: Title (`#log-title`), Project (`#log-project`), Task (`#log-task-link`), Date (`#log-date`), Hours (`#log-hours` numeric input + `.hour-stepper-btn` arrows stepping by `0.5`), and Photos/PDFs dropzone + horizontal preview strip.
  - **Right**: Full-height Work done (`#log-task` textarea, auto-scrolls on input at end), Blockers (`#log-blockers`), and bottom-right Submit button.
- **The Hour Posts (`#view-recaps`)**: Defaults to `All Time`, sorted recent-to-oldest (`date` desc, `createdAt` desc). Displays filter-aware `Your Hours` and `Team Hours` totals above clickable post cards.
- **Leaderboard (`#view-student`)**: Subteam/member hour breakdown, individual logs, and public Meetings Completed leaderboard.
- **Admin (`#view-admin`)**: Log exports (CSV/PDF with formula-injection guard in `downloadCSV`), Live Sheet Editor (focus-guarded in `renderSheetEditor` so live snapshots don't overwrite active cell edits; deletes associated `logChunks` when deleting a `Logs` row), Project/Roster management, End-of-Meeting tally + `mailto:` broadcasts, and 15-minute Automated Task Reminders.

## Layered Modals & Z-Index Stack

| Layer | Modal ID | Behavior |
|---|---|---|
| `z-50` | `#admin-login-modal`, `#edit-profile-modal`, `#task-modal`, `#archive-modal`, `#archived-students-modal` | Standard single-layer dialogs |
| `z-[60]` | `#post-detail-modal` | Fixed title header, scrollable body (`#post-detail-body`), sideways-scrollable `.att-strip` with hover fade-to-black `.att-name-tip` filenames. Backdrop click closes modal. |
| `z-[70]` | `#photo-lightbox-modal` | Opens over `#post-detail-modal` (adds `.is-backgrounded` dim/blur). Supports images + PDF `<iframe>`, shows `Back` button. `handleLightboxBackdropClick` uses `document.elementsFromPoint` to return to the post if clicked over `#post-detail-card`, or close both if clicked outside both. |
| `z-[80]` | `#confirm-modal`, `#message-modal` | Always renders above post/lightbox modals |

- **Escape key**: Closes `#photo-lightbox-modal` first if open, otherwise `#post-detail-modal`.

## Update Discipline

- Update the affected section in place whenever HTML structure, Firestore schema, or modal layering changes.
- Re-run the `<!-- INDEX -->` generator after editing so chapter line numbers stay accurate.

<div align="center">
  <h1>MyPrivateSpace</h1>
  <p><strong>A private, offline-first notes app — notes, checklists and scanned text, stored only in your browser</strong></p>
  <p><em>Your notes, your space. No backend, no cloud database.</em></p>

  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
  [![React](https://img.shields.io/badge/React-19.x-61dafb?logo=react&logoColor=black)](https://react.dev/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
  [![Tesseract.js](https://img.shields.io/badge/OCR-Tesseract.js-orange)](https://tesseract.projectnaptha.com/)
</div>

<br />

| | |
|---|---|
| **Live site (Lovable deployment)** | https://mysecretspace.lovable.app |
| **Repository** | https://github.com/iamartya15/MyPrivateSpace |
| **Code walkthrough video** | [Watch the 21-second code tour (MP4)](https://drive.google.com/file/d/1cvh5gXNoOPvt_1lqbbRyGUVEJDvAZfSR/view) |
| **All README media** | [Code screenshots and video (Google Drive folder)](https://drive.google.com/drive/folders/1C_ND7KLjNB6sVaOmDHL6lLmDJA7Jp6ty) |

MyPrivateSpace is a Google Keep-style notes app: markdown notes and checklists with colors, pinning, labels, archive and trash, file attachments, password-locked notes, full-text search and OCR text extraction from images. By design it has **no backend and no cloud database** — accounts and notes live in the browser's `localStorage`, isolated per user on their own device.

> ## ⚠️ Read this first — the committed code does not build or run
>
> Verified on 7 December 2026 by installing and running this exact repository: **`bun run build` fails** (`Could not resolve entry module "index.html"`) and the dev server **crashes during server-side rendering** with `Error: Cannot find module '@/components/keep/Header'`. Six components imported by the main route (`Header`, `QuickCreate`, `NoteCard`, `NoteEditor`, `SettingsDialog`, `LockDialog`), the whole `src/components/ui/` folder, `src/styles.css` and `src/routeTree.gen.ts` are **missing from this repository** — they were never committed. The feature table below therefore marks every app feature ❌ *as committed*, even where the surviving code files are complete. A Lovable deployment answers at the live URL above (HTTP 200, correct page title and meta), but what it serves could not be verified from this repo, and it is not proof that this code runs. Fixing this means committing the missing files from the Lovable project; no code was changed as part of this README.

**Status legend:** ✅ Working (verified) · ⚠️ Partial / code present but not verified running · ❌ Not working / missing / not available

---

## Table of contents

1. [Code walkthrough video](#code-walkthrough-video)
2. [Feature list A–Z](#feature-list-az)
3. [Code screenshots](#code-screenshots)
4. [What works (verified)](#what-works-verified-7-dec-2026)
5. [What does NOT work / partial](#what-does-not-work--partial-honest-list)
6. [Pages and routes](#pages-and-routes)
7. [How the data works](#how-the-data-works)
8. [Tech stack](#tech-stack)
9. [Run it locally](#run-it-locally)

---

## Code walkthrough video

There is no UI demo video, because the app does not run from this repository (see the warning above). Instead, a **21-second captioned slideshow** walks through the real code files and the actual build/run failure output:

▶️ **[Watch / download the code walkthrough](https://drive.google.com/file/d/1cvh5gXNoOPvt_1lqbbRyGUVEJDvAZfSR/view)** · [Direct MP4 link](https://drive.google.com/uc?export=view&id=1cvh5gXNoOPvt_1lqbbRyGUVEJDvAZfSR)

No GIF tours: nothing in this repo runs, so there is nothing honest to animate.

---

## Feature list A–Z

| Feature | What it does | Status |
|---|---|---|
| Archive view | Archived notes in their own sidebar view | ❌ app does not run as committed (filter code present in `index.tsx`) |
| Attachments | Files attached to a note as base64 data URLs (type defined in the note store) | ❌ unreachable — the editor component that uses it is missing |
| Auth — email/password | Sign up and sign in against `localStorage` (`user:<email>` key) in `AuthCard.tsx` | ❌ app does not run as committed; also ⚠️ the password is stored in **plaintext** (see honest list) |
| Auth — Google sign-in | Google button (`@react-oauth/google`, JWT decoded client-side); needs `VITE_GOOGLE_CLIENT_ID` | ❌ app does not run as committed; client ID is not in the repo |
| Auth callback route | `/auth/callback` immediately redirects to `/` | ⚠️ stub, code present |
| Checklists | Notes can hold checklist items with done states (seed "Groceries" note shows the shape) | ❌ unreachable — create/edit components are missing |
| Color-coded notes | 12 note colors defined in the store (`NOTE_COLORS`) | ❌ unreachable — card/editor components are missing |
| Landing page | Marketing page with the auth card (`Landing.tsx` + `AuthCard.tsx`, both present) | ❌ cannot render — the app entry itself fails on missing imports |
| Locked notes | Notes can be locked with a SHA-256 password hash; unlock dialog compares hashes | ❌ unreachable — `LockDialog` component is missing |
| Markdown notes | Note content supports markdown (seed note demonstrates bold, headers, lists, links) | ❌ unreachable — card/editor components are missing |
| Note labels | Labels array on every note; sidebar has a Labels view | ❌ unreachable; ⚠️ the Labels view has no dedicated filter in `index.tsx` |
| Notes store | Per-user `localStorage` store: create, update, delete, seed notes, settings | ⚠️ code complete in `notes-store.ts`, but never runs because the app entry fails |
| OCR (image to text) | Tesseract.js helpers, one browser-side (`ocr-client.ts`) and one server function (`ocr.functions.ts`) | ❌ nothing imports them — dead code as committed |
| Pinning | Pinned notes get their own section at the top | ❌ unreachable — card component is missing |
| Reminders view | Sidebar entry with a bell icon | ❌ no reminder logic exists anywhere in the repo |
| Search | Full-text search over title, content and checklist items (filter code in `index.tsx`) | ❌ unreachable — `Header` (which holds the search box) is missing |
| Settings | Sort order (modified / created / alphabetical) and trash auto-empty days, stored per user | ❌ unreachable — `SettingsDialog` component is missing |
| Sitemap | `/sitemap.xml` server route with the home page entry | ⚠️ code present, not served in testing because the app fails to start |
| Sorting | Modified / created / alphabetical sort modes in the store and header props | ❌ unreachable — `Header` component is missing |
| Trash + auto-empty | Trashed notes are permanently removed after a configurable number of days (default 7) | ❌ unreachable — card/editor components are missing |

**Count: 20 features — 0 ✅ · 3 ⚠️ · 17 ❌** (all ❌ for one root cause: files missing from the repo, detailed below)

### Claims on the landing page that have no code at all

The landing page (`Landing.tsx`) advertises the following. None of them exist anywhere in this repository, and the README does not claim them:

| Landing-page claim | Reality in code |
|---|---|
| Voice notes with transcription | ❌ no recording or transcription code |
| Real-time collaboration | ❌ no backend, no sharing code |
| Location & time reminders | ❌ no reminder or geolocation code |
| Version history | ❌ no history is kept |
| "Synced and encrypted across every device" / "saved to secure cloud servers" | ❌ contradicts the design: everything is `localStorage` on one device, unencrypted |

---

## Code screenshots

*Rendered from the actual source files on 7 Dec 2026. There are no UI screenshots: the app cannot be run from this repository, and this README does not fake them.*

#### Landing page code — `src/components/keep/Landing.tsx` (present)

<a href="https://drive.google.com/file/d/1u5ukv5JcE8lAO7sM01EvcTaEhDgxYdG1/view"><img src="https://drive.google.com/thumbnail?id=1u5ukv5JcE8lAO7sM01EvcTaEhDgxYdG1&sz=w1280" alt="Landing page source code" width="880" /></a>

#### Auth hook — `src/hooks/use-auth.ts` (localStorage session)

<a href="https://drive.google.com/file/d/1NruhOlKK94hSKRQDRxyODyxRok_85l8d/view"><img src="https://drive.google.com/thumbnail?id=1NruhOlKK94hSKRQDRxyODyxRok_85l8d&sz=w1280" alt="Auth hook source code" width="880" /></a>

#### Notes store, types — `src/lib/notes-store.ts`

<a href="https://drive.google.com/file/d/1HCTWcP1SPQnbMfuZj1Gp6pieo1nGZTeA/view"><img src="https://drive.google.com/thumbnail?id=1HCTWcP1SPQnbMfuZj1Gp6pieo1nGZTeA&sz=w1280" alt="Notes store types source code" width="880" /></a>

#### Notes store, seed + storage — `src/lib/notes-store.ts`

<a href="https://drive.google.com/file/d/1XaFtb_6in1D0z35juA5lheoF3ZkCF9Qi/view"><img src="https://drive.google.com/thumbnail?id=1XaFtb_6in1D0z35juA5lheoF3ZkCF9Qi&sz=w1280" alt="Notes store seed source code" width="880" /></a>

#### Main route — `src/routes/index.tsx` (imports the six missing components)

<a href="https://drive.google.com/file/d/1PvvMaOC0dIdgJ8PdAR4u1QGbWVesd8hn/view"><img src="https://drive.google.com/thumbnail?id=1PvvMaOC0dIdgJ8PdAR4u1QGbWVesd8hn&sz=w1280" alt="Main route source code" width="880" /></a>

#### Verification run — build and dev server both fail as committed

<a href="https://drive.google.com/file/d/1NGNQM-4Aj7c4CS-lUqevdD3oCgFl9P8d/view"><img src="https://drive.google.com/thumbnail?id=1NGNQM-4Aj7c4CS-lUqevdD3oCgFl9P8d&sz=w1280" alt="Terminal capture of the build failure" width="880" /></a>

---

## What works (verified, 7 Dec 2026)

| # | Item | Evidence |
|---|---------|----------|
| 1 | Dependency install | `bun install` completed (625 packages) |
| 2 | Live URL answers | `https://mysecretspace.lovable.app` returns HTTP 200 (redirects to `/MySecretSpace/`) with the correct page title and meta — served by Lovable, not by this repo's code |
| 3 | Notes-store logic | `notes-store.ts` is complete, self-consistent code (types, seed, per-user keys, trash auto-empty, sort) — verified by reading, not by running |

That is the complete list. Nothing in the app itself could be run.

## What does NOT work / partial (honest list)

| # | Item | Status | Detail |
|---|------|--------|--------|
| 1 | Production build | ❌ | `bun run build` fails immediately: `Could not resolve entry module "index.html"`. |
| 2 | Dev server / SSR | ❌ | The server returns a shell page but rendering crashes: `Cannot find module '@/components/keep/Header'` (`ERR_MODULE_NOT_FOUND`). |
| 3 | Missing components | ❌ | `Header`, `QuickCreate`, `NoteCard`, `NoteEditor`, `SettingsDialog` and `LockDialog` are imported by `src/routes/index.tsx` but do not exist in the repo. |
| 4 | Missing UI library + styles + route tree | ❌ | `src/components/ui/*` (Radix wrappers, including the `sheet` used by the sidebar), `src/styles.css` and `src/routeTree.gen.ts` are also absent. |
| 5 | OCR | ❌ | Both OCR helpers exist but are imported by nothing — dead code as committed. |
| 6 | Password storage | ⚠️ | Email/password accounts store the password in **plaintext** in `localStorage` (`user:<email>`). Note-lock passwords, by contrast, are SHA-256 hashed. Anyone with access to the browser profile can read account passwords. |
| 7 | Google sign-in | ⚠️ | Code is present, but it needs a `VITE_GOOGLE_CLIENT_ID` that is not in the repo, and it could not be tested because the app does not start. |
| 8 | Landing-page claims | ❌ | Voice transcription, collaboration, reminders, version history and cloud sync are advertised on the landing page and implemented nowhere (see table above). |
| 9 | Reminders and Labels views | ⚠️ | Both appear in the sidebar; neither has dedicated filtering logic in the main route. |
| 10 | Cloud sync / accounts on other devices | ❌ | By design there is none: accounts and notes exist only in one browser's `localStorage`. Clearing site data deletes everything. |

---

## Pages and routes

| Route | Page | Status |
|-------|------|--------|
| `/` | Landing page when signed out; notes app when signed in | ❌ does not render from this repo (missing imports) |
| `/auth/callback` | Redirects to `/` | ⚠️ stub |
| `/sitemap.xml` | Sitemap with the home page | ⚠️ code present, untested live |

Views inside `/` (sidebar state, not routes): Notes, Reminders, Labels, Archive, Trash.

## How the data works

- **Accounts:** `localStorage` key `user:<email>` holds the password (plaintext — see above); the session is the `auth_user` key. Google sign-in decodes the Google JWT in the browser and stores the same session shape.
- **Notes:** key `keep-notes-v1-user-<email>` holds the full note array; settings under `keep-settings-v1-user-<email>`. First run seeds two notes ("Welcome to MyPrivateSpace" and a "Groceries" checklist).
- **Note locks:** the note stores a SHA-256 hash of the lock password (`passwordHash`), never the password itself.
- **Trash:** deleting sets `trashed` + `trashedAt`; a startup check permanently removes notes older than the configured auto-empty period (default 7 days, 0 = never).

## Tech stack

- **Framework:** React 19 + TanStack Start with TanStack Router, TypeScript, Vite 7 (Lovable TanStack config, base path `/MyPrivateSpace/`)
- **Styling:** Tailwind CSS 4, Radix UI primitives (components missing from this repo — see above)
- **Data:** browser `localStorage` only; no backend, no database
- **OCR:** Tesseract.js 5 (browser helper + a TanStack server function, both currently unreferenced)
- **Auth:** local email/password + Google OAuth (`@react-oauth/google`, `jwt-decode`)
- **Other:** react-markdown + remark-gfm, Sonner toasts, Lucide icons

## Run it locally

```bash
git clone https://github.com/iamartya15/MyPrivateSpace.git
cd MyPrivateSpace
npm install     # or: bun install
npm run dev     # currently fails at render time — see the warning at the top
npm run build   # currently fails — see the warning at the top
```

To make it run, the missing files listed in the honest list above first have to be restored to the repo (they exist in the Lovable project this repo was generated from). Google sign-in additionally needs a `.env` with `VITE_GOOGLE_CLIENT_ID=<your Google OAuth client ID>`.

---

## Author

**Amartya Kushwaha** — B.Tech CSE (AI & ML), R.R. Institute of Modern Technology, Lucknow.
GitHub: [@iamartya15](https://github.com/iamartya15) · LinkedIn: [Amartya Kushwaha](https://www.linkedin.com/in/amartya-kushwaha-70204832b)

## License

MIT — see [LICENSE](LICENSE).

---

*The code screenshots and the walkthrough video in this README were rendered from this repository's source files on 7 December 2026 and are hosted in a [public Google Drive folder](https://drive.google.com/drive/folders/1C_ND7KLjNB6sVaOmDHL6lLmDJA7Jp6ty). No UI screenshots are shown because the app does not run from this repository; the failure output is shown instead. Feature status was verified against the code and an actual install/build/run attempt; anything not verified is marked ⚠️ or ❌ above instead of being claimed as working.*

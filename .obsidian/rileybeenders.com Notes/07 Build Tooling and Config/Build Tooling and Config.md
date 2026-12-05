---
tags: [build, tooling, config]
---

# Build, Tooling and Config

## `package.json`

```json
{
  "name": "rileybeenders.com",
  "version": "3.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "typecheck": "tsc --noEmit",
    "studio": "node studio/server.mjs"
  }
}
```

**Dependencies**: `@vercel/analytics` `^2.0.1`, `@vercel/speed-insights` `^2.0.0`, `framer-motion` `^12.42.2`, `jspdf` `^4.2.1`, `lucide-react` `^1.23.0`, `mermaid` `^11.16.1`, `next` `^16.4.5`, `react` / `react-dom` `^19.2.7`.

**Dev dependencies**: `@types/node` `^26.1.0`, `@types/react` `^19.2.17`, `@types/react-dom` `^19.2.3`, `playwright-core` `^1.63.0`, `typescript` `^6.0.3`. `pdfjs-dist` `^6.3.289` moved from here to the runtime dependencies on 2026-09-27, when the site itself started reading PDFs (`PdfPages`, see [[Project Catalog and Dialog]]); the Studio still serves the same package at `/vendor/pdfjs/` for its previews. `ffmpeg-static` `^5.3.0` (2026-10-25) is the ffmpeg binary the Studio uses to compress uploaded MP4s and cut their poster frames (`studio/video.mjs`); it is imported only when a video is uploaded.

Every range was pinned to a caret on the installed version in the Version 3.1.1 cleanup (2026-09-19, when the package was also renamed from `interactive-resume-starter` 0.1.0 and marked `private`); until then `react`, `react-dom`, `framer-motion`, `lucide-react`, `typescript` and the `@types/*` were `"latest"`, so a fresh install could pick up new majors. Next 16 dev uses **Turbopack** by default.

## `tsconfig.json`

- `strict: true`, target `ES2017`, module/resolution `esnext` / `bundler`.
- `resolveJsonModule: true` — lets `data/*.json` be imported directly as typed modules.
- Path alias: `"@/*"` → `"./*"` (repo root) — used everywhere (`@/data/resumeData`, `@/components/blueprint/...`, `@/types/resume`, `@/lib/gantt`, `@/ResumeBuilder/...`).
- `include` lists both `.next/types/**/*.ts` **and** `.next/dev/types/**/*.ts` — Next 16 writes generated route types under `.next/dev/types/` in dev and `.next/types/` for `build`. `next-env.d.ts` (Next-generated, "should not be edited") flips its two `import` lines between those two paths depending on which command ran last; it is git-ignored since 2026-09-19 so that churn no longer shows up in diffs, and a fresh clone gets it back on the first `npm run dev` / `build`.
- `exclude`: `node_modules`, `Under-Dev-UI` (a folder that doesn't currently exist — a forward-looking exclusion).

## `next.config.mjs`

```js
import { PHASE_DEVELOPMENT_SERVER } from "next/constants.js";

const PRIVATE_NETWORK_HOSTS = ["10.*.*.*", "192.168.*.*", "172.16.*.*" /* …172.31 */, "100.*.*.*", "169.254.*.*", "*.local"];

const nextConfig = {
  reactStrictMode: true,
  devIndicators: { position: "bottom-right" },
  async redirects() {
    return [
      { source: "/about-this-site", destination: "/projects/rileybeenders-com", permanent: false },
      { source: "/more-info", destination: "/projects/rileybeenders-com#tracker", permanent: false },
      { source: "/AutoWinUpdater", destination: "https://raw.githubusercontent.com/RileyBeenders/RB-s-Auto-App-Updater/main/install.ps1", permanent: false }
    ];
  }
};

export default function config(phase) {
  if (phase === PHASE_DEVELOPMENT_SERVER) return { ...nextConfig, allowedDevOrigins: PRIVATE_NETWORK_HOSTS };
  return nextConfig;
}
```

The config is a phase function (2026-09-19, replacing the `ALLOWED_DEV_ORIGINS` env var and `.env.local`). `allowedDevOrigins` is Next's cross-origin check for `/_next` dev resources — it matches the **hostname in the browser's address bar** (the Origin header), never the client's IP, so it cannot single out a phone. In development it now allows every private-network hostname pattern (one `*` per dotted segment is how Next's matcher works; `**` only leads), which is what lets Fast Refresh connect when the site is opened at this machine's LAN address. Which devices actually get in is decided per device by the Studio's gate (below). `devIndicators` moves the Next dev overlay to the bottom-right because the pages' Back to Top control owns the bottom-left. `redirects()` holds three temporary (307) redirects: the two pages the Blue Sheet redesign folded into the site's own catalog entry (`/about-this-site` → `/projects/rileybeenders-com`, `/more-info` → `/projects/rileybeenders-com#tracker`, 2026-11-08; see [[Routes Overview]]) and the `/AutoWinUpdater` short link to the RB's Auto App Updater install script (sources match case-insensitively). No image domains, rewrites, or experimental flags.

## Environment variables — `.env.example` (2026-11-08)

The site builds and runs with no environment at all; only the message form needs any. `.env.example` (tracked) documents them; copy it to `.env.local` (git-ignored by `.env*.local`) locally, and set them in the Vercel project for the beta and production deployments:

| Variable | Read by | Meaning |
|---|---|---|
| `RESEND_API_KEY` | `app/api/contact/route.ts` | The Resend key for the verified sending domain. Never public. Without it (or without `CONTACT_TO`) the route answers 503 and `ContactForm` opens the visitor's mail app instead |
| `CONTACT_TO` | the same | The one inbox messages land in, intended `contact@rileybeenders.com` (not created yet) |
| `CONTACT_FROM` | the same | The verified sender, e.g. `"RileyBeenders.com <contact@rileybeenders.com>"`; defaults to `<person.name> <contact@rileybeenders.com>` |

The other variables in play are set by tooling, not by hand: `NEXT_PUBLIC_STUDIO_URL` (by `npm run site`, development only, for the Edit in Studio control), `SITE_PORT` / `STUDIO_PORT` / `NEXT_PORT` (optional launcher ports), `SITE_URL` (the scripts' target, default `http://localhost:3000`), and `VERCEL_GIT_COMMIT_SHA` (read by `lib/build-stamp.ts`). The home page's GitHub calendar needs no token (`lib/github.ts` reads the public contributions fragment).

## `.gitignore`

```
node_modules
.next
out
.env*.local
.DS_Store
*.log
*.tsbuildinfo
next-env.d.ts                      # generated by next dev / next build
tmp/                               # scratch: browser profiles, PDF runtimes, one-off scripts
private/                           # career notes held back from the public repo; local only, not backed up
**/.obsidian/workspace.json        # Obsidian per-device pane state
**/.obsidian/workspace-mobile.json
.vscode/settings.json              # personal editor settings (extensions.json stays tracked)
.studio-backups                    # the Studio's rolling backups
.claude/worktrees                  # Claude Code checkouts
.impeccable/live/server.json       # live-mode runtime state; critique/ is timestamped run output
.impeccable/critique/
```

Most of these arrived in the 2026-09-19 cleanup (`tmp/` alone had been committing ~2,800 files). The vault (this documentation) is tracked — only the two per-device Obsidian workspace files are ignored. When editing vault notes, stage them normally.

## Running locally

```bash
npm install
npm run site            # site http://localhost:3000 + Studio http://localhost:3001, one Ctrl+C
```

`npm run site` (2026-09-19) runs `studio/site.mjs`: one Node process hosts the **device gate** on :3000 and the Studio on :3001, and spawns `next dev -H 127.0.0.1 -p 3010` behind the gate (ports movable with `SITE_PORT` / `STUDIO_PORT` / `NEXT_PORT`; child output is prefixed `next`). It checks all three ports first and prints the LAN URL to type on a phone. `npm run dev` alone is now `next dev -H 127.0.0.1` — loopback only, no gate, no Studio control. On Windows PowerShell, if script execution is disabled, use `npm.cmd` directly or run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once. `.claude/launch.json` defines four servers for the Claude desktop app's preview pane: `site` on :3000, `dev` and `prod` on :3000 (`autoPort`), `studio` on :3001.

### Moving between the site and the Studio

In development every page renders `components/blueprint/StudioLink.tsx` — a fixed bottom-right "Edit in Studio" pill that opens `http://localhost:3001/#<file>` for the page's data file: `#summary` on `/`, `#projects` on `/projects`, `#contact` on `/contact`, `#projects/<id>` on `/projects/<id>` or when the hash names a project (`#project-<id>`, with any `-case-study` suffix dropped), and `#aboutSite` for the site's own entry, `rileybeenders-com` (2026-11-08). It renders only when `NEXT_PUBLIC_STUDIO_URL` is set (the launcher sets it) and the page is on a loopback host, and is absent from production builds (`app/(site)/layout.tsx` reaches it through a `next/dynamic` import that only the development branch of a `process.env.NODE_ENV` check contains). The Studio reads that hash on load and on `hashchange`, keeps it current with `replaceState` as you move around, and its "Open on the site" points back at the page (and the project anchor). Both links reuse one named window (`rileybeenders-studio` / `rileybeenders-site`), so a click into the Studio is a fragment navigation that never reloads it. `scripts/capture-site-screenshots.mjs` hides the control.

From 2026-09-27 to the Blue Sheet redesign (2026-11-08) the projects page added a **Photo mode** pill above it under the same conditions (`components/projects/PhotoMode.tsx`, deleted with the redesign; see [[Blueprint Press (2026-08 to 2026-11)]]), which saved from the page itself. The Studio side is still in `server.mjs` with no caller: `POST /api/photo-place` `{ project, index, src, place | null }` the one Studio endpoint that answers another origin: it answers the CORS preflight and sets `Access-Control-Allow-Origin` only for an `http:` origin on `localhost` / `127.0.0.1` / `[::1]` (any other `Origin` gets 403), and requires a JSON content type, so the browser must preflight and a plain cross-site form post can't reach it. It reads `projects.json` fresh (no revision needed), refuses with 409 when `src` no longer sits at `index`, cleans `place` (whole `at` ≥ 0, `side` left/right, `width` clamped to 15–70 and rounded to 0.1), sets or deletes that one key, and writes through `writeDataFile` (backup + atomic rename), so the file round-trips byte-for-byte apart from it. Because it writes behind the Studio's back, the editor (`refreshUntouched()` in `ui/studio.js`) re-reads every loaded file with no unsaved edits when its window regains focus and adopts the newer copy with a toast; a file with edits keeps them and its save still reports the change on disk.

### The device gate (letting a phone in)

`studio/gate.mjs` is a dependency-free reverse proxy (HTTP + websocket upgrade, Host header preserved, `x-forwarded-*` added) in front of `next dev`. Per client address: loopback always passes; a private address (RFC 1918, 100.64/10, link-local, IPv6 ULA/link-local) passes only while a grant in `studio/access.mjs` covers it; anything else gets a 403. A turned-away device gets a page showing its own address that reloads every 4 s, and the gate records the knock. Grants (`{ address, prefix, label, createdAt, expiresAt }`) last 1/4/8/24 h or `null` = until the server stops; timed ones persist in the git-ignored `.studio-access.json`; only private addresses no wider than `/16` (IPv6 `/48`) can be granted; revoking or expiry also destroys that device's open sockets (its HMR connection). The Studio's **Devices** panel (`studio/ui/devices.js`, `/api/access` GET/POST/DELETE, loopback-only like the rest of the API) shows the LAN URL, the knocks with one-click Allow, the active grants with a countdown and Revoke, and an add-by-address form; it polls every 5 s (2.5 s while open) only when a gate is running in the process. Under plain `npm run studio` it reads "Gate off".

`npm run typecheck` runs `tsc --noEmit` — no separate lint script. Markdown is linted by the editor's markdownlint extension against `.markdownlint.jsonc` (2026-09-19), which turns off the line-length rule and carves out the generated `DESIGN.md`'s repeated headings, bold-line opener and front-matter `title:` role.

### The Studio

```bash
npm run studio          # http://localhost:3001 — set STUDIO_PORT to move it
```

`studio/server.mjs` is a Node server with no dependencies of its own (it borrows `sharp`, Next's optional dependency, for thumbnails; serves the `pdfjs-dist` package's browser build at `/vendor/pdfjs/` so the editor can draw a PDF's first page; and since 2026-09-27 loads `playwright-core` through `studio/linkedin.mjs` to capture a LinkedIn post — see [[Career Content]]) that edits the site's JSON in a browser instead of by hand. It is not a Next route, binds to `127.0.0.1` only and refuses non-localhost `Host` headers, so it can neither deploy nor be reached by DNS rebinding. Its `FILES` allow-list is the only thing it can read or write — thirteen files, in the order the site reads them: `homePage` (2026-09-26), `summary`, `experience`, `skills`, `education`, `projectsPage` (2026-09-26), `projects`, `proofs`, `contact` (added 2026-09-15), `moreInfo`, `aboutSite` (2026-09-17), `header` ("Site Settings": the visibility switches, palette and fonts), `interface` ("Navigation & labels", 2026-09-26; see [[Data Layer and Types]]). Every save backs the previous version up into `.studio-backups/` (25 per file), writes to a temp name and renames into place, and is refused if the file changed on disk since it was loaded. The image picker browses `public/project-images/` and `public/project-artifacts/` **including subfolders** (since 2026-09-15 — `project-images/ICARUS-Lite/` is how the published project's photos are picked), uploads are image-only, sanitized, never overwrite, and capped at 16 MB. Since 2026-09-26 the picker is a small Explorer window (`ui/files.js`, replacing the old "All folders" filter plus "Upload into" / new-subfolder foot): an address bar of crumbs with Up, folders first then files in natural name order, click / Ctrl / Shift selection, double-click or Enter to open or choose, Upload (several files) and New folder (Ctrl+Shift+N, named inline) into the open folder, F2 rename in place, Delete with a note of where a file is still used (folders only when empty), and HTML5 drag of selected tiles onto a folder tile or crumb to move them, or of desktop files onto the grid / a folder to upload. New server routes: `POST /api/folders` `{ parent, name }`, `DELETE /api/folders/<path>` (empty only; Thumbs.db / desktop.ini ignored), `POST /api/move` `{ from, to }` (move or rename a file or folder; a PDF's `.pdf.png` preview travels with it; no overwrite, no folder into itself, same file extension, roots fixed), `GET /api/refs?src=`. A move rewrites every string equal to the old path, or under a moved folder, in all thirteen `FILES` (backed up via `writeDataFile`) and returns each file's revision before/after; the editor's `followMove` applies the same rewrite in place to its open docs and their saved baselines and adopts the new revision when it held the old one, so a move is neither a dirty change nor a save conflict. A path named by source outside those files (`components/projects/diagrams/themed.ts` / `flows.ts`, `scripts/capture-site-screenshots.mjs`, `scripts/unifi-topology.mjs`; scanned across app, components, lib, scripts, types, data, ResumeBuilder) is refused with the file that names it. A fixed **Files** button in the Studio's bottom-right corner (`#files-button` in `ui/index.html`, `.files-launch`: the site's `StudioLink` pill in the Studio's square vocabulary, with an accent-mixed edge and everything in em off `font-size: clamp(14px, 0.35vw + 9px, 14.5px)`: 128×55 at 1280px wide, capped at 132×57 from ~1570px (a 19px cap read as too large on a big display; 14.5px is halfway between that and the original 91×37); the editor pane's bottom padding went 96 → 128px so a form's end still clears it) opens the same window with `{ manage: true }`: PDFs shown, Copy path (clipboard) and Open in place of Cancel/Choose, double-click opens a file in a new tab; it resolves null and the form repaints if anything moved. In both modes the foot appends where a single selected file or folder is used (`/api/refs`, 150 ms after the selection settles, cached until the next repaint). Every image the editor draws (card thumbs, field previews, the picker grid) is requested through `/api/thumb?src=&w=` (2026-09-20): `thumbImage(src, cssSize)` in `ui/fields.js` asks for the slot's longest edge × `devicePixelRatio`, the server snaps it up to 96/192/320/480/640/960/1280, resizes with `sharp` (`rotate()` for EXIF, `fit: inside`, no enlargement) to WebP q78, and caches the result in git-ignored `.studio-cache/thumbs/<sha1(path|mtime|size|w)>.webp` with an ETag so the browser revalidates to 304; SVG/GIF pass through (a GIF asked for with `&speed=` is retimed in memory by `studio/gif.mjs` for the playback slider's preview — see [[Career Content]]), and without `sharp` (or on a resize error) the original is served — the `<img>` also falls back to the original on error. This is what stopped the projects page dragging: the ICARUS-Lite photos are 4500–6000px, 5–10 MB JPEGs, and the card thumbs had been decoding all of them at full size. Field order in `ui/schema.js` is key order on disk and empty optional fields are dropped, so an untouched entry round-trips byte-for-byte. Since 2026-09-19 `server.mjs` exports `startStudio({ port, siteUrl, store })` so `site.mjs` can host it in-process beside the gate (sharing one `AccessStore`), and still runs on its own via a direct-run guard; `/api/files` also returns `siteUrl` and whether a gate is running. Since 2026-09-26 it also serves the site stylesheets named in `SITE_STYLES` read-only at `/site/<name>` (`app/(site)/bullet-link.css` and `skill-pills.css`, both linked from `ui/index.html`), so a preview is drawn by the site's own rules: the `motionChoice` field type in `ui/fields.js` renders a card per option with the real thing on a patch of the site's paper, playing its hover state through `data-hover` while the card is hovered or focused. `field.preview` picks what it draws (`MOTION_PREVIEWS`: `readMore` the button, `skillBorder` a linked skill pill, `skillReveal` the pill with its hover card on the border chosen beside it, in a taller stage and a wider grid), and `field.repaint` redraws the form on a choice so previews that show it follow (the Read more and Border pickers). Its colors come from `ctx.site` (`siteLook()` in `ui/studio.js`): `sitePaletteColors(theme)` in `ui/schema.js` resolves Site Settings' palette, saved or not, to paper, white, ink and accent plus the on-accent pick and the pill-text / muted / rule tints for both modes (each preset carries `swatch` and `swatchDark` seeds including `white`, hand-synced with `lib/palettes.ts`), and the stage switches to the dark set with the Studio's own theme; `ctx.site` also carries the Read more label and animation and `sampleSkill`, the shortest-named real linked skill whose target is published. The editor loads `header`, `interface` and `skills` at boot, beside `projects` and `proofs`, for that. A `stringList` with `linksName` (the Skills schema's `items`, `linksName: "links"`) gets a link picker per row (`listLinkSelect`: No link / Projects / Proofs from `ctx.refs`, drafts marked, since `buildRefs` now flags `draft`); links are keyed by the row's text, follow it as it is retyped, and `normalize` writes them after the list in item order, one per item, dropping any whose item is gone. The Skills rail subtitle counts them. `studio/README.md` covers adding a field or a file and letting a phone in.

## Deployment signal

No explicit deployment config (no `vercel.json`), but strong indirect evidence of **Vercel** hosting: `@vercel/analytics` and `@vercel/speed-insights` are both mounted in the root `app/layout.tsx`, and `app/api/resume-pdf/route.ts` sets `CDN-Cache-Control` and `Vercel-CDN-Cache-Control` headers (meaningful only on Vercel's edge). The one GitHub Actions workflow (below) is not a deploy step — it only maintains the site entry's data (`about-site.json`). The Blue Sheet branch (`design/UI_Refresh`) is meant to run first as **beta.rileybeenders.com** — not yet pointed — before it merges to `main`.

## `scripts/` and `playwright-core` (2026-09-17)

`package.json` gained one devDependency, `playwright-core`, used only by the scripts to drive the machine's own Chrome or Edge headlessly (`channel: "chrome"` → `"msedge"`; no browser download). The top-level `scripts/` folder holds three plain Node ESM scripts, run with `node scripts/<name>.mjs` against a running `npm run site` (or `npm run dev`), none part of the Next build:

- `capture-site-screenshots.mjs` — recaptures the site entry's screenshots in both themes: the home hero, the full home page, `/projects` scrolled to `.project-grid`, the timeline (`.pbody .tl`) on `/projects/rileybeenders-com`, and the Studio (targets updated 2026-11-08 from `.pj-entry` and `/about-this-site`). The 2026-11-08 run retook all but the `studio-*` pair (the Studio was not running). See [[Site Project (About this site)]].
- `site-stats.mjs` — git-derived stats and key-commit candidates for the site entry; `--write` refreshed them on 2026-11-08 (195 commits).
- `check-anchor-hydration.mjs` (2026-09-18) — every `<a>` and `<Link>` on the site carries `suppressHydrationWarning`, because a browser extension on Riley's machine stamps `contenteditable="false"` and `style="cursor: pointer"` onto anchors before React hydrates, which otherwise logs "A tree hydrated but some attributes … didn't match" for every link. The script reproduces that extension with an init script, loads every route (or the ones passed as arguments; since 2026-11-08 the defaults are `/`, `/projects`, `/projects/rileybeenders-com`, `/projects/icarus-lite` and `/contact`) at 1440×900, and fails if any route logs a hydration message — so a new link can't quietly regress it.
- `check-about-site.mjs` (2026-09-19) — validates `data/site/about-site.json` before it is committed: ISO dates in order, a known `era` and a title and summary on every timeline entry, at most one `present` entry (and no hash on it), every `hash` a real commit in the checkout (`git cat-file -e`), `linkFrom` and `screenshotId` pointing at things that exist, the six stat labels present with whole-number values, both captures on every screenshot. Exit 1 with a list of problems. No dependencies, so it also runs on the CI runner. (`site-stats.mjs` was fixed the same day to count skills under `.agents/skills/` — after the Sep 19 move it had been reporting 15 instead of 23; since the 2026-10-17 move back it counts `.claude/skills/`.)
- `unifi-topology.mjs` (2026-09-26) — `node scripts/unifi-topology.mjs <export.svg> <slug>` redraws a UniFi network topology SVG export in Blueprint Press and writes `public/project-artifacts/unifi-network/<slug>.svg`. It keeps the exporter's layout and swaps the drawing: square hairline sheets over the blueprint grid, Instrument Serif titles, a title block for the device/network/client counts, accent two-digit VLAN numerals in place of per-VLAN hues (access points get VLAN tags instead of coloured dots), link speed as line weight, and idle networks as a four-column schedule. Every colour is `var(--token, Electric fallback)` with a `prefers-color-scheme: dark` fallback set, and all selectors are scoped to the SVG's id so it can be inlined. It fails if a hard-coded colour survives or the export's format has changed. Needs no running server. Re-run it on a fresh export to update a diagram.

## GitHub Actions — `.github/workflows/site-timeline-sync.yml` (2026-09-19)

The repo's only workflow. On every push to `main` (and via *Run workflow*) it runs the `site-timeline-sync` procedure unattended through Claude Code and commits the result. It is **two jobs in one file**, because `anthropics/claude-code-action` refuses the `push` event outright ("Unsupported event type: push" — the first two runs on 2026-09-19 failed in 13 seconds on exactly that): the `dispatch` job (`if: github.event_name == 'push'`, `permissions: actions: write`) just runs `gh workflow run site-timeline-sync.yml --ref main -f before=<event.before> -f after=<sha>`, and the `sync` job (`if: github.event_name == 'workflow_dispatch'`) is the dispatched run — the same job *Run workflow* starts by hand, with blank inputs:

1. `actions/checkout@v5` of `main` with `fetch-depth: 0` (the stats count every commit and the validator checks hashes), `actions/setup-node@v5` on Node 22 — no `npm ci`, the scripts have no dependencies.
2. `node scripts/site-stats.mjs` for the log, then `anthropics/claude-code-action@v1` with `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}` (a token from `claude setup-token`, so runs bill to the Claude subscription; the commented alternative is `anthropic_api_key` for API billing), a fixed `prompt` that names the push range from the inputs (or says the run was started by hand) and points at the skill's **Unattended runs** section, and `claude_args` of `--max-turns 40` plus an `--allowedTools` list limited to reading, editing, the two scripts, and read-only git (`log`, `show`, `diff`, `status`, `rev-list`). Claude cannot commit, push, or run anything else.
3. `node scripts/check-about-site.mjs` — a failing validator fails the job before anything is committed.
4. Commit and push, if anything changed: `git add` of `data/site/about-site.json` and the vault folder only, author `github-actions[bot]`, subject "Update the site timeline after \<sha\>" when a `hash` / `title` / `era` line changed, otherwise "Refresh the site stats after \<sha\>", then `git push origin HEAD:main` and a job summary.

Bot actor: the stage 2 run is started by the `github-actions` bot, and `claude-code-action` refuses bot-started runs by default, so the Claude step sets `allowed_bots: "github-actions"`. It names that one bot and never `*`, which on a public repo would let any App start a run.

Push auth: `claude-code-action` clears the credentials `actions/checkout` stored, so the final step pushes to an explicit `https://x-access-token:${GITHUB_TOKEN}@github.com/...` URL with the job's own token rather than to `origin`.

Loop safety: a `workflow_dispatch` fired with `GITHUB_TOKEN` *does* start a run (one of GitHub's two documented exceptions — that is what stage 1 relies on), but the commit stage 2 pushes with the same token never fires the `push` trigger, so the chain ends there. A job-level `concurrency` group on `sync` queues syncs so a second push waits for the first run's commit; the dispatch job stays outside the group so it never displaces a pending sync. Permissions are `contents: write` (the push) plus `pull-requests: write` / `issues: write` for the action itself; a 20-minute job timeout. What it deliberately does *not* do: recapture screenshots (no dev server in CI — a local `site-timeline-sync` run does that, prompted by the run's summary), or edit anything beyond the data file and the site entry's vault note (its prompt still names the old path, `02 Components/About This Site Page.md`, which is now a redirect stub to [[Site Project (About this site)]]; the prompt should be updated). Trade-off to know about: because the commit count is one of the six stats, most human pushes are followed by one bot commit (and one Vercel deploy). The token has to be added once as a repository secret under *Settings → Secrets and variables → Actions*; if `main` ever gets a branch-protection rule that blocks direct pushes, the final step will fail and the workflow would need to open a PR instead.

## Web fonts

The site's fonts are not files in the repo: `app/(site)/layout.tsx` loads ten Google faces through `next/font/google`, which self-hosts them at build time and exposes each as a CSS variable. They are Instrument Serif (400), **Instrument Sans** (400, 500, 600, 700) and **Azeret Mono** (400, 500), both added for Glass Tile on 2026-11-09, then Spectral, Playfair Display, Fraunces, Source Serif 4, Inter, Space Grotesk and IBM Plex Mono. The layout points `--bp-font-header`, `--bp-font-subheader`, `--bp-font-body` and `--bp-font-mono` at the four the Studio picked (`header.json` `fonts`; today Instrument Sans for the first three and Azeret Mono for small labels). The list of options lives in `lib/fonts.ts` and, by hand, in `studio/ui/schema.js`; keep the two in step. The only font files on disk are in `assets/fonts/`, for the Satori-rendered social card and apple icon.

## The Studio's own design (2026-09-18)

`studio/ui/` was reworked after the first `$impeccable critique` of it (Operate mode; see [[Impeccable Design Workflow]]). The mechanics described under **The Studio** above (`server.mjs`, the allow-list, backups, the revision guard) were untouched by it; the shell changed (and it still wears this Blueprint Press world: neither redesign of November 2026 touched `studio.css`, only `schema.js`, whose palette and font pickers carry the new presets and faces):

- **Viewport-locked panes.** `body` is `100dvh` with `overflow: hidden` at desktop width, so the rail, the list, and the editor scroll independently instead of the page growing to the form's height (it was 6,786px on a project, 42,894px on About this site). Under 1080px the page scrolls as a whole again. Since 2026-09-26 the editor fills its pane: the 994px cap on `.detail-head` / `.detail-tabs` and the 820px form column (`.detail-body`, now `minmax(0, 1fr)`, `150px minmax(0, 1fr)` with the index) are gone, as is the 72ch cap on the prose textarea and its word count, so the sheet runs to the window's right edge with the same `clamp(18px, 3vw, 40px)` gap as on its left, next to the entry list (measured 48/48px at 1280 wide, 50/50 at 1920 and 2560; form 691 → 1,328 → 1,968px). `scrollbar-gutter: stable both-edges` on `.detail` keeps the two gaps equal and stops a sideways shift when the scrollbar comes and goes. Help text (64ch) and the GIF / PDF / crop panels keep their own widths.
- **The site's world.** Square corners everywhere but the two switches; the 16-inside-96 blueprint grid at the site's 4.5% / 8.5% ink; the monogram as favicon and brand mark with "Studio" as a tracked label; the entry title in a system serif (`--serif`); the form as a paper sheet with a hairline; three surface tiers mixed from the preset's ink and paper (2026-09-26: light = white page, rail `--chrome-rail` #f1f1f2, top bar `--chrome-top` #e8e8e9; dark = top bar #000, rail #0f0f0f, page `--paper` #1a1a1a with `--panel` #242424 lifted above it), the open rail item in the page's color, and 2px `--rail-rule` dividers between page groups; the site's 2px accent focus ring on every control; no second (green) hue — on-states, the live eye, and the "On the site" tag use the accent.
- **Contrast.** The Studio's pre-computed tints follow the site's re-weighted ramp (`muted` `#6b6c70` light / `#a3a3a3` dark, `faint` `#8b8d90` / `#808080`); help text is 13px muted, labels ink-soft, placeholders muted, legends ink, "Delete" ink with an accent border. Nothing text is set in `faint` or below 11px.
- **Hidden entries are drafts.** Strikethrough is gone: a muted name with a DRAFT caption, a small accent dot on live entries, and the list header counts them ("1 on the site · 8 drafts"). The detail tag reads "On the site" / "Draft · not on the site" and only appears on files with a visibility switch.
- **Text boxes fit their text** (2026-09-26). Every textarea (plain, accent-phrase bullets, paragraph rows) goes through `autoGrow()` in `ui/fields.js`: sized to its content with no scrollbar and never shorter than its `rows`, refitted on each keystroke, on focus, and whenever its width changes (a `ResizeObserver`: window resize, a card opening), so a save's repaint no longer collapses a long entry back to a scrolling box. Dragging the corner handle taller sets a floor that holds while typing; the box can't be dragged shorter than its text. Measuring keeps the editor pane's scroll position. This replaced `field-sizing: content`, which only some browsers support.
- **The long form.** Object-list cards (gallery images, bullets, matches) are `<details>` whose summary is built from the card's own content (alt or caption or filename, a bullet's first line), open only when the list is short, the user opened it, or it was just added; a sticky margin index in the site's section-index pattern lists the sections of the entry (summary, gallery, bullets, groups) when there are three or more. **Project tabs** (2026-09-26): a project entry (4,727px tall for ICARUS-Lite) is split by `tabs` in its schema into Overview (name/ID and category/order share rows, visibility, summary, status, dates; ~1,100px), Gallery, Bullets (each with its count) and Case study (`additionalInfo` unwrapped onto the tab with its help as the lead, then the proof link; relabelled from the stale "Proof detail … slides in from the right"); an ARIA tablist with ←/→/Home/End, the open tab kept per file across entries and written to the hash as `#projects/<id>/<tab>` (omitted for Overview, so the site's `#projects/<id>` links are unchanged and don't reset the tab), and a row sticky at the pane top (`top: -22px` against the pane's padding) whose background is the `--grid-lines` grid with `background-attachment: fixed`, so it is invisible at rest. A field no tab names lands at the end of the first tab. Tabs only group rendering; `normalize` still walks `schema.fields`, so saves round-trip byte-for-byte.
- **Save lifecycle.** Status cycles Unsaved changes → Saving… → Saved 11:42 pm (from the server's `savedAt`); the toast names the entry and the number of changed fields; a save refused because the file changed on disk keeps the unsaved copy in `sessionStorage` and restores it after the reload, marked dirty. Delete, Revert, and image deletion use the Studio's own `<dialog>` confirm instead of `window.confirm`.
- **Small things.** `aria-current` on the active rail and list item; `aria-live` on the status; names on every list-tool button and list-row input; every reorderable list (the entry list, gallery cards, bullets, list rows) is dragged by a three-line grip (open hand at rest, closed while held; `makeSortable` / `gripHandle` in `ui/fields.js`, since 2026-09-26, replacing the up/down arrow buttons; reworked the same day to the dnd-kit model: a 4px threshold before anything lifts, the entry follows the pointer while its neighbours slide aside with 180 ms transforms, it settles into the gap on release and only then does the data move and repaint, Escape cancels, the pane auto-scrolls near its edges, and a nested list's grip moves only its own list), and a focused grip moves with ↑/↓; Alt+↑/↓ still reorders the focused list entry; the Save button's tooltip says Ctrl+S; "Open on the site" points at the page the file renders (and at `#project-<id>` for a project) in one reused window; the image picker starts in the current image's folder, keeps the current tile in view, and states the 16 MB limit up front; the slug field lowercases as its help promised.

## Related
- [[Architecture and Data Flow]]
- [[Routes Overview]]
- [[Impeccable Design Workflow]]
- [[Home]]

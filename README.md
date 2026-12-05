# RileyBeenders.com

***

'RileyBeenders.com' is a resume-shaped portfolio website designed to complement a traditional ATS-friendly resume PDF. The PDF remains the official application document, while the website is the evidence layer behind it: the same career data, every claim traced to the site's data files, with the projects that back the resume's lines one click away. The home page reads as the resume at rest (experience, skills, education, a GitHub activity calendar, and a contact form), and each resume bullet that a project supports links straight to it.

The current design, Glass Tile (November 2026, set to run first at beta.rileybeenders.com before replacing the main site), sets that content on a grid of rounded tiles under a floating glass nav, with light and dark themes, palettes and fonts chosen in a local editor, the Studio. The home page opens on a bento of tiles (the hero, the current role, location, education, the GitHub calendar, this site, and contact). Project tiles morph into a dialog with the gallery, write-up, and full case study, and each project also has its own page under `/projects/<id>`. The site documents itself the same way: `/projects/rileybeenders-com` is its own case study, with a commit timeline, the tools and agents that maintain it, and the live job-application tracker that the tables in [README_APPLICATION_STATUS.md](README_APPLICATION_STATUS.md) mirror.

Feel free to look at the long road I have been on over the last few years trying to obtain my dream job. I have it all documented here in [README_APPLICATION_STATUS.md](https://github.com/RileyBeenders/rileybeenders.com/blob/main/README_APPLICATION_STATUS.md).

***

# Running the Local Environment

```bash
npm install
npm run site
```

One command brings up both halves of the local environment and stops both on
Ctrl+C:

| | URL | What it is |
| :-- | :-- | :-- |
| **Site** | `http://localhost:3000` | `next dev` with Fast Refresh, behind the device gate (below) |
| **Studio** | `http://localhost:3001` | the content editor, reachable from this machine only |

If you are running these commands in Windows PowerShell and see `running scripts is disabled on this system`, use the command shim instead:

```bash
npm.cmd install
npm.cmd run site
```

If you want to keep using `npm` directly in PowerShell, run this once in an elevated terminal:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**Moving between the two.** Every page of the dev site has an **Edit in Studio**
control in its bottom-right corner that opens the Studio on the file that page
is built from (and on the project entry, when the URL names one). The Studio's
**Open on the site** button is the way back. Each direction reuses one window,
so neither side multiplies into tabs and unsaved Studio work is never lost.

**Testing on a phone or tablet.** The dev server listens only on this machine;
the gate on port 3000 is what other devices reach, and it turns them away until
you let them in:

1. On the phone, open the address the terminal printed at startup
   (`http://<this machine's LAN IP>:3000`). It shows a "not allowed in yet" page
   with the phone's address.
2. In the Studio, open **Devices**. The phone is listed under *Waiting at the
   door* — click **Allow**. The page on the phone loads the site by itself.

Access is temporary (1 hour to 24 hours, or until the server stops) and can be
revoked from the same panel. Only local-network addresses can be allowed, a
range no wider than one network (`10.1.1.0/24`) is the most a grant can cover,
and nothing off the local network gets in at all. The list lives in the
git-ignored `.studio-access.json`.

Each half also runs on its own: `npm run dev` for the site alone (loopback only,
no gate, no Studio control) and `npm run studio` for the editor alone. Ports can
be moved with `SITE_PORT`, `STUDIO_PORT`, and `NEXT_PORT` (the private port
`next dev` listens on behind the gate, 3010).

***

### Editing Content — the Studio

Site content lives in the JSON files under `data/`. Rather than editing those by
hand, use the Studio: a local editor that reads and writes the same files
through a browser. It starts with `npm run site` (or alone with `npm run studio`)
at `http://localhost:3001`; save there, and the site on port 3000 hot-reloads
with the change.

- **Local only.** The Studio is a standalone Node server; it is not part of the
  Next app and never ships to production. It binds to the loopback interface, so
  nothing outside the machine can reach it — not even a device you have allowed
  onto the dev site.
- **Projects and proofs** get a purpose-built editor: reorder them, edit bullets,
  build the image gallery, and cross-link a project to its proof.
- **Show / hide.** The eye icon next to a project or proof writes
  `"visible": false` into the JSON. The entry stays in the file — and in the
  Studio — but drops off the public site. History is kept; visibility is not.
- **Images.** Upload straight into `public/project-images` or
  `public/project-artifacts`, or pick from what is already there. The editor
  shows every image as a small resized copy sized to its box (cached in the
  git-ignored `.studio-cache/`), never the multi-megabyte original.
- **Saves are guarded.** Every save writes the previous version into
  `.studio-backups/` (git-ignored, last 25 kept), and a save is refused if the
  file changed on disk since it was loaded.
- **Devices.** The panel that lets a phone or another machine on the local
  network open the dev site for a while — see *Testing on a phone or tablet*
  above.

***

### Tailored Resume Builder

Each application gets its own resume, written for that one posting. The builder
is an agent skill, `create-custom-resume-pdf` (`.claude/skills/create-custom-resume-pdf/SKILL.md`),
not a script: run `/create-custom-resume-pdf` in Claude Code (or `$create-custom-resume-pdf` in Codex)
from the repo root. The agent lays the resume out as an HTML page and prints it
to PDF with headless Chrome. It never touches the site's own `/api/resume-pdf`
generator.

- **Two questions first.** It asks how many pages the resume should be
  (1 is recommended) and which posting in `2.JobsApplliedTo/` to use. Nothing
  starts until it has both. Near-miss folder spellings such as `JobsAppliedTo`
  still resolve.
- **Reads the posting.** It pulls the company, title, location,
  responsibilities, qualifications, and the keywords the posting repeats or
  stresses. Where the posting and `data/home/skills.json` spell a skill
  differently, the resume uses the posting's wording.
- **Evidence only.** Every claim is checked against the live site and the same
  JSON the site is built from: `data/header.json`, `data/home/*.json`, and
  `data/projects/projects.json`. It can reword a real claim to match the
  posting, but tools, credentials, industries, dates, or metrics the data
  doesn't support are left out and listed as gaps. When an older resume
  disagrees with the current data, the current data wins.
- **Fills the pages.** The last page should end near the bottom margin, not
  halfway down. It adds supported content first (more experience bullets,
  Filament Innovations split into its separate roles, a Selected Projects
  section, the full certification list), then scales every vertical gap
  together, about 0.8x to 1.7x the reference spacing. It never shrinks the body
  text and never pads. If the evidence runs out, it says so.
- **Same look every time.** Layout follows the reference resume
  `output/pdf/Riley_Beenders_Disney_Principal_Ride_Control_Software_Engineer_Resume_v2.pdf`:
  US Letter, one column, Arial, navy headings, with the phone, email, website,
  and LinkedIn links in blue and underlined. On multi-page resumes a heading
  always stays with its first bullet, and a bullet never splits across pages.
- **Checked before delivery.** Exact page count at 612 x 792 pt, the lowest
  line on the last page at y >= 726 pt, every link clickable, no clipping or
  overlap, the posting's supported keywords present, and none of the gaps
  slipped back in. It returns the PDF link with the measured page fill.
- **Where the files go.** The resume is saved to `output/pdf/` as
  `RileyBeenders_<Company>_<Job_Title>.pdf` (`_2-Page` is appended for 2-page
  versions). The copy actually submitted goes into `1.ApplicationsUsed/` with the
  application's ID in front (for example `019_...`). The tracker above and the
  application's page in the Obsidian vault are then updated through the
  `sync-charts` and `vault-sync` skills.

<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: no-preference)" srcset=".github/readme-art/mobile.gif">
  <source media="(max-width: 640px)" srcset=".github/readme-art/mobile.png">
  <source media="(prefers-reduced-motion: no-preference)" srcset=".github/readme-art/desktop.gif">
  <img src=".github/readme-art/desktop.png" width="100%" alt="Selected work. WABI jumps beside three case folders.">
</picture>

# Selected case studies

**Iliass Bouchari · Project portfolio · French / English**

[Domain join automation](https://iliassbouchari.github.io/cv-v2/#case-domain-join) · [Campus AD and GPO](https://iliassbouchari.github.io/cv-v2/#case-ad-gpo) · [CSCN timetable](https://iliassbouchari.github.io/cv-v2/#case-cscn)

Start with a case to see the problem, the work and its result. The [portfolio](https://iliassbouchari.github.io/cv-v2/) also holds the experience timeline and PDF write-ups.

## The three case studies

| Case | Problem | What I did | Result |
|---|---|---|---|
| **Domain join** (`#case-domain-join`) | Joining each campus PC to the domain took about 20 minutes | A USB-run PowerShell script: sets DNS to the DC, asks for the naming fields, renames the PC, joins it in the right OU | **About 20 min down to under 3 per PC** |
| **Active Directory and GPO** (`#case-ad-gpo`) | 850+ workstations across 10 training poles, software per sector | Single domain, 3-level OU tree, naming convention, silent MSI/EXE installs by GPO | One domain, one inventory of deployment GPOs |
| **CSCN timetable** (`#case-cscn`) | The timetable existed only as a picture in a Facebook post | A bilingual static page: today highlight, PNG and `.ics` export, links to the course material | A free page students open on a phone |

Each case states how it was verified and where the trace is (report chapter, repo file). The scripts and the architecture docs are public in the [CMC Infrastructure Toolkit](https://github.com/iliassbouchari/cmc-infrastructure-toolkit).

## About the portfolio

The portfolio: what I actually did, told as problems and results rather than as a list of skills. Three case studies from the CMC internship, the experience timeline, and the write-ups themselves as PDF, openable from the page without leaving it.

Bilingual French and English, light and dark, one static page served by GitHub Pages. No framework, no build step, no dependency, no backend.

## Portfolio sections

| Section | Content |
|---|---|
| Hero | Name, role, status badge, contact links, CV download |
| Featured | The three case studies above, with links to the script, the docs and the live pages |
| Experience | CMC 2026 (systems and networks), CMC 2025 (administration), KAEFER 2024 (observation) |
| Education | L-CSCN S5 (FPSB), DTS Infrastructure Digitale (OFPPT CMC), certificates |
| Write-ups | Six PDF write-ups, opened from the page in a blob viewer |
| Terminal | A small shell: `help`, `whoami`, `skills`, `experience`, `certs`, `projects`, `contact`, `ls`, `cat cv.pdf`, `clear`, `sudo hire-me` |
| Theme and language | FR / EN and light / dark, remembered across visits |

## Repository guide

| File | Role |
|---|---|
| [`index.html`](index.html) | The whole portfolio: markup, styles, copy in both languages, and the base64 payloads |
| [`app.js`](app.js) | **Shared engine**: language and theme, terminal, case navigation, lazy PDF loading (`rpt-<key>.b64` → `atob` → Blob → viewer) |
| [`cv.b64`](cv.b64), [`cv-en.b64`](cv-en.b64) | The CV itself, French and English, base64-encoded PDF |
| [`rpt-ad.b64`](rpt-ad.b64), [`rpt-gp.b64`](rpt-gp.b64), [`rpt-js.b64`](rpt-js.b64) | Write-ups: Active Directory, GPO, domain join |
| [`rpt-fg.b64`](rpt-fg.b64), [`rpt-hd.b64`](rpt-hd.b64), [`rpt-sc.b64`](rpt-sc.b64) | Write-ups: FortiGate, helpdesk and repairs, workstation security |
| [`favicon.svg`](favicon.svg) | Icon |

## Maintaining the portfolio

- **No build.** Edit `index.html`, commit to `main`, GitHub Pages serves it.
- **PDFs are payloads.** To replace the CV or a write-up: encode the PDF in base64 and paste it into the file. The viewer never needs a server.
- **The engine is shared with the [Online CV](https://github.com/iliassbouchari/iliassbouchari.github.io) repo.** `app.js` and the `cv*.b64` payloads are byte-identical in both repos; only `index.html` differs. Change one, copy it to the other in the same sitting, or the two sites drift.
- Language and theme are stored locally in the browser, so a visitor's choice survives a reload.

## Sources and attribution

- Figures in the write-ups come from the internship report. The PDF says 650 workstations; the corrected figure is **850+**, confirmed after the defence. The PDF is a sanitized copy of the report as submitted and was left unchanged on purpose; the page uses the corrected number.
- Real identifiers (domain, IPs, hostnames, accounts, names of supervisors, teacher names) are replaced by placeholders in every public document.
- Wazuh, Proxmox and Zabbix shown in the wider stack picture are lab items, not CMC production work. The page marks the difference.
- The CV and the write-ups are mine; the CMC internship was done with Mohamed Zegui, credited on the shared work.

## Related repositories

[CMC Infrastructure Toolkit](https://github.com/iliassbouchari/cmc-infrastructure-toolkit) · [CSCN S5 timetable](https://github.com/iliassbouchari/cscn) · [Online CV](https://github.com/iliassbouchari/iliassbouchari.github.io) · [Profile](https://github.com/iliassbouchari)

<div align="center">

<picture>
  <source media="(max-width: 640px)" srcset="assets/cv-v2-banner-mobile.svg">
  <img src="assets/cv-v2-banner.svg" width="100%" alt="cv-v2 portfolio: an animated browser card switching language and theme, with project cards and PDF write-ups appearing one by one.">
</picture>

<img src="https://img.shields.io/badge/STACK-HTML%20%2B%20CSS%20%2B%20JS-fbefd5?style=for-the-badge&labelColor=7d0000" alt="HTML, CSS and JavaScript">
<img src="https://img.shields.io/badge/LANGUAGE-FRENCH%20%2B%20ENGLISH-ffd98a?style=for-the-badge&labelColor=7d0000" alt="French and English">
<img src="https://img.shields.io/badge/THEME-LIGHT%20%2B%20DARK-fbefd5?style=for-the-badge&labelColor=7d0000" alt="Light and dark themes">
<img src="https://img.shields.io/badge/CASE%20STUDIES-3%20WITH%20WRITE--UPS-ffd98a?style=for-the-badge&labelColor=7d0000" alt="Three case studies with write-ups">
<img src="https://img.shields.io/badge/BUILD-NONE%20DEPENDENCY%20FREE-b30d0d?style=for-the-badge&labelColor=7d0000" alt="No build step, no dependency">
<a href="https://iliassbouchari.github.io/cv-v2/"><img src="https://img.shields.io/badge/LIVE-ILIASSBOUCHARI.GITHUB.IO%2FCV--V2-ffd98a?style=for-the-badge&labelColor=7d0000" alt="Live portfolio"></a>
<a href="https://github.com/iliassbouchari"><img src="https://img.shields.io/badge/PROFILE-ILIASSBOUCHARI-fbefd5?style=for-the-badge&labelColor=7d0000" alt="Profile"></a>

</div>

---

## About this repo

The portfolio: what I actually did, told as problems and results rather than as a list of skills. Three case studies from the CMC internship, the experience timeline, and the write-ups themselves as PDF, openable from the page without leaving it.

Bilingual French and English, light and dark, one static page served by GitHub Pages. No framework, no build step, no dependency, no backend.

## The three case studies

| Case | Problem | What I did | Result |
|---|---|---|---|
| **Domain join** (`#case-domain-join`) | Joining each campus PC to the domain took about 20 minutes | A USB-run PowerShell script: sets DNS to the DC, asks for the naming fields, renames the PC, joins it in the right OU | **About 20 min down to under 3 per PC** |
| **Active Directory and GPO** (`#case-ad-gpo`) | 850+ workstations across 10 training poles, software per sector | Single domain, 3-level OU tree, naming convention, silent MSI/EXE installs by GPO | One domain, one inventory of deployment GPOs |
| **CSCN timetable** (`#case-cscn`) | The timetable existed only as a picture in a Facebook post | A bilingual static page: today highlight, PNG and `.ics` export, links to the course material | A free page students open on a phone |

Each case states how it was verified and where the trace is (report chapter, repo file). The scripts and the architecture docs are public in the [CMC Infrastructure Toolkit](https://github.com/iliassbouchari/cmc-infrastructure-toolkit).

### Visual walkthrough

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-motion/case-selector-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-motion/case-selector-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-motion/case-selector-mobile.svg">
  <img src="assets/wabi-motion/case-selector.svg" width="100%" alt="Three illustrated case-study cards light up in sequence. The original WABI character jumps between the case cards.">
</picture>

<details>
<summary>Two more visual guides</summary>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-motion/evidence-chain-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-motion/evidence-chain-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-motion/evidence-chain-mobile.svg">
  <img src="assets/wabi-motion/evidence-chain.svg" width="100%" alt="Three numbered cards trace a case study from its problem to its result. The original WABI character inspects the result.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-motion/terminal-guide-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-motion/terminal-guide-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-motion/terminal-guide-mobile.svg">
  <img src="assets/wabi-motion/terminal-guide.svg" width="100%" alt="A terminal preview lists help, projects and cat cv.pdf. The original WABI character types in the terminal.">
</picture>

</details>

## What is on the page

| Section | Content |
|---|---|
| Hero | Name, role, status badge, contact links, CV download |
| Featured | The three case studies above, with links to the script, the docs and the live pages |
| Experience | CMC 2026 (systems and networks), CMC 2025 (administration), KAEFER 2024 (observation) |
| Education | L-CSCN S5 (FPSB), DTS Infrastructure Digitale (OFPPT CMC), certificates |
| Write-ups | Six PDF write-ups, opened from the page in a blob viewer |
| Terminal | A small shell: `help`, `whoami`, `skills`, `experience`, `certs`, `projects`, `contact`, `ls`, `cat cv.pdf`, `clear`, `sudo hire-me` |
| Theme and language | FR / EN and light / dark, remembered across visits |

## Repo map

| File | Role |
|---|---|
| `index.html` | The whole portfolio: markup, styles, copy in both languages, and the base64 payloads |
| `app.js` | **Shared engine**: language and theme, terminal, case navigation, lazy PDF loading (`rpt-<key>.b64` → `atob` → Blob → viewer) |
| `cv.b64`, `cv-en.b64` | The CV itself, French and English, base64-encoded PDF |
| `rpt-ad.b64`, `rpt-gp.b64`, `rpt-js.b64` | Write-ups: Active Directory, GPO, domain join |
| `rpt-fg.b64`, `rpt-hd.b64`, `rpt-sc.b64` | Write-ups: FortiGate, helpdesk and repairs, workstation security |
| `favicon.svg` | Icon |

## How it is maintained

- **No build.** Edit `index.html`, commit to `main`, GitHub Pages serves it.
- **PDFs are payloads.** To replace the CV or a write-up: encode the PDF in base64 and paste it into the file. The viewer never needs a server.
- **The engine is shared with the [Online CV](https://github.com/iliassbouchari/iliassbouchari.github.io) repo.** `app.js` and the `cv*.b64` payloads are byte-identical in both repos; only `index.html` differs. Change one, copy it to the other in the same sitting, or the two sites drift.
- Language and theme are stored locally in the browser, so a visitor's choice survives a reload.

## Scope and honesty

- Figures in the write-ups come from the internship report. The PDF says 650 workstations; the corrected figure is **850+**, confirmed after the defence. The PDF is a sanitized copy of the report as submitted and was left unchanged on purpose; the page uses the corrected number.
- Real identifiers (domain, IPs, hostnames, accounts, names of supervisors, teacher names) are replaced by placeholders in every public document.
- Wazuh, Proxmox and Zabbix shown in the wider stack picture are lab items, not CMC production work. The page marks the difference.
- The CV and the write-ups are mine; the CMC internship was done with Mohamed Zegui, credited on the shared work.

## Other repos

[CMC Infrastructure Toolkit](https://github.com/iliassbouchari/cmc-infrastructure-toolkit) · [CSCN S5 timetable](https://github.com/iliassbouchari/cscn) · [Online CV](https://github.com/iliassbouchari/iliassbouchari.github.io) · [Profile](https://github.com/iliassbouchari)

---

<div align="center">

<a href="https://iliassbouchari.github.io/cv-v2/"><img src="https://img.shields.io/badge/OPEN%20THE-PORTFOLIO-ffd98a?style=for-the-badge&labelColor=7d0000" alt="Open the portfolio"></a>
<a href="https://github.com/iliassbouchari"><img src="https://img.shields.io/badge/MORE%20WORK-GITHUB.COM%2FILIASSBOUCHARI-fbefd5?style=for-the-badge&labelColor=7d0000" alt="More work on my profile"></a>

</div>

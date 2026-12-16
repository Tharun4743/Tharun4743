<div align="center">

# Tharun4743 — GitHub Profile & Engineering Showcase

**Full-Stack Developer & AI Application Developer portfolio showcasing flagship systems, automated contribution telemetry, and verified career credentials.**

<p align="center">
  <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="RESUME.md"><img src="https://img.shields.io/badge/Career_Dossier-181717?style=for-the-badge&logo=googledocs&logoColor=white" alt="Career Dossier" /></a>
  <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" /></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node.js_20-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js 20" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Proprietary-DC2626?style=for-the-badge" alt="Proprietary License" /></a>
</p>

</div>

---

## Visual Preview

<div align="center">

<!-- 3D Contribution Skyline (Hero Visual) -->
<a href="https://github.com/marketplace/actions/github-profile-visualizer">
  <img src="assets/profile-3d-ocean-light.svg" width="100%" alt="3D Contribution Skyline — Tharun4743" />
</a>

<br/><br/>

### 365-Day Contribution Snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/github-contribution-grid-snake.svg">
  <img alt="GitHub Contribution Snake — Tharun4743" src="assets/github-contribution-grid-snake.svg" width="100%" />
</picture>

<br/><br/>

[![Profile Views](https://hits.sh/github.com/Tharun4743.svg?style=for-the-badge&label=PROFILE+VIEWS&color=0284c7)](https://hits.sh/github.com/Tharun4743/)

</div>

---

## Existing Solutions & Critical Gaps

- **Static Profile READMEs**: Conventional GitHub profile READMEs rely on manually updated markdown or static badges that quickly go stale and fail to reflect ongoing engineering activity.
- **External Third-Party Widget Dependencies**: Many profile visualizers depend on external hosted services or third-party Actions that can rate-limit, break, or lack theme-aware light/dark SVG outputs.
- **Fragmented Career & Engineering Artifacts**: Resumes, project catalogs, and engineering standards are often scattered across disconnected links rather than organized alongside live contribution telemetry.

---

## Proposed Solution

`Tharun4743` unifies automated GitHub contribution telemetry with a structured engineering showcase and recruiter dossier:

- **Scheduled 3-Cycle Telemetry Sync**: `.github/workflows/unified-profile-sync.yml` runs on a 3-cycle daily schedule (`03:30`, `13:00`, and `17:00 UTC`) to keep profile visuals current.
- **Self-Hosted SVG & 3D Skyline Pipeline**: Combines `scripts/generate-snake.js` (querying GitHub's GraphQL `contributionsCollection` API for light/dark animated SVGs) with `Tharun4743/github-profile-visualizer@v1` for the `ocean-light` 3D contribution skyline.
- **Centralized Career & Governance Vault**: Pairs live visuals with `RESUME.md`, role-specific materials in `resume/`, and engineering documentation across `docs/` and `autonomous-engine/`.

---

## Technical Approach & System Architecture

```mermaid
flowchart TD
    Cron["GitHub Actions Cron (03:30, 13:00, 17:00 UTC)"] --> Workflow[".github/workflows/unified-profile-sync.yml"]
    Workflow --> Snake["scripts/generate-snake.js (Node.js 20)"]
    Workflow --> Telemetry["scripts/sync-telemetry.js"]
    Workflow --> Visualizer["Tharun4743/github-profile-visualizer@v1"]
    Snake --> GraphQL["GitHub GraphQL contributionsCollection API"]
    GraphQL --> SnakeSVG["assets/github-contribution-grid-snake.svg & dark.svg"]
    Visualizer --> SkylineSVG["assets/profile-3d-ocean-light.svg"]
    SnakeSVG --> README["README.md Showcase"]
    SkylineSVG --> README
    Docs["RESUME.md, resume/, docs/, autonomous-engine/"] --> README
```

---

## Impact

- **Always-Current Engineering Presence**: Automated 3-cycle commits keep the 3D contribution skyline and 365-day contribution snake synchronized with GitHub activity without manual intervention.
- **Zero-External-Hosting Resilience**: Self-hosted Node.js SVG generation and committed `assets/` SVGs ensure reliable rendering across light and dark GitHub themes.
- **Recruiter-Ready Technical Dossier**: Consolidates live contribution telemetry, verified career credentials (`RESUME.md`, `resume/`), and engineering documentation (`docs/`) in one repository.

---

## Key Features

- **Automated 3-Cycle Profile Telemetry**: Scheduled GitHub Actions workflow (`.github/workflows/unified-profile-sync.yml`) executes morning, evening, and night IST sync cycles (`03:30`, `13:00`, and `17:00 UTC`) to refresh visualizers and commit updated SVGs automatically.
- **Self-Hosted Contribution Snake Engine**: Zero-external-action Node.js SVG generator (`scripts/generate-snake.js`) queries GitHub's GraphQL `contributionsCollection` API and renders animated boustrophedon CSS-keyframe light and dark snakes (`assets/github-contribution-grid-snake.svg` and `assets/github-contribution-grid-snake-dark.svg`).
- **Isometric 3D Skyline Integration**: Integrates the published `Tharun4743/github-profile-visualizer@v1` GitHub Action to render the `ocean-light` 3D contribution city (`assets/profile-3d-ocean-light.svg`) directly in `assets/`.
- **Centralized Recruiter Dossier & Resume Vault**: Maintains a structured engineering dossier (`RESUME.md`) alongside role-specific resume PDFs and LaTeX materials under `resume/` (`resume/README.md`).
- **Engineering Governance & Documentation Suite**: Organizes architecture manifestos, API design guidelines, coding standards, testing strategy, project catalog, and honors records across `docs/` and `autonomous-engine/`.

---

## Tech Stack

| Layer | Technologies & Artifacts |
| :--- | :--- |
| **CI/CD & Automation** | GitHub Actions (`.github/workflows/unified-profile-sync.yml`), Cron Triggers, `Tharun4743/github-profile-visualizer@v1` |
| **Telemetry Scripts** | Node.js 20 (`scripts/generate-snake.js`, `scripts/sync-telemetry.js`), GitHub GraphQL API |
| **Visual Rendering** | Pure SVG & CSS Keyframe Animations (`assets/profile-3d-ocean-light.svg`, `assets/github-contribution-grid-snake*.svg`) |
| **Documentation & Career Assets** | GitHub-Flavored Markdown (`README.md`, `RESUME.md`, `docs/`), LaTeX & PDF Resumes (`resume/`), Schema.org Microdata |
| **Repository Standards** | `.editorconfig`, `.gitignore`, ShellCheck configuration (`autonomous-engine/.shellcheckrc`) |

---

## Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## License

Copyright © 2026 **Tharunkumar K**. All Rights Reserved.  
This repository is governed by a **Proprietary & Confidential License** — see [LICENSE](LICENSE) for full terms and restrictions.

<!--
SEO & Recruiter Metadata:
Repository: Tharun4743 (https://github.com/Tharun4743/Tharun4743)
Author: Tharunkumar K — Full-Stack Systems Engineer & AI/ML Developer
Institution: V.S.B. Engineering College (VSBEC), Karur (B.Tech IT, 2024–2028)
Focus Areas: Full-Stack Engineering, AI/ML Systems, Real-Time Web Applications, GitHub Actions Automation, SVG Contribution Telemetry
Key Achievements: 1st Place Code Thugs 2K26, 3rd Prize Neural Minds AI/ML Hackathon, Odoo x NMIT 2026 & India Innovates 2026 National Finalist, SIH 2025 & 2026 Top 50 Nominee
Flagship Systems: GOAT-CE, VSBEC IT Vault (TaskManager), FINDORA AI, Work Suite HRMS, CampusConnect, SecureMailScope, TK-Vault (AURA), GitHub Profile Visualizer
-->
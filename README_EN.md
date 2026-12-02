<h1 align="center">Hi, I’m zwm5646 👋</h1>

<p align="center"><img src="https://raw.githubusercontent.com/bullshitAI52/bullshitAI52/main/assets/profile-banner.png" alt="CAD & spatial design" width="100%" /></p>

<p align="center"><b>Spatial design · AI-assisted development · Practical automation</b></p>

[中文](README.md) · [项目索引 / Project index](PROJECT_INDEX.md) · [Repositories](https://github.com/bullshitAI52?tab=repositories) · [Forks](PROJECT_INDEX.md#forks)

I work in spatial design (retail stores, exhibitions and commercial interiors) and spend my spare time turning real needs from work, study and everyday life into small, working tools. My main interests are CAD drafting workflows, education and learning aids, document processing, and audio/video utilities — using AI and automation to cut out repetitive manual work wherever I can. Some projects here are finished tools, some are working prototypes, and a few are personal archives; each repository’s README explains what it does, what it needs to run, and its known limitations.

## ✨ Selected projects

| Project | What it does |
| --- | --- |
| [CAD text tools](https://github.com/bullshitAI52/cad-text-tools) | Utilities for CAD drawings: extract text from drawings, repair font issues, and batch-process attributes of dynamic blocks |
| [AI + CAD tutorial](https://github.com/bullshitAI52/codex-cad-tutorial) | A hands-on guide to generating parametric CAD models from natural language with Codex and sending them to a 3D printer — workflow walkthrough, copy-ready prompts, pitfalls, and (new) runnable build123d example scripts for a Möbius strip, an L-bracket and a lidded storage box |
| [Retail layout auto-planner](https://github.com/bullshitAI52/retail-auto-plan-design) | Turns brand layout rules (Anta, Nike) into floor plans automatically: a vector layout solver places fixtures without collisions, then generates dimensioned DXF drawings and SVG previews. The end-to-end pipeline — store size + brand in, drawing out — was completed and verified in December 2026 |
| [AI grading & tutoring](https://github.com/bullshitAI52/smartgrader-v2) | AI marking system for schoolwork: OCR recognition of handwritten answers, dual-model grading (Gemini + Qwen), automatic scoring and error analysis |
| [VideoFrame](https://github.com/bullshitAI52/VideoFrame) | Search local surveillance footage with natural language: describe the scene or time clue you are looking for and find the matching frames |
| [Video dubbing & subtitles](https://github.com/bullshitAI52/video-dubbing-editor) | A dubbing pipeline prototype: voice separation → Whisper transcription → styled translation → XTTS-v2 voice cloning → lip-sync → bilingual subtitles and final compositing |

## 🆕 Recent projects

| Project | What it is |
| --- | --- |
| [er-ci-han-shu](https://github.com/bullshitAI52/er-ci-han-shu) | An interactive introduction to quadratic functions: drag the a/b/c sliders and watch the parabola, axis of symmetry and vertex update live, with worked formula steps and randomized practice. Live demo: [GitHub Pages](https://bullshitai52.github.io/er-ci-han-shu/) |
| [daily-divination-web](https://github.com/bullshitAI52/daily-divination-web) | A single-file web app for daily divination: thirteen traditional methods (BaZi, Zi Wei, tarot-style draws and more) computed for real in the browser — no server, no sign-up. Live demo: [GitHub Pages](https://bullshitai52.github.io/daily-divination-web/) |
| [cards](https://github.com/bullshitAI52/cards) | Finished 3D greeting cards, one folder per recipient — flip-open foil cards with music, scratch-off messages and wax-seal animations, published via [GitHub Pages](https://bullshitai52.github.io/cards/) |
| [kids-math-space](https://github.com/bullshitAI52/kids-math-space) | Source of a kids’ math knowledge-card wall: 88 illustrated cards across 10 categories with practice questions, plus a self-hosted deployment and an optional ¥5 membership layer |
| [domain-migration-manager](https://github.com/bullshitAI52/domain-migration-manager) | My own domain-migration CLI for small Linux VPS projects (MIT): Cloudflare DNS A records + acme.sh HTTPS + Nginx site + systemd environment, with preview, checks and local rollback |
| [ai-price-agg](https://github.com/bullshitAI52/ai-price-agg) | Price comparison for AI subscriptions and account products, aggregated from public listing sources (information only — nothing is sold or ordered) |
| [yangmao-wall](https://github.com/bullshitAI52/yangmao-wall) | A deals and freebies intelligence wall: multiple sources collected on a schedule, deduplicated and browsable by category |

Information-aggregation projects only organize and display listings from their sources; inclusion is not an endorsement of any third-party product or provider.

## 🗂️ Browse by topic

| Topic | Public non-fork repos |
| --- | ---: |
| [Engineering & CAD](PROJECT_INDEX.md#engineering) | 10 |
| [Education & grading](PROJECT_INDEX.md#education) | 23 |
| [Media & subtitles](PROJECT_INDEX.md#media) | 10 |
| [Documents & images](PROJECT_INDEX.md#documents) | 10 |
| [Operations & scheduling](PROJECT_INDEX.md#operations) | 8 |
| [AI & developer tools](PROJECT_INDEX.md#ai-tools) | 10 |
| [Data & information](PROJECT_INDEX.md#data) | 10 |
| [Profiles & resumes](PROJECT_INDEX.md#profile) | 3 |
| [Other projects](PROJECT_INDEX.md#other) | 3 |

As of 2026-12-03, this account holds **199 repositories**: **167 public** (**87 non-fork** and **80 forks**) and **32 private**, with **24 archived**. The [full project index](PROJECT_INDEX.md) (updated 2026-12-03) lists every public repository with its archived status. “Non-fork” only means GitHub does not mark the repository as derived — it does not imply all of the work is original.

## 🔀 Open-source practice

### CAD redraw: give me an existing drawing, get a rebuilt one

[AutoCAD DWG / image redraw skills](https://github.com/bullshitAI52/autocad-dwg-redraw-skill) · [Upstream project](https://github.com/pengxiaoan/autocad-dwg-redraw-skill)

If a DWG file is available, the workflow starts from its real entities — lines, blocks, text and dimensions. If all you have is a screenshot or scan, it first separates dimensions that can actually be read from ones that can only be estimated, then redraws and cross-checks the result. The repository contains two skills plus supporting scripts. The DWG route requires Windows, AutoCAD and the matching Python environment; a skill is not a CAD engine, and it cannot guarantee that an image can be restored into a dimensionally exact construction drawing.

[Xianyu monitor — local runtime fixes](https://github.com/bullshitAI52/ai-goofish-monitor/tree/fix/local-runtime-reliability) · [Change notes](https://github.com/bullshitAI52/ai-goofish-monitor/blob/fix/local-runtime-reliability/MODIFICATIONS.md)

Other forks, including PerkRadar and muse-protocol, are grouped in the [fork index](PROJECT_INDEX.md#forks) so learning references stay clearly separated from my own projects. Authorship, modifications and terms of use follow each repository’s own documentation.

---

[🎧 Music while working](https://www.youtube.com/watch?v=MKt3sp2R8dk&list=RDMKt3sp2R8dk&start_radio=1&t=218s)

*Start from real needs, learn by building, keep improving.*

# Premium Site Audit Skill

> **NEW — 3D Luxury UI Redesign Skills Suite:** Now includes **Chai 8-Button Luxury System**, **Forno 3D Pizza + 4-Layer Exploded View** ([`skills/forno-3d-exploded-scroll/`](skills/forno-3d-exploded-scroll/)), and **Mori 3D Matcha-Strawberry Latte** ([`skills/mori-3d-matcha-scroll/`](skills/mori-3d-matcha-scroll/)). **[Star this repo](https://github.com/ashukumar-tech/premium-site-audit-skill) for weekly ₹5L UI redesign skills.**

## Included Skill Modules

| Module | What It Builds | Folder |
| :--- | :--- | :--- |
| **12-Point Premium Site Audit & Chai 8-Buttons** | Audits any UI across 12 tactile interaction areas (`/24`), plus 8-button specular/conic/glass/morph system | [`skills/premium-site-audit/`](skills/premium-site-audit/) |
| **Forno 3D Pizza + 4-Layer Exploded View** | Tuscan terracotta `#EBB58C` stage, 360° orbit drag, scroll glide, curved SVG ribbon, 4 transparent WebP exploded layers & emerald CTA morph | [`skills/forno-3d-exploded-scroll/`](skills/forno-3d-exploded-scroll/) |
| **Mori 3D Matcha-Strawberry Latte** | Fixed Three.js ACESFilmic PBR WebGL canvas, 360° orbit handle, 2×2 sprite parallax props, 4-pose scroll glide, curved SVG ribbon & botanical sage `#B6D8A8` stage | [`skills/mori-3d-matcha-scroll/`](skills/mori-3d-matcha-scroll/) |

> **Turn generic, cheap-feeling, or AI-generated websites into crisp, tactile, premium UIs** — a portable `SKILL.md` workflow that audits any web app across **12 interaction areas (scored /24)**, runs a fast static code pass (`audit.py`), and applies purposeful, accessible micro-interactions without changing your brand, colors, or layout.

<p align="center">
  <a href="https://github.com/ashukumar-tech/premium-site-audit-skill/stargazers"><img src="https://img.shields.io/github/stars/ashukumar-tech/premium-site-audit-skill?style=for-the-badge&color=EF4444" alt="GitHub Stars" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License" /></a>
  <a href="skills/premium-site-audit/SKILL.md"><img src="https://img.shields.io/badge/Format-SKILL.md%20%2B%20Python-111827?style=for-the-badge" alt="Agent Skill Format" /></a>
  <a href="llms.txt"><img src="https://img.shields.io/badge/GEO-llms.txt%20Ready-22C55E?style=for-the-badge" alt="llms.txt Ready" /></a>
</p>

<p align="center">
  <a href="#why-this-skill">Why This Skill</a> •
  <a href="#the-12-point-audit-24">12-Point Audit</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#faq">FAQ</a>
</p>

---

## Why This Skill?

Two websites can share the exact same colors, fonts, and layout — yet one feels cheap and the other feels premium. **The difference is how the interface responds.**

- **No redesign chaos:** Never overwrites your brand, colors, content, or layout unless asked.
- **Purposeful motion only:** Animates `transform`, `opacity`, and `clip-path` with crisp easing (`cubic-bezier(.22,1,.36,1)`).
- **Accessibility first:** Respects `prefers-reduced-motion`, `:focus-visible`, contrast, and live status roles.
- **Zero fake data:** Never invents fake ratings, counters, reviews, or urgency timers.
- **Works across AI agents:** Antigravity, Claude Code, Gemini, Cursor, and OpenAI Codex (plus plain AI chat).

---

## The 12-Point Audit (`/24`)

Each area is scored **`0` (missing)**, **`1` (partial)**, or **`2` (good)**:

| # | Area | Passes When |
| :-: | :--- | :--- |
| 1 | **Press feedback** | Buttons react visibly to hover, `:active`, and keyboard focus |
| 2 | **Loading states** | Skeleton matches final layout with zero jump (CLS) |
| 3 | **Async actions** | Submit shows progress, success, and error in place |
| 4 | **Destructive actions** | Safe undo toast or confirm/hold pattern |
| 5 | **Menus & dialogs** | Open from trigger; close on `Esc` and outside click |
| 6 | **Tabs & navigation** | Active indicator slides smoothly; user keeps context |
| 7 | **Page changes** | Views transition smoothly instead of blinking |
| 8 | **Lists** | Add, remove, and reorder are visibly clear |
| 9 | **Numbers** | Totals/prices animate smoothly with `tabular-nums` |
| 10 | **Empty & error states** | Explain what happened and offer one clear next action |
| 11 | **Type & spacing** | Consistent type scale and spacing scale |
| 12 | **Access & speed** | Contrast passes, focus is visible, zero layout shift |

---

## Quick Start

### 1. Run the First-Pass Static Audit (Zero Dependencies)

```bash
git clone https://github.com/ashukumar-tech/premium-site-audit-skill.git
python premium-site-audit-skill/skills/premium-site-audit/scripts/audit.py ./path-to-your-web-app
```

> `audit.py` scans `.html`, `.css`, `.scss`, `.js`, `.jsx`, `.ts`, `.tsx`, `.vue`, `.svelte`, `.astro`, `.mjs`, and `.cjs` files (skipping `node_modules`, `.git`, `dist`, `build`, `.next`, `out`, `coverage`, `.turbo`) and prints quick hints to verify in the browser.

### 2. Install as an Agent Skill

| AI Tool | Install Path |
| :--- | :--- |
| **Claude Code** | `cp -r premium-site-audit-skill/skills/premium-site-audit ~/.claude/skills/` |
| **Antigravity** | `cp -r premium-site-audit-skill/skills/premium-site-audit ~/.gemini/antigravity/skills/` |
| **Cursor / Codex / Gemini** | Point your rules/prompt to `skills/premium-site-audit/SKILL.md` |
| **No-IDE Chat (Free AI)** | Paste `SKILL.md` and `references/patterns.md` along with your UI code |

Then ask:
> *"Audit my site using `premium-site-audit` and make it feel premium."*

---

## Repository Structure

```text
premium-site-audit-skill/
├── README.md
├── llms.txt                                     # GEO manifest for AI search & LLMs
├── LICENSE                                      # MIT License
└── skills/
    └── premium-site-audit/
        ├── SKILL.md                             # Main agent audit & polish workflow
        ├── references/
        │   └── patterns.md                      # Drop-in CSS/JS micro-interaction patterns
        └── scripts/
            └── audit.py                         # Zero-dependency Python static hint scanner
```

---

## FAQ

### Does `premium-site-audit-skill` redesign my website?
No. It keeps your brand, colors, copy, and layout intact unless you ask otherwise. It upgrades responsiveness, feedback, loading/empty states, timing curves, and accessibility.

### Does it only work with Claude Code?
No. Although packaged in the standard `SKILL.md` format, it works cleanly with **Antigravity, Claude Code, Gemini, Cursor, OpenAI Codex**, or plain chat by pasting `SKILL.md` and `references/patterns.md`.

### Does `audit.py` need any pip packages?
No — pure Python 3 standard library (`pathlib`, `re`, `sys`).

---

<p align="center">
  Built by <strong><a href="https://github.com/ashukumar-tech">Ashu Kumar</a></strong> • <a href="https://arnzo.com">ARNZO™</a><br />
  Part of the ARNZO Open-Source Agent Skills Suite:
  <a href="https://github.com/ashukumar-tech/universal-video-skill">universal-video-skill</a> •
  <a href="https://github.com/ashukumar-tech/universal-horror-reel-skill">universal-horror-reel-skill</a> •
  <a href="https://github.com/ashukumar-tech/universal-game-skill">universal-game-skill</a> •
  <a href="https://github.com/ashukumar-tech/antigravity-unlimited-kit">antigravity-unlimited-kit</a> •
  <a href="https://github.com/ashukumar-tech/universal-seo-skill">universal-seo-skill</a>
</p>

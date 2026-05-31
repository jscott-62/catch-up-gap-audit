# Catch-Up Gap Audit

A free 60-second audit tool for catch-up savers aged 45 to 65. Shows the gap between their current retirement trajectory and what a reallocation could do, then funnels them to a live Freedom Life 3.0 training.

**Live URL:** https://jscott-62.github.io/catch-up-gap-audit/

## What It Does

1. User enters their investable assets (one number).
2. User adjusts 4 sliders: years until retirement, current rate of return, % reallocated, and catch-up rate of return.
3. Audit reveals: two trajectory cards, the catch-up gap, a Chart.js wealth chart, a 6-cell summary including a blended effective rate, and a webinar tease for the next live training.

## Architecture

Single-file static HTML with inline CSS and JavaScript. Chart.js loaded from CDN. No build step, no framework, no dependencies to install.

- **Brand:** Freedom Life 3.0
- **Voice:** J. Scott MacMillan
- **Audience:** 45 to 65, behind on retirement
- **Compliance posture:** Educational publisher, not registered investment adviser. Bitcoin and specific digital assets withheld in cold traffic per the Reveal Sequence.

## Design System

- **Background:** `#0A0F1A` (deep slate)
- **Panels:** `#131A2A` and `#1B2438`
- **Accent:** `#F5B547` (amber/gold)
- **Type:** Bebas Neue (display) + DM Sans (body)

## Funnel Position

Drives traffic from Facebook ads into the live training registration. The audit itself is the conversion tool. The training shows up as the answer to the gap the user just discovered.

## Deployment

GitHub Pages serves from the repo root. Push to `main` and the change is live in 1 to 2 minutes.

## Versioning

Source-of-truth file lives in the Obsidian vault at:
`00-ZenithPro - FL3/Projects/fl3-dashboard/Landing-Pages/catch-up-gap-audit-vN.html`

This repo's `index.html` mirrors the latest deployable version.

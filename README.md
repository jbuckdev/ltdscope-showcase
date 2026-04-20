# LTD Scope — Archived Showcase

A static snapshot of the LTD Scope content pipeline, live Mar–Apr 2026.

Built for **Limited Hype** (Kittery, ME), a high-end sneaker boutique. The pipeline produced:

- **Reels briefs** — AI-generated content briefs with hooks, scripts, captions, hashtags, and image sets for Cal & Mohammad to film themselves.
- **Automated carousels** — Fully generated 6-slide Instagram carousel posts, rendered via Playwright with a sneakerhead-rubric quality filter.

Both pipelines flowed into a unified dashboard (this archive) with urgency badges tied to shoe drop dates, scored and ranked by hype × 0.8 + quality-gate × 0.2.

## Why archived

Limited Hype lost its storefront at Kittery Premium Outlets in April 2026 and is winding down. The pipeline was paused on 2026-04-18 and decommissioned on 2026-04-19. This showcase preserves the dashboard and all rendered output as a portfolio artifact.

## Stack

- **n8n** (self-hosted, Docker) — two independent workflow instances (reels + carousels)
- **Postgres 15** — two independent databases
- **Claude Sonnet** — content generation
- **NVIDIA NIM Llama 3.3 70B** — quality gate
- **Playwright** — carousel rendering at 1080×1350, 2× retina
- 6 sneaker-news RSS sources
- **Hetzner CX22** VPS, Caddy reverse proxy

## Stats

- 232 reels briefs
- 189 unique carousels (246 total renders, de-duplicated by shoe)
- 4 carousel templates with auto-rotation and content angles
- ~5 weeks of production

## Interaction notes

All write actions (mark-used, skip, rate, FIX regenerate) are disabled in the archive mode. Everything loads client-side from static assets.

# Grain · Conference Intelligence

A single-file web tool that helps Grain's sales team decide which conferences to attend, plan team coverage across the year, capture leads on the show floor, and recognize relationships that build across multiple events — then push those leads into HubSpot.

Built for the Sales AI Builder home assignment.

**Live demo:** `<paste your URL here once deployed>`

---

## What it does

Five connected views, built around how a salesperson actually works a conference circuit:

- **Conferences** — 16 real 2026 fintech/payments/treasury events, each scored 0–100 for Grain's ICP fit and sorted into tiers. Filter by vertical, region, tier, or search.
- **Year Planner** — coverage by quarter, flags for where the team is under-invested, and automatic clustering of events that sit close in time or place (so one trip covers two rooms).
- **Field Capture** — a fast, big-target form for logging people on a busy show floor. Warns you in real time if you've met this person before.
- **Relationships** — when the same contact turns up across events, the tool reconstructs the relationship arc and reads the *trajectory* — flagging whether it's a warming relationship worth closing or a polite tire-kicker.
- **HubSpot Sync** — review captured leads and push them to HubSpot as contacts.

---

## Why a single HTML file

The brief asked for something "deployable without a complex build pipeline" that "a non-developer should be able to host and update." So there is no framework, no build step, no `npm install`. The entire app — markup, styles, logic — is one `index.html`. Open it in a browser and it runs. Drag it onto a static host and it's live.

Data persists in the browser via `localStorage`. This keeps the tool zero-infrastructure, with the trade-off that it's single-user per browser. A shared backend is the first thing on the roadmap below.

---

## Scoring methodology

Each conference scores 0–100 across four weighted axes:

| Axis | Weight | Rationale |
|------|-------:|-----------|
| ICP vertical fit | 50 | Grain's ICP is narrow (cross-border payments, treasury, FX-exposed firms). The right *kind* of room matters most. |
| Attendee seniority | 25 | Decision-makers in the room shorten the path to a deal. |
| Audience density | 15 | Log-scaled, so a huge generic event can't outrank a tight senior one. |
| Region priority | 10 | Slight tilt toward Grain's strongest markets. |

Vertical fit is raised to an exponent (~1.6) so weak-fit verticals fall off faster than linearly. The result: a cross-border payments event like Sibos scores ~97 (Tier A), while a larger but off-ICP event like SaaStr drops to ~51 (Tier C). The score rewards **fit over size**.

Tiers: **A** ≥ 75 · **B** ≥ 58 · **C** below.

---

## Cross-conference contact matching

When a rep captures the same person at different events, the tool clusters those captures into one contact. The matcher layers three signals rather than relying on a single string distance:

1. **Name** — normalized, accent-stripped, and nickname-folded (Dave → David, Sofia → Sophia). Same last name + matching/prefix first name scores highest; initials (D. → David) match via prefix.
2. **Email handle** — the same handle before the `@` is a strong match even when names differ.
3. **Company** — a matching company boosts a partial name match.

Captures cluster as the same person above a 0.6 similarity threshold.

Crucially, the tool interprets **signal, not a count**. It reads the heat trajectory across meetings: rising or ending hot → *warming, worth closing*; three-plus flat or cooling touches that never heat up → *tire-kicker*. It also survives job changes between events (matching holds on name + company even when title and email change) and surfaces the promotion as a buying signal.

---

## AI feature

The **relationship-arc summarizer** sends the full multi-event timeline to Claude and returns a verdict (warming / tire-kicker / too-early), a one-line read, and a concrete next action. There's also an AI follow-up email drafter.

AI is the right tool here because judging a relationship from messy free-text notes, changing job titles, and uneven timing is *interpretation*, not a rule — exactly what an LLM does well and a rules engine can't.

---

## Setup & keys

No build step. API keys are entered in the app (never hardcoded), stored only in your browser, and sent directly to the provider:

- **Anthropic API key** — required for the AI features. Get one at [console.anthropic.com](https://console.anthropic.com). Click **AI key** in the top-right to add it.
- **HubSpot private-app token** — optional. Without it, sync runs in demo mode so the flow is visible. With it, leads post to HubSpot as real contacts.

---

## Run locally

Just open `index.html` in a browser — double-click it, or:

```bash
# optional: serve it so the browser treats it as a real origin
python3 -m http.server 8000
# then visit http://localhost:8000
```

Serving via `http.server` (rather than opening the file directly) is the more reliable way to let the in-browser AI calls through.

---

## Deploy

Any static host works. Easiest is **Netlify Drop**: go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag `index.html` onto the page — you get a live URL in seconds. GitHub Pages, Vercel, and Cloudflare Pages all work too.

---

## Roadmap (what I'd build next)

- **Shared backend** so the whole team works off one dataset instead of per-browser storage.
- **Human-in-the-loop matching** — let reps confirm or split a suggested contact match rather than auto-merging.
- **Data-calibrated scoring** — tune vertical-fit weights against real historical close-rate-by-event data.
- **Serverless key proxy** so API keys never touch the browser.
- **Two-way HubSpot sync** so existing CRM contacts enrich on-floor duplicate detection.

---

## Tech

Plain HTML / CSS / vanilla JavaScript. No dependencies, no build. Fonts via Google Fonts. AI via the Anthropic Messages API; CRM via the HubSpot CRM API.

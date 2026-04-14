# Virginia Weather Alerts — Plain English

**Live:** https://pduggusa.github.io/va-weather-alerts/

A single-page dashboard that pulls every active National Weather Service alert for Virginia, classifies it by severity, and translates the NWS jargon into plain language a five-year-old (or a tired parent at 2 AM) can actually understand.

## What it does

- Pulls `https://api.weather.gov/alerts/active?area=VA` every 60 seconds, client-side.
- Shows a summary of counts by severity (Extreme / Severe / Moderate / Minor).
- Renders each alert as a card with:
  - The official event name and severity badge
  - **A plain-English translation** of what it means for you (local glossary, no AI needed)
  - Affected areas, issued time, expiration
  - The full official text in a collapsed "read more" panel
- Auto-refresh, auto-sort by severity, no build step, no dependencies.

## What it doesn't do

- Doesn't phone home. Everything runs client-side.
- Doesn't require an API key.
- Doesn't cost anyone anything. `api.weather.gov` is free.

## How to run it

**Locally** — just open `index.html` in a browser.

**On any web server** — drop `index.html` in the webroot.

**GitHub Pages** — enabled on this repo's `main` branch. Every push redeploys.

## Why it exists

A weather alert feed shouldn't require a commercial dashboard. The government publishes the data for free. Translating it into plain English is forty lines of JavaScript and a glossary.

Built in one sitting. Classy because restraint is classy.

---

*Built by [DugganUSA LLC](https://www.dugganusa.com). 2026.*

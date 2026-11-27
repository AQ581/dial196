# Dial196 — ER Wait Tracker Canada

Live emergency-room wait times and capacity across Canada, collected from official sources every 10 minutes.

## What's here
- `index.html` — the whole site (one page). It reads live data from Supabase every 5 minutes; if that fails it falls back to a snapshot embedded in the page.
- `assets/` — logo files (SVG for web, PNG for Stripe/app stores).
- `vercel.json` — hosting settings for Vercel (caching, security headers).

## Deploy
1. Vercel → Add New → Project → import `AQ581/dial196` → Deploy (no build step, no environment variables).
2. Project → Settings → Domains: add `dial196.ca` as primary; add `dial196.com`, `.info` and others as redirects to `dial196.ca`.

## Data pipeline (Supabase project `dial196`, region ca-central-1)
- Edge function `collect` runs every 10 minutes (pg_cron job `dial196-collect`) and stores readings in `public.readings`.
- Sources: EDWaitTimes.ca (BC), Alberta Health Services, Gouvernement du Québec (situation des urgences + MSSS open data, CC-BY 4.0), Trillium Health Partners.
- Readings keep each source's own timestamp; stale or impossible values are rejected. History is kept 60 days.
- The page uses only the public (publishable) key with read-only row-level security.

## Donations
Stripe Payment Link (live, CAD, $5 minimum). Not a registered charity — donations aren't tax-deductible.

## Disclaimer
Wait times are estimates and change quickly. Not medical advice. In an emergency call 911.

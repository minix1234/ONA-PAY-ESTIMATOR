# ONA Pay Estimator

A single-page web app that estimates pay entitlements for shifts worked under the ONA (Local 70) collective agreement at Hamilton Health Sciences — by two-week pay period.

![Screenshot of the ONA Pay Estimator](screenshot.png)

## What it does

- **Calendar entry.** A month grid; tap a day to add a shift and pick a start time, hours and an optional exception (in charge, short notice, overtime tour, hours added after the tour, holiday). Paid holidays are marked. Tour presets follow the tour pattern chosen in the profile — 7.5 h gives Day 07:30 / Evening 15:30 / Night 23:30, a 12-hour tour gives Day 07:30 / Evening 11:30 / Night 19:30 — and any start time can be typed in directly. Premiums are paid by clock hour (evening 15:00–23:00, night 23:00–07:00), not by which preset you pick.
- **Full pay period.** A 14-day period bar with a live summary: hours, straight time, overtime, evening/night/weekend premiums, in charge, standby, call-back, holiday pay, scheduling premiums, and — for part-timers — in-lieu and vacation pay. Every line shows its arithmetic.
- **Scheduling premiums are calculated, not asked for.** From your calendar history the app detects a rest gap under 16 h (12 h on extended tours), a second consecutive weekend, work past the seventh consecutive day, the consecutive-hours ceiling (33.75 / 37.5 / 45 h), and under 48 h after a night rotation — and charges 1.5x under Article 14.03.
- **Profile, entered once.** Classification and step on the wage grid, full-time / regular part-time / casual, pension plan (10% vs 14% in lieu), tour pattern, site, credential, vacation %, and the first day of a pay period. Wage tables switch on 1 April, so both the 2025 and 2026 grids work.
- **Checks what you enter.** Before a shift is saved the app looks for a duplicate (same day, same start, same hours), an overlap with another tour, hours over 24 (or an unusual tour over 16 h) — and says so in the sheet; **Save anyway** overrides it. After saving, a **Checks** card lists anything to fix, review or confirm for the pay period: overlapping or duplicated entries, more than 24 h on one day, and weekend tours with no shift recorded for the weekend before — a prompt to tick *Second consecutive weekend worked* if you worked it, so 14.03 pays 1.5×.
- **Saves as you go.** Profile and shifts are kept in your browser; the **Export** button in the header downloads a JSON backup (profile plus every saved shift), and **Import** beside it loads one back.
- **Nothing leaves your device.** No accounts, no network requests, no analytics.

## Run it locally

Download `index.html` and `icon.png` into a folder and open `index.html` in a browser. No build step, no dependencies.

A local server is slightly better than `file://` (some browsers restrict storage there):

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Publish it on GitHub Pages

1. Create a new repository, e.g. `ona-pay-estimator`.
2. Upload the files in this folder (`index.html`, `icon.png`, `README.md`, `screenshot.png`) — on GitHub: **Add file → Upload files**.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, Save.
4. After a minute the app is at `https://<your-username>.github.io/ona-pay-estimator/`.

GitHub Pages on a public repository is free; Pages on a private repository needs a paid GitHub plan.

Because this is a static host, the app stores your records in the browser's `localStorage` (keys `ona-pe-profile`, `ona-pe-shifts`) rather than in files. That means records are per-browser and per-device — use the **Export** button at the top of the page (or **Profile → Export JSON**) to download a backup, and **Import** beside it (or in the Profile sheet) to load one on another device. Importing asks first, since it replaces what is saved. Clearing site data will clear them.

(The same `index.html` also runs inside Rool, where it can write `profile.json` and `shifts.json` in its app folder instead. Those two files are personal data and are not part of this repository.)

## The rules it applies

Sources: the local appendices of the Hamilton Health Sciences Corporation collective agreement (document HAMHS01.C27, expires 31 March 2027) and the Hospital Central Provincial Agreement 2025–2027. The local document supplies the wage grid and the premium triggers; the central agreement supplies the dollar amounts.

| Item | Rate / rule |
| --- | --- |
| Wage grid | Appendix 3, two columns: 1 Apr 2025 / 1 Apr 2026 (RN: $40.24 → $57.68, and $41.15 → $58.98) |
| Evening (15:00–23:00) | $2.25 / h |
| Night (23:00–07:00) | $2.98 / h |
| Weekend (Fri 24:00 – Sun 24:00) | $3.14 / h |
| Overtime | 1.5x (2x on a paid holiday worked on a day off) |
| Scheduling premium (14.03) | 1.5x on the affected tour |
| Worked paid holiday | 1.5x + lieu day (full-time) / 1.5x (part-time) |
| Standby | $3.45 / h ($5.05 / h on a holiday) |
| Call-back | 2x, minimum 4 h |
| In charge (19.04(b)) | $4.00 / h |
| Short-notice change (14.12) | 1.5x on the next shift — tick box per shift |
| Part-time in lieu of fringe benefits | 14% of straight time (10% if in the pension plan) |
| Part-time vacation pay | 4–14%, as set in the profile |
| Part-time overtime threshold | 75 h per two weeks |
| Paid holidays | 12 a year (Local F-1) |

## Caveats

- **An estimate, not a pay statement.** Check the numbers against your own pay stub before relying on them.
- Set **Profile → First day of a pay period** to a real payday from your statement. The default anchor (5 January 2026) is a placeholder, and the part-time 75 h threshold and the period boundaries hang off it.
- The premium dollar amounts come from the union-published 2025–2027 central agreement text; confirm them against the printed agreement before treating them as authoritative.
- The education bonus (Appendix 4) is calculated but is not yet shown in the summary, and the 14.12 short-notice premium is a manual tick box because it depends on notice that the calendar cannot see.
- The app is not affiliated with, or endorsed by, ONA or Hamilton Health Sciences.

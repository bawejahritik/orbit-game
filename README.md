# ORBIT — Alpha 0.3.1

A dependency-free, mobile-first orbital survival game. Two lanes, one touch, six difficulty stages.

## Run locally

```sh
python3 -m http.server 8080 --directory public
```
Open http://localhost:8080. For service workers and installation, use HTTPS or localhost.

## Deploy

- Cloudflare Pages: upload the contents of public/ or import the repository with no build command and output directory public.
- Vercel: import the repository with the Other framework preset and public as output directory.
- GitHub Pages: enable GitHub Actions as the source in repository Settings > Pages, then run the Pages workflow (if present).
- A shared URL is not access control. Enable host-level protection before distributing if necessary.

## Testing

```sh
node --check public/game.js
node --check public/sw.js
node tests/core.cjs
```
Core tests use a mocked DOM and deterministic random sequence. Actual mobile rendering, offline installation, audio and vibration require device verification.

## Alpha playtest data

Local-only counts of games started/completed, restarts, recent scores, duration, level, energy, streak, dodges and best score. Players can export JSON voluntarily. No accounts, ads or remote telemetry.

ORBIT is a working title; check brand and store listing availability before commercial launch.

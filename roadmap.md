# Roadmap

A running list of future work for the Business Process Agent Starter Kits site.
Items are grouped by priority. Move things up as they become relevant.

> **Status:** 11 kits done and live now, with ~10 more coming soon (scaling toward 35).

## High priority

- **⏳ Go live with the 11-kit version — pending teammate verification.** The new grouped, 11-kit catalog is built and committed locally but NOT yet published to the live site (https://microsoft.github.io/business-process-agent-starter-kits/). Hold off pushing to the live link until teammates finish verifying all the newly built agents. Once verified: push to `main` and publish the release assets below.
- **Publish release assets for the 10 new kits.** Cards for the 10 new kits are live in `index.html`, but their download links point to `releases/latest/download/<kit>.zip` and will 404 until each `<kit>.zip` is published as a GitHub Release asset.

## Medium priority

- **Grow the kit catalog.** Continue adding agent starter kits, scaling toward 35. Each new kit = publish a GitHub Release with a stable `<kit>.zip` asset name + add a card in `index.html`.

## Low priority

- **Page-view analytics.** GitHub Pages has no native visitor tracking. Add a cookieless analytics snippet (e.g. Cloudflare Web Analytics) to `index.html` to measure page views. Pending Microsoft privacy/telemetry approval before adding any third-party tracker. (Release-asset download counts are already tracked automatically by GitHub.)

## Done

- Added 10 new kits (11 total live now): Clause Drafting, eDiscovery Review, Regulatory Tracker, Forecast Analysis, Renewal Planning, Issue Diagnosis, Service Routing, Campaign Brief, Content Creation, and Log Anomaly — cards added in `index.html` and hero stat updated to 11.
- Published the site via GitHub Pages at https://microsoft.github.io/business-process-agent-starter-kits/.
- Centered the kits grid (max 3 columns, centered remainder row).
- Wired the Job Description Agent card to a one-click latest-release download.

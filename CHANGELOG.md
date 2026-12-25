# Changelog

## Unreleased

- Composer-dock meter restyled to match the Antigravity and Command Code usage
  meters: a bordered pill (24px tall, 999px radius, 0.5px border, 11px type,
  `Go` label) with green/amber/red rings and whole-percent readings, and a
  300px detail card with a title row + Refresh button and one progress row per
  window.
- English-only: translated the README, the package description and source
  comments, removed the `zh` client dictionary and `locale/zh.json`, and made
  the validator check `locale/en.json`.
- README: the one-line fork install sits at the top; badges, release links and
  package metadata point at `anthony1x6000/dsh-plugin-opencode-go-usage`.
- The composer-dock meter now mounts only while the Session's active model is
  `opencode-go`. Picking another provider unmounts it, which stops polling and
  closes an open detail card; a new Session shows nothing until a model is
  selected or a turn runs.

## 1.0.1 — 2026-11-03

Docs and packaging only; no runtime changes.

- README: npm and GitHub Release badges, separate install paths for npm / GitHub
  Release tarball / local development, and an English summary.
- Added `.github/workflows/publish.yml`: pushing a `v*` tag publishes to npm via
  OIDC trusted publishing (provenance) and attaches the tarball to the release.
- Recorded the npm publication and the trusted-publisher setup in the README.

## 1.0.0 — 2026-10-26

First public release.

- Composer-dock meter for the OpenCode Go subscription: rolling 5-hour, weekly
  and monthly windows rendered as small rings plus used percentages.
- Click-open detail card matching the shipped stat-dialog card metrics
  (16px padding, 12/18px type, 76px label column, 6/16px grid gaps, title rule).
- Settings-metrics detail rows with per-window quota progress bars and reset
  countdowns.
- Host half resolves the API key from plugin config, the Harness credential
  service (`OPENCODE_GO_API_KEY`), or OpenCode's own `auth.json`, then polls
  `https://opencode.ai/zen/go/v1/usage`. The key never reaches the browser.
- Same-origin JSON route with demand-driven refresh, in-flight coalescing and a
  minimum upstream interval; background polling is visually silent and a
  transient failure keeps the last good reading.

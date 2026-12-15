# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

React 19 + Vite 6 + MUI 7 single-page app for idiomstats.com. This repo is one of three that make up
the site — see `../CLAUDE.md` in the parent workspace for how it fits with `portfolio_backend` and
`portfolio_compose`, and for the DEV / DOCKER-DEV / production run modes.

This repo ships **two things**: the SPA, and the nginx configuration that fronts the whole site.
`nginx.conf` here is the production edge server — TLS termination, static file serving, and the API
reverse proxy all live in this repo, not in `portfolio_compose`. Treat `nginx.conf` as
production infrastructure, not frontend tooling.

`README.md` is the untouched Vite starter template; ignore it.

## The nginx / vite proxy contract

The SPA calls the API with **relative** baseURLs — `/core-api` and `/idioms-api`
(`src/services/axiosServices.jsx`, both with a 2000 ms timeout). There is no API host constant and no
cross-origin request in normal operation. That works because two separate configs route the same
path prefixes to Django:

| | dev (`npm run dev`) | production (container) |
|---|---|---|
| config | `vite.config.js` `server.proxy` | `nginx.conf` `location` blocks |
| API | `^/(.*-api\|api-auth)` → `localhost:8000` | `^/(admin\|.*-api\|api-auth)/` → `backend:8000` |
| admin | `/admin` → `localhost:8000` | (included above) |
| Django static | `^/static/(admin\|rest_framework)` → `:8000` | `/static/` → shared `django-static` volume |
| SPA routes | vite dev server | `try_files $uri $uri/ /index.html` |

**Any new API prefix must be added to both**, or it will work in DEV and 404 in production (or vice
versa). Note the shapes differ: nginx requires a trailing slash in the pattern, vite does not.

nginx also strips `Authorization` on proxied requests (`proxy_set_header Authorization ""`), because
that header belongs to nginx basic auth and would otherwise confuse Django. Basic auth itself is
currently commented out, with the `.htpasswd` still mounted from `../nginx/auth`.

Access/error logs are written twice — to stdout/stderr and to `/nginx-logs/*.log`, which is
bind-mounted to `../nginx/nginx-logs` for offline GoAccess reports.

### The DOCKER DEV stash

`nginx.conf` and `Dockerfile` on `main` are TLS-only: `listen 443 ssl http2` with certs at
`/etc/nginx/ssl/live/idiomstats.com/`, a `listen 80` server that 301s everything to HTTPS, HSTS and
`X-Frame-Options` headers, and `server_name idiomstats.com www.idiomstats.com`. Running that locally
fails without real certs, so the `DOCKER DEV` stash rewrites both files down to a single plain
`listen 80` / `server_name localhost` server with no redirect and no security headers.

`git stash apply <DOCKER DEV>` for local container testing; `git restore .` before building an image
to push.

## Application structure

`main.jsx` mounts `BrowserRouter` + `CssBaseline`; `App.jsx` renders `Header` and a `Routes` block
where **only `/` is live**, pointing at `ChartPage`. `About` and `Account` have commented-out routes;
`Home`, `IndexPage` and `Footer` are imported but never rendered. A third commented route references
`SearchPage`, which **no longer exists** — it was deleted in commit `0c4e42b` ("Remove SearchPage (old
version of ChartPage)"), so uncommenting that line breaks the build. The site is effectively one page.

Styling is MUI `sx` props throughout, plus a hardcoded `#b293cf` page background and dashed debug
borders in `ChartPage`. `App.css` is entirely commented out, but `index.css` still carries live
`body` and `code` rules below its commented Vite block — don't delete it as a leftover.

### ChartPage is the whole app

`src/pages/search_page/ChartPage.jsx` owns all state and passes setters down. Its children are
presentational except for the three that fetch on their own: `CorpusSelect` (`GET corpora/`),
`IdiomSelect` (`GET idioms/`), and `MatchList` (`POST bulk_matches/`).

Search lifecycle:

1. `handleSearchPatternInCorpus` validates locally, then `POST start_search/` with `corpus_id` plus
   either `idiom_id` or `custom_regex_pattern` (never both — the backend 400s on both).
2. `startPolling` recursively `setTimeout`s itself every **500 ms**, calling
   `GET searchsessions/<id>/?include_match_ids=true`, until `is_completed`. Each tick refreshes the
   progress bar, the `MatchInfo` panel, and the chart.
3. `MatchList` diffs the incoming `matchIds` against what it has and requests only the new ones via
   `bulk_matches/`, appending to its list — so results stream in as the search progresses.

**The polling filter is the easy trap:** `reduceSearchStatus` rebuilds the status object using
`Object.keys(defaultSearchStatus)` from `SearchPageConstants.jsx` as a key mask. A new field added to
the backend serializer will be silently dropped from `searchStatus` unless it is also added to
`defaultSearchStatus`. (`matchInfo` is separate — it's built by `formatUpdatedMatchInfo`, which reads
straight off the raw response, so fields consumed there don't need the mask.)

Two things to know before touching the poll loop:

- `pollingRef` is dead state: it holds the timeout id but nothing ever reads or clears it, including
  on unmount. This is harmless today only because `MatchInfo`'s button is `disabled={isPolling}`, so
  a second search can't start mid-poll. The `Old working changes` stash defeats that guard — its
  Enter-key handler fires on a `TextField` that isn't disabled — and would leave two loops running.
- The 2000 ms axios timeout is a real ceiling. `searchsessions/<id>/?include_match_ids=true` returns
  **all** match ids unpaginated, and `MatchList` requests every newly-seen id in a single
  `bulk_matches/` POST. A high-hit-rate pattern makes that one request large enough to time out, and
  the failure is a silent `console.error` with no UI feedback.

### Chart layer

`SearchChart.jsx` bypasses `react-chartjs-2` and drives `chart.js` imperatively: it registers
`BarWithErrorBarsController` / `BarWithErrorBar` from `chartjs-chart-error-bars`, constructs the
`Chart` once in a mount effect, and mutates `datasets[0].data` + `.update()` in a second effect keyed
on `data.frequencies`. Only `frequencies` is refreshed on update — changing labels or colors after
mount requires touching that effect. `SearchChartContainer` passes an `animationDuration={800}` prop
that `SearchChart` never destructures, so it has no effect; the real duration is `400` in
`chartConstants.js`.

Frequencies are converted from the backend's raw proportion by `frequencyScalingFactor`
(`1000000`, i.e. matches per million words) in `SearchPageConstants.jsx`, and the axis label in
`chartConstants.js` derives its text from that same constant. `chartUtils.js` also contains a
`calculateFrequency` helper hardcoded to *10,000* words and a `formatChartDataDemo` function — both
are dead code from an earlier multi-corpus design. The live path is
`formatChartDataSingleMatchInfo`, which emits `{x, xMin, xMax}` points for the error bars.

### Notes on the current UI

- "Choose Random Idiom" picks client-side from the already-fetched idiom list; it does *not* call the
  backend's `idioms/random/` endpoint (which exists and is throttled).
- The custom-pattern default is `\bin a nutshell\b`. Custom regexes are capped at 127 chars by the
  backend model. Patterns shorter than 10 chars are rejected — but by the backend's *worker thread*,
  not by `start_search`, so the POST succeeds and the failure arrives as a `-1` sentinel on the next
  poll with no error message. `ChartPage` only guards against an empty string, so there is nothing
  client-side to surface it.
- The `Old working changes` stash adds an Enter-key submit handler to `CustomPatternField` — unrelated
  WIP, not part of any run mode.
- The `WIP: idiom dropdown triggers random selection` stash (2026-08-01) passes `MenuProps` to the
  idiom `Select` in `IdiomSelect.jsx`: menu anchored below the field, paper capped at 200px tall. Its
  message names the bug it presumably targets (the long menu opening over "Choose Random Idiom"), not
  the change. Unverified WIP, not part of any run mode.
- When `start_search` fails corpus validation, the backend sends a bare 500 with no message (see
  the backend `CLAUDE.md`). The SPA can only show `errorMatchInfo` ("error" in every field).

## Commands

```bash
npm install
npm run dev      # http://localhost:5173 — needs Django on :8000 for the proxy to resolve
npm run build    # → dist/, what the Docker build stage copies into nginx
npm run preview
npm run lint     # eslint 9 flat config
```

There is no test setup. `eslint.config.js` is **gitignored** despite existing locally, so `npm run
lint` may fail on a fresh clone. Locally (2026-12-15) `npm run build` succeeds, with Vite's
>500 kB chunk warning, and `npm run lint` reports 10 warnings and no errors.

Debugging the SPA in Chrome uses the workspace-level `../.vscode/launch.json` config, which points at
`:5173` with `webRoot` set to this repo's `src/`.

## Docker build

Two stages: `node:20.18.0-alpine` runs `npm ci` + `npm run build`, then `nginx:alpine` receives
`dist/` at `/usr/share/nginx/html` and `nginx.conf` at `/etc/nginx/conf.d/default.conf`. Note the
build stage uses Node 20 while local dev may be on a different version — `package-lock.json` is
committed and `npm ci` is used, so keep the lockfile in sync. (Local Node is 20.18.1, matching.)

Two version risks in the image. First, Node 20 reached end-of-life in April 2026. Second,
`nginx:alpine` is an unpinned tag, so each rebuild picks up whatever nginx is current, and the image
last pushed is from September 2025. Recent nginx versions log a deprecation warning for
`listen 443 ssl http2;` and expect a separate `http2 on;` directive instead. That warning is
harmless, but check `docker compose logs frontend` after the first rebuild.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues, managed via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) used as-is. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: `CONTEXT.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.

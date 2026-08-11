# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this project is

**uplog** is a Japanese-language habit-tracker **PWA** (Progressive Web App).
The theme is 朝活・早起き ("morning activity / early rising") — the app tracks a
20-session "season" challenge for building habits, with gamified tiers, streaks,
badges, and shareable cards. UI text is Japanese; the codebase is React.

The app is **fully client-side**: no backend, no network API. All user data lives
in the browser's `localStorage`. It is deployed as static files (GitHub Pages)
and is installable/offline-capable via a service worker + web manifest.

## Repository layout — read this first

The repo contains only **three tracked files**:

| File | Role |
| --- | --- |
| `index.html` | The **entire application**, self-contained (~1.4 MB). Contains the boot screen, an embedded base64 PWA manifest + icons, base64-embedded React libraries, the base64-embedded application source, a tiny module loader, and the service-worker registration. |
| `sw.js` | Service worker. Network-first for navigations (always latest when online), cache fallback when offline. Cache name `uplog-nf1`. |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (no Jekyll processing). |

There is **no `package.json`, no bundler config, no build script, and no `src/`
directory in the repo.** `index.html` is a pre-built, self-contained artifact.
Every commit in history is literally "Update index.html" — the file is
regenerated externally and committed wholesale.

### How `index.html` is structured

`index.html` is only ~63 physical lines, but two of them are enormous:

- `<style>` (lines ~15–24): boot-screen CSS only (the flame splash).
- Embedded `<link rel="manifest" href="data:application/manifest+json;base64,…">`:
  the PWA manifest and app icons, base64-encoded.
- **Loader `<script>` (line ~29–56):**
  - `var SRC = {…}` — base64-encoded **React runtime** modules
    (`react`, `scheduler`, `react-dom`, `react-dom/client`), production builds.
  - `var APP = "…"` — the **base64-encoded application source** (~272 KB / ~3,900
    lines of JS decoded). **This is the real source of truth for app behavior.**
  - A minimal CommonJS-style `req(name)` loader that `atob`-decodes each `SRC`
    entry, runs it with `new Function`, assembles `React`/`ReactDOM` onto
    `window`, then `eval`s the decoded `APP`.
- Boot-hide `<script>`: removes the splash once `#root` has children.
- Service-worker registration `<script>`: registers `./sw.js`.

`dec(b)` = `decodeURIComponent(escape(atob(b)))` — base64 → UTF-8 (handles the
Japanese strings).

## Working with the application source (the critical workflow)

Because the app lives inside the base64 `APP` string, you **cannot meaningfully
edit `index.html` by hand**. The practical, reliable workflow is:

1. **Decode** the `APP` base64 blob out of `index.html` into a `.js` file.
2. **Edit** the decoded JavaScript.
3. **Re-encode** it and splice it back into the `var APP = "…";` assignment,
   leaving `SRC` (the React runtime) and everything else untouched.

A helper script (Python) that round-trips the decode/edit/encode cycle:

```python
import re, base64, sys

HTML = "index.html"

def read_app():
    html = open(HTML, encoding="utf-8").read()
    m = re.search(r'var APP = "([^"]+)"', html)
    return base64.b64decode(m.group(1)).decode("utf-8")

def write_app(new_src):
    html = open(HTML, encoding="utf-8").read()
    b64 = base64.b64encode(new_src.encode("utf-8")).decode("ascii")
    html = re.sub(r'(var APP = ")[^"]+(")', lambda _m: _m.group(1) + b64 + _m.group(2), html, count=1)
    open(HTML, "w", encoding="utf-8").write(html)

# decode: python3 helper.py decode > app.js   (edit app.js)   encode: python3 helper.py encode app.js
if __name__ == "__main__":
    if sys.argv[1] == "decode":
        sys.stdout.write(read_app())
    elif sys.argv[1] == "encode":
        write_app(open(sys.argv[2], encoding="utf-8").read())
```

The same technique applies to `SRC` entries and the manifest data-URI if you ever
need to inspect them, but **do not modify the React runtime** — only the `APP`
blob should change for feature work.

Notes when editing the decoded app source:
- It is **plain ES2015+ JavaScript using `React.createElement` — there is no JSX**
  and no transpile step. Write `React.createElement(...)`, not `<Tag/>`.
- Hooks are destructured at the top: `const { useState, useEffect, useLayoutEffect, useRef } = React;`.
- Keep it valid for direct `eval` — no `import`/`export`, no bundler features.
- There is a visible build marker string in the source (e.g. `"build 0711-gauge2"`
  rendered at the bottom of the log tab). Bump it when you ship a meaningful change
  so you can confirm the running build.

## Application architecture (inside the `APP` source)

Single-file React app rendered with `ReactDOM.createRoot(document.getElementById("root")).render(...)`.

### Storage
- `window.storage` is a Promise-based wrapper over `localStorage`
  (`get`/`set`/`delete`/`list`). It's polyfilled at the top of the app if absent.
- All keys are prefixed `uplog:`. Core keys:
  `uplog:season`, `uplog:records`, `uplog:history`, `uplog:habitlist`,
  `uplog:daystart`, `uplog:run`, `uplog:badges`.
- **Multi-habit:** up to `MAX_HABITS = 5` habits. Habit id `1` uses the bare key;
  ids `> 1` append `:<hid>` (e.g. `uplog:records:2`). Helpers: `skSeason(hid)`,
  `skRecords(hid)`, `skHistory(hid)`, `skRun(hid)`, `skBadges(hid)`.
  `uplog:habitlist` stores the array of active habit ids.

### Core data shapes
- **Season** (`DEFAULT_SEASON`): `{ id, habit ("wake" | custom), ideal, theme,
  targetTime ("HH:MM"), targetMin, days[7 bool], notifyOn, vowPhoto, cumHours,
  startDate }`. A season is `SEASON_LEN = 20` sessions.
- **Record**: `{ ts, sessions: [{ ts, min }], minutes, wakeMin, note, photo, success }`.
  `migrateRecords()` upgrades legacy records that lack `sessions`. For the "wake"
  habit a record is finalized once `wakeMin != null`.
- **Badges**: an object keyed by milestone day-count → the timestamp it was earned.

### Derivation / gamification logic (pure functions near the top)
- `deriveSlots(season, records)` maps records onto the 20 dated slots and computes
  per-slot `status`: `done` / `hole` / `pending` / `future`. Day boundaries respect
  `DAY_START_MIN` (configurable "start of day"; key `uplog:daystart`).
- `chainStats(status)` → current `streak` and `best` streak.
- **Tiers** (`TIERS`, by cumulative hours): BRONZE → SILVER → GOLD → PLATINUM →
  LEGEND, with finer `SUBTIERS` (e.g. GOLD I/II/III). `getTier`, `getSubTier`.
- **Streak states** (`STREAK_STATES`): 点火 → 燃焼 → 覚醒 → 灼熱 → 極 (flame intensity).
- `buildSeasonSummary`, `deriveSc`, `deriveReflect`, `curSummary` produce the
  summary/season-card/reflection data.

### Screens & navigation
- **`App`** — root. Bottom tab bar `TABS = home / add(＋) / log`. `SwipeDeck` swipes
  between multiple habits. Full-screen overlays for setup / share / badge / limit.
- **`SetupScreen`** — multi-step onboarding wizard (habit → ideal → morning →
  duration → schedule → vow/photo).
- **`HomeScreen`** — main recording surface (the 20-cell grid, streak flame, tier).
- **`ReflectScreen`** / **`HistoryScreen`** / **`BadgeScreen`** — the "log" tab
  content (reflection editor, past seasons, earned 称号/badges).
- **`ShareScreen`** — generates shareable summary cards.
- Editing sheets: `SeasonEditSheet`, `RecEditSheet`. Image tooling: `CropModal`,
  `downscaleImage`, `renderCrop` (vow photos and banner crops).
- Audio feedback via Web Audio: `playIgnite`, `playRecordSound`, `playDon`.
- Theming: dark boot splash (`#08090F`), light in-app theme (`LT`, background
  `#F3F2F0`); serif = Hiragino Mincho, sans = Hiragino Sans.

## Deployment & PWA behavior
- Static hosting (GitHub Pages). Pushing the built `index.html` / `sw.js` deploys.
- `sw.js` is **network-first for navigations**, so an online reload always fetches
  the newest `index.html`; offline falls back to cache. Its header comment notes
  the file itself shouldn't need changing again — treat `sw.js` as stable and
  avoid churning the cache name unless you intend to invalidate all caches.
- The manifest (`display: standalone`, portrait, theme `#08090F`) makes it
  installable to the home screen.

## Conventions & guardrails for changes
- **Preserve the single-file, no-build, offline-first design.** Do not introduce
  a bundler, `node_modules`, external CDN links, or network dependencies unless the
  user explicitly asks — the app must keep working fully offline from `localStorage`.
- Make behavior changes by editing the **decoded `APP` source**, then re-embedding
  (see the workflow above). Never hand-edit the base64 directly.
- Keep everything client-side and privacy-preserving: user data stays in the
  browser; there is no server to send it to.
- UI copy is Japanese — match the existing tone and terminology (季節/season,
  称号/title-badge, etc.).
- After editing, sanity-check by opening `index.html` in a browser (no build step);
  the boot flame should clear once React mounts.

## Git workflow
- Default branch: `main`. Do all work on the branch you were assigned; commit with
  clear messages and push with `git push -u origin <branch>`.
- Do **not** open a pull request unless explicitly asked.

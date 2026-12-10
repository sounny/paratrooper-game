# Paratrooper: Stick the Landing

A 2D paratrooper game built for **Open Arcade**. Exit a C-130 on a static line,
steer your round canopy through wind layers and cloud turbulence, stay on the
glide corridor, grab supply bundles on the way down, and stick the landing on
the drop zone. Five jumps — Ground Week, Tower Week, Jump Week, a night jump
and a sunrise jump — to earn your jump wings.

**Play it:** open `index.html` in any browser. It runs fully offline.

**Controls:** ← → steer (slip) · ↓ flare before touchdown · ↑ slip to dive ·
Space to jump · Enter for the next jump · M toggles sound. Touch buttons
appear on mobile.

## The Open Arcade rules (non-negotiable)

Every version of this game, on every branch, must follow them:

- **Zero tracking, zero analytics, zero ads.** No Google Analytics, no
  counters, no fingerprinting — this project is an explicit exception to any
  "always add analytics" habit.
- **No external network calls.** No CDNs, no web fonts, no remote images.
  Everything ships in this repository.
- **No cookies, no localStorage profiling.** The game keeps nothing about the
  player between sessions.
- **Fully self-contained static HTML/CSS/JS** that runs offline from the
  files in this repo (a single `index.html` is the house style).

## Theme

A small tribute to paratroopers and airborne training culture, kept accurate
and respectful: jumpmaster commands ("Stand up! Hook up!"), the static line,
the glide to a panel-marked DZ with a windsock, the PLF (parachute landing
fall), "feet and knees together", jump wings after five jumps, and the
parting blessing — *blue skies and soft landings*. Airborne All The Way.

## Repository layout

- `index.html` — the whole game (base version on `main`)
- `BRIEF.md` — the full build brief: spec, culture notes, and the rules above
- `icon.svg`, `banner.svg` — artwork in the Open Arcade style
- `.github/workflows/pages.yml` — deploys the site to GitHub Pages

## GitHub Pages

The included workflow deploys the repo root to GitHub Pages on every push to
`main` and tries to enable Pages automatically. If the first run cannot
enable it, turn it on once by hand: **Settings → Pages → Build and
deployment → Source: GitHub Actions**. The game will then live at
`https://sounny.github.io/paratrooper-game/`.

## Contributing

Improvements land as pull requests against `main`. Three AI coding tools
(Antigravity, Claude Code, Cursor) were each given the same brief in
`BRIEF.md` and opened their own PRs — compare them, mix the best ideas, and
merge by hand. Nothing merges itself.

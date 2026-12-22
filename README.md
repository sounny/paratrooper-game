# Paratrooper: Stick the Landing

A 2D paratrooper game built for **OpenArcade**. Exit a C-130 on a static line,
steer your round canopy through multi-layer winds and cloud turbulence, stay on
the wind-integrated glide corridor, grab supply bundles on the way down, and
stick the landing on the drop zone. Five jumps (Ground Week, Tower Week, Jump
Week, a night jump, and a sunrise jump) to earn your jump wings.

**Play it:**
- Standalone (GitHub Pages): https://sounny.github.io/paratrooper-game/
- On OpenArcade: https://openarcade.sounny.com/
- Offline: open `index.html` in any browser.

**Controls:**
- **Keyboard:** `Left / Right` (or `A / D`) slip left/right, `Up` (or `W`) dive,
  `Down` (or `S` / `Space` under canopy) flare before touchdown, `Space` exit
  aircraft, `Enter` continue, `P` pause, `R` retry current jump, `M` toggle sound.
- **Touch:** one-thumb drag anywhere on the sky during canopy flight (or use the
  on-screen `SLIP L`, `SLIP R`, `DIVE`, and `FLARE` buttons).
- **Gamepad:** Left stick or D-pad to steer/dive/flare, `A` to exit/confirm,
  `B / X` to flare, `Start` to pause.

After earning your wings, click any jump in the 5-jump log to practice it.

## The OpenArcade rules (non-negotiable)

Every version of this game follows them:

- **Zero tracking, zero analytics, zero ads.** No Google Analytics, no
  counters, no fingerprinting.
- **No external network calls.** No CDNs, no web fonts, no remote images.
  Everything ships in this repository under a strict `Content-Security-Policy`.
- **No cookies, no localStorage profiling.** The game keeps nothing about the
  player between sessions.
- **Fully self-contained static HTML/CSS/JS** that runs offline from the
  files in this repo.

## Theme

A small tribute to paratroopers and airborne training culture, kept accurate
and respectful: jumpmaster commands ("Stand up! Hook up!"), the static line,
the glide to a panel-marked DZ with a windsock, the PLF (parachute landing
fall), "feet and knees together", jump wings after five jumps, and the
parting blessing: *blue skies and soft landings*. Airborne All The Way.

## Repository layout

- `index.html` - the whole game (synthesized production build on `main`)
- `BRIEF.md` - the full build brief: spec, culture notes, and the rules above
- `icon.svg`, `banner.svg` - artwork in the OpenArcade style
- `.github/workflows/pages.yml` - deploys the site to GitHub Pages

## GitHub Pages

The included workflow deploys the repo root to GitHub Pages on every push to
`main` at `https://sounny.github.io/paratrooper-game/`.

## Contributing

Three AI coding tools (Antigravity, Claude Code, Cursor) each built an
independent version against `BRIEF.md` on the comparison branches
(`version-agy`, `version-claude`, `version-cursor`). The synthesized production
version now lives on `main` and ships to both GitHub Pages and OpenArcade.

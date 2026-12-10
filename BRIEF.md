# Build Brief — Paratrooper: Stick the Landing

You are improving a small 2D browser game. Work only in this repository.
Deliver a complete, playable game in a single self-contained `index.html`
(you may adjust `icon.svg` / `banner.svg` too). Do not break the rules.

## The game

Side-view 2D, canvas-based, in the clean flat style of the Open Arcade games
Cloud Hopper and Swell Rider: bright sky gradient, rounded chunky shapes,
bold rounded typography, friendly colors, everything drawn in code (canvas
paths) or inline SVG. No image files, no sprite sheets from the web.

Core loop:

1. A C-130-style transport flies across the top of the screen. A jumpmaster
   call sequence plays ("STAND UP!", "HOOK UP!", "SOUND OFF FOR EQUIPMENT
   CHECK!", "STAND IN THE DOOR!"). The player presses Space to exit — best
   on the green light.
2. Brief freefall, then the static line deploys an olive round canopy
   automatically.
3. Under canopy the player steers left/right (slip), dives (up), and flares
   (down) to slow the descent before touchdown.
4. Wind pushes the jumper sideways and changes with altitude layers; gusts
   come and go. A windsock on the DZ and a wind readout show it.
5. Cloud banks cause turbulence (shake + drift) while the jumper is inside.
6. A dashed gold glide corridor funnels from the exit point to the drop
   zone; time spent inside it earns bonus points.
7. Supply bundles on mini-parachutes can be collected while falling (+150).
8. Landing on the DZ scores by ring (bullseye / inner / on the DZ / off),
   plus a landing-fall grade: stand-up landing (soft) > good PLF > a
   "feet… knees… face" arrival. Flare at the right moment to land soft.
9. Five jumps of rising difficulty (more wind, smaller DZ, more clouds).
   Jump 4 is a night jump, jump 5 a sunrise jump. After five jumps the
   player earns jump wings and sees the final score.

## Paratrooper culture notes (use accurately and respectfully)

- **Airborne All The Way** (AATW) — the paratrooper motto.
- **"Blue skies"** / "Blue skies and soft landings" — the traditional
  paratrooper farewell and blessing. (This is the "blue something" tattoo.)
- **Jumpmaster commands**: "Stand up! Hook up! Sound off for equipment
  check! Stand in the door!" then the green light and "Go!"
- **Static line**: the cable that deploys the canopy automatically as the
  jumper exits — no ripcord at training altitudes (~1,250 ft AGL).
- **PLF — Parachute Landing Fall**: the five-point roll taught to absorb a
  fast round-canopy descent; "feet and knees together" is the mantra.
- **Jump wings**: earned after five jumps at Airborne School (Ground Week,
  Tower Week, Jump Week — Fort Moore). Level names come from this.
- **DZ**: drop zone, marked on the ground with panels and a windsock.
- Canopy: olive-drab round parachute (T-10/T-11 style) — it descends fast,
  which is why the PLF exists. Steering is by slips/toggles, modest and
  drifty, not fighter-jet agility. Keep the feel floaty, not twitchy.

## Open Arcade guidelines (hard rules — a version that breaks these fails)

- Zero tracking, zero analytics, zero ads. No exceptions, no "anonymous"
  counters.
- No external network calls at runtime: no CDNs, no Google Fonts, no remote
  images or scripts. System font stack only.
- No cookies, no localStorage/sessionStorage, no fingerprinting, no storing
  anything about the player.
- Fully self-contained static files; the game must run offline by opening
  `index.html` (file:// or any static host / GitHub Pages).
- No copyrighted assets, characters, music, or text. All art is drawn in
  code or original inline SVG.

## Craft bar

- Smooth requestAnimationFrame loop with delta time, devicePixelRatio-aware
  canvas, responsive layout, keyboard AND touch controls.
- The game must be winnable and losable-by-points on every level: check the
  wind strength against steering authority so a good player can always
  reach the DZ, and a careless one lands in the trees.
- Keep the code tidy and commented; this is a teaching codebase.
- Sound, if any, must be synthesized WebAudio (no files) with an M mute.

## What "done" means for your branch

- `index.html` loads with zero console errors and plays start to finish:
  title → five jumps → wings screen → restart.
- All hard rules above hold (grep your own work for http://, https://,
  localStorage, gtag, analytics before you finish).

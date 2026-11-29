# CHAOS EXPRESS — فوضى إكسبريس

Arabic-first arcade delivery game, packaged as a Next.js App Router project.

## Stack
- Next.js 16.4.6 (stable release)
- React 19.2
- TypeScript
- Original Canvas 2D game and procedural Web Audio effects in `public/game.html`

## Run locally
1. Install Node.js 20.9 or newer.
2. In this folder run:

```bash
npm install
npm run dev
```

3. Open http://localhost:3000

For production:

```bash
npm run build
npm start
```

## Controls
- Desktop: Arrow keys or A/D to steer; Space to drift; Shift to turbo; E/F to honk; Escape to pause.
- Mobile: on-screen steering, horn, drift, and turbo buttons.

## Game modes
- Pizza Panic: collect 3 pizza slices and reach the delivery distance.
- Goat Problem: collect carrots and honk near the goat to recover the package.
- Traffic Apocalypse: survive 75 seconds.
- Endless Chaos: survive as long as possible.

## Included
Arabic RTL default, English toggle, responsive controls, scrolling city, traffic and obstacles, collisions, package health, turbo, drift, near-miss combos, coins, procedural sound effects and looping music, garage unlocks, achievements, local save, settings, and results screen.

## Notes
The game is a playable vertical-slice prototype using original vector/canvas art and synthesized audio. It runs without a login, backend, or API key. The game page is served as a static asset inside the Next.js app to keep the real-time loop isolated from React rendering.

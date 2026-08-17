# Carom

Carom is a browser-only neon top-down paddle duel. Curve shots with paddle motion, bank them around two swaying rotating gates, and win by two points.

## Run

`npm install` then `npm run dev` starts a local development server. `npm run build` writes the deployable static site to `dist/`.

## Controls

- Solo: `W` / `S` (or arrows) move the left paddle.
- Versus: left uses `W` / `S`; right uses arrow keys.
- `Esc` or `P` pauses, `M` toggles sound, and backtick toggles the diagnostic overlay.
- Menus: arrows or `W`/`S`, then `Enter`/`Space`.

The deterministic developer automation API is available as `window.__carom`.

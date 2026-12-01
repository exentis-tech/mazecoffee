# Contributing to Café Escape

Thanks for wanting to make the café even more chaotic! ☕

## Quick start

1. Fork the repo and create a branch: `git checkout -b my-feature`
2. Serve the folder locally: `python3 -m http.server 8080`, then open http://localhost:8080
3. Make your change in `index.html`, then test it on a phone-sized screen (Chrome DevTools → device toolbar).
4. Open a pull request with a short description and, ideally, a screenshot or GIF.

## Where things live in `index.html`

| Search for | What it is |
|---|---|
| `GRUMBLE`, `REASONS`, `IMPATIENT`, `BYE` | Dialogue lines. Adding funny lines here is the easiest way to contribute |
| `HEROES` | Playable heroes and their outfit parameters |
| `FLOORS` and the `.f-*` CSS classes | Floor themes |
| `headSvg`, `personSvg`, `heroSvg` | The character art generator |
| `tableSvg`, `plantSvg`, `petSvg` | Furniture and pets |
| `//GEN-START … //GEN-END` | Level generator and solver (pure functions, also run in the Web Worker) |
| `SFX`, `schedule` | Sound effects and the lo-fi music loop |

## Guidelines

- Keep it **one self-contained file** with no build step and no external libraries (Google Fonts is the only exception).
- Keep it **phone-first**: touch targets of at least 44 px, and test at 360 px wide.
- The level generator must stay **deterministic**: level N is the same on every device.
- If you change the generator, check that levels still solve and that generation stays fast. The `window.__CE` debug hook exposes `gen` and `solve`.
- Keep humour friendly: tease the situation, not real people or groups.

## Reporting bugs

Open an issue with your device and browser, the level number, and what happened. A screenshot helps a lot.

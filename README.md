<div align="center">

<img src="icons/icon-192.png" width="120" alt="Café Escape icon">

# Café Escape ☕🏃

**A funny coffee-shop maze puzzle for your phone.**
It's rush hour, every seat is taken, and one customer *really* needs to go home.
Slide the grumpy regulars out of the way, then draw his path to the EXIT.

[**▶ Play now**](https://exentis-tech.github.io/mazecoffee/) · [Report a bug](https://github.com/exentis-tech/mazecoffee/issues) · [License: MIT](LICENSE)

</div>

<p align="center">
  <img src="docs/screenshots/home.png" width="19%" alt="Home screen">
  <img src="docs/screenshots/gameplay.png" width="19%" alt="Gameplay">
  <img src="docs/screenshots/draw-path.png" width="19%" alt="Drawing the escape path">
  <img src="docs/screenshots/win.png" width="19%" alt="Level complete">
  <img src="docs/screenshots/shop.png" width="19%" alt="Shop">
</p>

---

## How to play

1. **Find the customer who wants to leave.** He has a little house bubble and keeps telling you why he has to go ("I left the stove on!").
2. **Slide the other customers.** Each chair only moves along its arrows (◀ ▶ or ▲ ▼). Drag them to open a gap.
3. **Draw the way out.** Once the route is clear he starts hopping. Drag from him to the glowing **EXIT** door and he walks your path.
4. **Beat par.** Every level has a par: the fewest moves possible. Match it for ★★★.

Tables, plants and pets never move. Sleeping customers won't budge unless you bribe them with a donut 🍩.

## Features

- **Endless levels.** Puzzles are generated on the fly and get harder as you go. Every level is checked by a solver, so it's always solvable and par is the true optimum.
- **Illustrated characters with personality.** They blink, sip coffee and type on laptops. When you move them they look shocked, then grumble ("I was writing a novel!"). Your hero gets angrier and finally starts steaming the more moves you waste.
- **Rush Hour.** Every 5th level has a countdown timer and pays double coins.
- **Boosters:** 💡 hint (best next move), 🍩 donut bribe (removes any customer), ☕ magic espresso (skip a level), plus unlimited undo.
- **Shop:** 9 heroes (Karim, Lina, Business Bob, Grandpa Hédi, Gym Bro, Yasmine, Robo-Barista, Astronaut, Dino Onesie) and 5 floor themes (Classic wood, Paris bistro, Matcha garden, Sidi Bou Said, Neon night).
- **Rewards:** daily gift with a 7-day streak, hot-streak bonus for consecutive perfect levels, and a star chest every 15 stars.
- **Juice:** dust puffs, a board shake when you bump something, coins flying to the counter, confetti, star slams, haptics on Android, and a lo-fi soundtrack made live in the browser.
- **Installable and offline.** It's a PWA: add it to your home screen and it plays like an app, even without internet.

## Install on Android

1. Open **https://exentis-tech.github.io/mazecoffee/** in Chrome.
2. Tap **⋮ → Add to Home screen** (or **Install app**).
3. Launch Café Escape from your home screen. It opens full screen.

Progress (coins, stars, unlocks) is saved on the device in the browser's local storage.

## Run it locally

There's no build step and there are no dependencies. The whole game is one HTML file.

```bash
git clone https://github.com/exentis-tech/mazecoffee.git
cd mazecoffee
python3 -m http.server 8080      # or: npx serve .
# open http://localhost:8080
```

Opening `index.html` directly also works. The service worker (offline mode) only runs over `https` or `localhost`.

## How it works

| Piece | What it does |
|---|---|
| **Level generator** | Seeded random layout (door, hero, tables, plants, pets, sleepers, sliding customers), then hill-climbing mutations to push the minimum solution towards the target difficulty for that level number. |
| **Solver** | Breadth-first search over customer positions; a move is one slide of any length. The goal test is a flood fill from the hero to the door. It gives par and powers the 💡 hint. |
| **Web Worker** | The next two levels are prepared in the background so they start instantly. Generated levels are cached in `localStorage`. |
| **Art** | All characters, tables, pets and plants are inline SVG built from parameters (skin, hair style, beard, glasses, clothes, held item, mood). Facial expressions are swapped with CSS `data-mood`. |
| **Audio** | Sound effects and the lo-fi loop (pad chords, bass, kick, snare, hats) are synthesised with the Web Audio API. There are no audio files. |

### Project structure

```
index.html              the entire game (HTML + CSS + JS)
manifest.webmanifest    PWA manifest (name, colours, icons)
sw.js                   service worker for offline play
icons/                  app icons (SVG + PNG, maskable)
docs/screenshots/       images used in this README
.github/workflows/      GitHub Pages deployment
```

## Deploying your own copy

This repo deploys itself to **GitHub Pages** with the included workflow:

1. In the repository, go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push to `main`. The game goes live at `https://<user>.github.io/<repo>/`.

Any static host works too (Cloudflare Pages, Netlify, Vercel): just serve the repository root.

## Wrapping it as a native Android app

To publish on the Play Store, wrap the web app with [Capacitor](https://capacitorjs.com/) or generate a Trusted Web Activity with [Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap) / [PWABuilder](https://www.pwabuilder.com/). Pull requests that add this are welcome.

## Contributing

Ideas, bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
Some good first contributions: new customer dialogue lines, new hero outfits, new floor themes, translations (Arabic and French would be great), and level-generator tuning.

## Credits

- Game design, code and art: **[Exentis](https://github.com/exentis-tech)**
- Fonts: [Lilita One](https://fonts.google.com/specimen/Lilita+One) and [Fredoka](https://fonts.google.com/specimen/Fredoka), both under the SIL Open Font License, loaded from Google Fonts

## License

[MIT](LICENSE). Free to play, fork, learn from and remix.

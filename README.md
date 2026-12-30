# Soft Cap Games

Logo and intro of Soft Cap Games. This repository holds the originals, every game has its own copy, so that it keeps working offline and without anything from outside.

![Logo](logo/logo-light.png)

## Logo

All files are in `logo/`, as SVG and PNG. "Light" and "dark" mean the background they are made for.

| File | For |
|---|---|
| `logo-light`, `logo-dark` | Mascot with the name: website, trailers, README |
| `logo-sticker` | Mascot with the name on a cream area: directly on the graphics of a game and on medium tones, where the other two are hard to read |
| `icon-light`, `icon-dark` | Mascot alone, transparent background |
| `avatar` | Profile picture on itch.io, Steam and so on, also fits a round crop |
| `favicon.svg`, `favicon-32.png` | Website, simplified so that it stays readable when small |
| `apple-touch-icon.png` | Website, for the home screen |

| Colour | Value |
|---|---|
| Red, accent | `#f0563f` |
| Yellow, background of the avatar | `#ffc83d` |
| Dark blue, cap and lettering | `#1d2440` |
| Cream, lettering on dark | `#f4f1ea` |
| Night blue, background of the intro | `#161b30` |
| Dark blond, beard | `#b98645` |
| Blue, button on the cap | `#4aa8ff` |
| Green, button on the cap | `#4cc46a` |

The buttons on the cap are arranged as on common controllers: yellow at the top, red on the right, green at the bottom, blue on the left.

The lettering is based on the font [Fredoka](https://fonts.google.com/specimen/Fredoka) (SIL Open Font License) and converted to outlines.

## Intro

`intro/softcap-splash.js` plays the animated logo for about three seconds. [Watch it in the browser](https://enr-beck.github.io/soft-cap-brand/intro/demo.html), or open `intro/demo.html` from a copy of this repository. It needs no other files.

- It runs once per session and tab, not after every reload.
- A click, tap, key or controller button skips it, without reaching the game.
- The game loads behind it. With reduced motion, the logo stands still.
- It stays away if the browser is controlled (`navigator.webdriver`), so that tests and scripts for screenshots get to the game directly.

### Adding it to a game

1. Copy the file unchanged to where the build leaves it as it is, for example `public/`.
2. Load it as the first thing in `<body>`, as a classic script and not as a module. Otherwise the game flashes up before it. With Vite, `vite-ignore` avoids a warning:

   ```html
   <script vite-ignore src="./softcap-splash.js"></script>
   ```

3. If the game reads controllers, it must not do so while `softCapSplash.active` is true.
4. Whatever would lie on top (`showModal()`) or should only begin afterwards waits for `softCapSplash.done`:

   ```js
   softCapSplash.done.then(showWelcome);
   ```

### Prompt for Claude

To be used in a session with the repository of the game:

```text
Add the intro of Soft Cap Games to this game. The original and the instructions are in
https://github.com/enr-beck/soft-cap-brand, see "Adding it to a game" in the README.

- Read the rules of this repository first (CLAUDE.md, README) and follow them, also for the branch name,
  the changelog and the language of comments.
- Copy intro/softcap-splash.js without changing its behaviour, and load it before anything of the game is visible.
- Check what happens at the start: dialogs that open by themselves, controllers, sound, timers and saved games
  that continue right away. Nothing of it may lie on top of the intro or react to the input that skips it.
- Make sure that the file is part of the offline copy, if the game has a service worker.
- Add a test: the intro appears, ends by itself, does not come back after a reload, and a key or click that
  skips it does not reach the game. The test has to set navigator.webdriver to false for this.
- Look at it in the browser, on desktop and phone size, and run all tests.
- Then open a pull request.
```

### Changing it

Change the original here first, look at it in `intro/demo.html`, then copy it to the games. These have it:

| Game | File |
|---|---|
| [cubicle-survivors](https://github.com/enr-beck/cubicle-survivors) | `public/softcap-splash.js` |
| [not-next-to-kevin](https://github.com/enr-beck/not-next-to-kevin) | `public/softcap-splash.js` |
| [ministry-of-everything](https://github.com/enr-beck/ministry-of-everything) | `public/softcap-splash.js` |
| [parzelle-17](https://github.com/enr-beck/parzelle-17) | `src/js/splash.js`, as part of the bundle and with German comments |
| [forge-table](https://github.com/enr-beck/forge-table) | `apps/web/public/softcap-splash.js` |

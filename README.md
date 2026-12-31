# Soft Cap Games

Logo and intro of Soft Cap Games. This repository holds the originals, every game has its own copy, so that it keeps working offline and without anything from outside.

![All variants of the logo, each on a background it is made for](logo/overview.png)

## Logo

All files are in `logo/`, as SVG and PNG. [See all variants in the browser](https://enr-beck.github.io/soft-cap-brand/logo/demo.html) and try them on any background colour, or open `logo/demo.html` from a copy of this repository.

| File | For |
|---|---|
| `logo-light` | Mascot with the name, on plain and very light backgrounds: website, README |
| `logo-dark` | The same on plain and dark backgrounds: website, trailers |
| `logo-sticker` | The same on a cream area, for everything else: graphics of a game, bright colours, medium tones |
| `icon-light` | Mascot alone, transparent background, for small places on plain and very light backgrounds |
| `icon-dark` | The same with a cream outline, for small places on any other background |
| `avatar` | Profile picture on itch.io, Steam and so on, also fits a round crop |
| `favicon.svg`, `favicon-32.png` | Website, simplified so that it stays readable when small |
| `apple-touch-icon.png` | Website, for the home screen |

The red "Games" decides: where it does not stand out from the background, take the sticker. On white, the sticker looks like a grey patch, so `logo-light` is better there.

### Showing the logo in a game

1. Pick the variant for the place where it will stand, see the table below.
2. Copy the SVG unchanged into the game, so that it also works offline.
3. Show it at least 170 pixels wide, with "Soft Cap Games" as alternative text. Where there is less room, take the mascot alone.
4. If players can choose colours or a dark mode, look at all of them. Either the variant changes with them, or the sticker stays for all.

All games show the logo on their start screen. After a change to a logo, copy it to these places too:

| Game | Files | Variant |
|---|---|---|
| [cubicle-survivors](https://github.com/enr-beck/cubicle-survivors) | `public/logo/` | `logo-sticker` on the desk of large windows, `logo-light` on the clipboard of phones and small ones |
| [parzelle-17](https://github.com/enr-beck/parzelle-17) | `public/logo/` | `logo-sticker` |
| [ministry-of-everything](https://github.com/enr-beck/ministry-of-everything) | `public/logo/` | `logo-sticker` for all colours |
| [not-next-to-kevin](https://github.com/enr-beck/not-next-to-kevin) | `src/logo/` | dark: `logo-dark`, light: `logo-light`, but `logo-sticker` for the light styles classic, collage and clay |
| [quadrant-reign](https://github.com/enr-beck/quadrant-reign) | `apps/web/src/assets/` | `logo-light` for the light themes, `logo-dark` for the dark ones |
| [forge-table](https://github.com/enr-beck/forge-table) | `apps/web/public/softcap-logo.svg` | `logo-dark` |

cubicle-survivors and parzelle-17 hide it where the start screen has no room for it.

### Colours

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

### Changing the logo

After a change to a logo, look at `logo/demo.html` and renew `logo/overview.png`: it is a screenshot of the section "Which one when" there.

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

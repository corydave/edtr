# SCRNCSTR changelog

Newest first. The short form of each entry also lives in the `CHANGELOG`
table inside `index.html` (shown in Help > Changelog), so the tab still works
offline and opened straight off a disk. A new release goes in both.

Releases before 1.18.0 went out without notes. Rather than guess at them, this
file starts at 1.18.0; `README.md` describes how everything works as of 1.17.0.

## 1.25.2 - 2026-12-09 - Your work isn't saved

- Closing the tab while recording: the browser still asks first (only it can), and if you stay, a box of the family's own offers to stop and save the recording.
- Why not a box straight away: browsers allow only their own plain "Leave site?" question while a tab is closing - no web page can show its own then. So the family's box comes the moment you choose to stay.
- How: the shared SUITE block (pasted in again from `_edtr-suite`) has `suiteUnsaved()` (the box) and `suiteGuardUnsaved()` (the browser's question, then the box), and a crash backup now knows `unsaved()`.

## 1.25.1 - 2026-12-09 - The splash comes first

- **The splash screen comes first.** Before, the start screen (New, Open, Paste...) showed for a moment, then the splash covered it. Now nothing of the app shows until the splash is up; the app stays hidden behind it and appears when you close it. Opening a file straight into the app skips the splash and shows the app at once, as before.
- How: `data-suite-splash` on the `<html>` tag hides the page until the splash is up, and the shared SUITE block (pasted in again from `_edtr-suite`) adds `suiteReveal()`, which closing the splash calls. A safety net shows the app anyway after 1.5 seconds if no splash appears, so it can never stay blank.

## 1.25.0 - 2026-12-03 - Frame rate

- Frame rate: pick 15, 24, 30 or 60 frames per second under Video on the setup screen. It applies to the screen capture, the webcam and the combined file, shows in the Video section's summary, and is remembered with your other settings. 30 is still the default, so nothing changes unless you change it.
- The rate is a ceiling, not a promise: a still screen sends fewer frames, and a webcam that cannot do the rate picks its nearest one rather than failing. The camera's existing track is asked to switch rate rather than being re-opened, which avoids the macOS black-frame bug.
- Confetti, fireworks and hearts were tuned per frame at 30 fps; their movement is now scaled by `fxStep()` so they keep the same speed at any frame rate (identical to before at 30).

## 1.24.3 - 2026-10-30 - A painted splash

- A new splash screen, the family look IMGEDTR started: no white box, just splashes of paint in this app's colour around three panels - a dark card with the icon, the name and the version; big buttons to begin (their small print is now each button's tooltip); and the family of apps underneath. The screenshot across the top made way.
- The shared SUITE block was pasted in again from `_edtr-suite`: `suiteSplashPaint()` gives every splash the painted look (pass `look: 'classic'` for the old one), `suiteMix()` mixes the shades, and a button's detail is its tooltip.

## 1.24.2 - 2026-10-22 - Two new apps in the family

- Two new apps in the family: TELEDTR, a teleprompter, and WHTBRDR, a whiteboard. Both are in the splash screen's row of apps and in Help > More apps.
- The shared SUITE block was pasted in again from `_edtr-suite`: TELEDTR and WHTBRDR in `SUITE_APPS` (TELEDTR with `ink`, the drawing colour for a light tile), their icons in `SUITE_MARKS`, and a 6 + 6 splash grid (4 + 4 + 4 on a phone).

## 1.24.1 - 2026-10-16 - Ready for EDTR Studio

- Ready for EDTR Studio (edtrapps.com/create/), one window with every app: inside the Studio, links to the other apps open them right there, Ctrl+Shift+1 to 9 switch apps (Ctrl+Shift+0 goes to the rail), and the splash leaves out its "More apps" row. On its own, nothing changes.
- The offline copy now only clears its own old caches, so it can share one website with the other apps without wiping theirs.
- The shared SUITE block gained its "EDTR STUDIO" section (`suiteInStudio()`).

## 1.24.0 - 2026-10-16 - Saved pages

- **Save page** (book-plus icon, key `n`): the drawing, plus a snapshot of the screen behind it (no webcam, logo, timer or effects; the blank board if Blank screen is on), is kept as a page, then the screen is cleared. The clear is an ordinary undoable change, so Ctrl+Z puts the drawing back on screen; the page stays saved.
- **Page strip** under the Draw row, shown once there is a page: click a thumbnail to put its drawing back on screen (undoable); Delete asks for a second click within three seconds, since deleting cannot be undone.
- **Downloads:** one PDF (a page each, 11 in wide, JPEG at 0.92) or a ZIP of PNGs (`page-01.png`...), with or without the screen. "Drawing only" is see-through in the PNGs and on white in the PDF. Both files are written by small built-in writers (`buildPdf`, `buildZip`), no library, so they work offline. Saved to the output folder if you chose one, otherwise downloaded.
- **At the end of a take** a drawing still on screen is saved as a page rather than cleared (this replaces 1.23.0's clear-on-stop), and the Done screen shows the page count and the same downloads.
- **Memory only:** pages live in `state.pages` until the tab closes; nothing goes to localStorage, IndexedDB or the network. Each page's full-size screen canvas is turned into a PNG and released, so a 1080p page costs ~1-2 MB rather than ~8 MB.

## 1.23.0 - 2026-10-16 - Draw on the screen

- **A new Draw row** (Combined mode, composited in - the same place as the other overlay controls, because the ink is drawn into the canvas being recorded): stop drawing, an eraser for whole lines, an eraser that rubs out only what you drag over, Clear, Undo and Redo, five pens and four highlighters.
- **Your colours:** right-click a swatch (long-press on a touch screen), or select it and press the pipette, to set it to any colour. The nine colours are remembered in `localStorage` with the other settings (`ink.pens`, `ink.hls`), and each one is checked to be a plain `#rrggbb` before it is used. Lines already drawn keep their colour.
- **Layering:** over the screen and the spotlight, under your face, the logo and the timer - and over Blank screen, so Blank doubles as a whiteboard.
- **Keys:** `p` pen (again for the next colour), `i` highlighter (same), `e` rub-out eraser, `Shift+E` whole-line eraser, `x` clear, `Esc` stop drawing, `Ctrl+Z` undo, `Ctrl+R` redo. Also `Cmd+Z`, `Cmd+Shift+Z`, `Ctrl+Shift+Z` and `Ctrl+Y`. On the arrange and recording screens `Ctrl+R` no longer reloads the page; `Cmd+R` on a Mac is left alone.
- Drawing works while paused too: the compositor stays stopped, but each change draws one frame so the preview keeps up.
- The drawing is cleared when a recording stops (undoable), so one take's scribbles never open the next.

## 1.22.2 - 2026-10-12 - Made for fingers

- On a phone or tablet a finger catches the bubble's resize grip from about 22 px away (the suite's touch standard).
- The shared SUITE block was pasted in again (new: the touch standard, `SUITE_TOUCH` and `suiteNumberPop()`).

## 1.22.1 - 2026-10-11 - The source, front and center

- **About starts with a "View the source on GitHub" button** (github.com/corydave/edtr), with a line on why: free and open source (MIT license), runs in your browser, keeps your files on your device, needs no sign-in, works offline.
- The shared SUITE block was pasted in again from `_edtr-suite` (new: `suiteSourceBox()`, drawn by `renderSuiteCredits()`).

## 1.22.0 - 2026-10-10 - A new splash

- **A picture of SCRNCSTR in use across the top of the splash** - the same picture as on edtrapps.com, built into the app (as a data: URI), so it shows offline too. With it, the small icon beside the name goes, since the picture already shows it.
- **Every way to begin is a card with a picture:** a folder opening for Open (the icon everybody knows), and pictures of their own for the rest.
- **"Pick up where you left off" is smaller and quieter:** a slim row under the cards rather than the big first button. It still only appears when the last session ended without saving, and the app's main way to begin keeps the focus.
- **Links to edtrapps.com and GitHub** under the credits (on the splash and in About): "All the apps at edtrapps.com - Free and open source on GitHub (MIT license)".
- The splash is a little wider (760px) with the picture; on a phone the cards stack in one column. The shared SUITE block was pasted in again from `_edtr-suite`.

## 1.21.0 - 2026-10-10 - A tour of the features

- **Features, a new first tab in Help:** an animated tour of five of SCRNCSTR's favorite features - Place your webcam anywhere, Choose how you record, Live effects while recording, Circle, rounded or square and Your recordings, ready - each with a small looping drawing, a title and a sentence or two. Previous and Next, the dots, or the Left and Right arrow keys move between them; the animation has a pause button, and it starts paused when the device asks for less motion.
- **? or F1 and the Help button now open Help on Features.** Keyboard shortcuts is one tab over.
- **The splash has a "See what SCRNCSTR can do" card** that opens the same tour over the splash.
- The shared SUITE block was pasted in again from `_edtr-suite` (new: `renderSuiteFeatures`, `suiteFeaturesOpen`, `suiteFeaturesCard` and their styles). The drawings are inline SVG with SVG's own animation tags, so they work offline and straight off a disk.

## 1.20.4 - 2026-10-07 - DSKEDTR joins the family

- **DSKEDTR joins the family.** More apps and the splash's row of apps now include DSKEDTR (dskedtr.app), the new desktop publishing app: newsletters, flyers and booklets, with text that flows between boxes, with its own icon. The shared SUITE block was pasted in again from `_edtr-suite/suite-block.js`.
- The splash's row now fits nine apps: the eight others on one line on a computer, and 4 + 4 on a phone (shared styles pasted in again from `_edtr-suite/suite-block.css`).

## 1.20.3 - 2026-10-03 - Links to the other apps

- Names of the other apps in Help (in the changelog, About and the guides) are now links that open that app. Each link opens in a new tab; this app's own name stays plain. Shared SUITE block: new `suiteLinkApps()` (called from `renderSuiteApps()`, so no app wiring needed).

## 1.20.2 - 2026-09-29 - 3DEDTR joins the family

- **3DEDTR joins the family.** More apps and the splash's row of apps now include 3DEDTR (3dedtr.app), the new 3D modeling app with shape merging, ready for 3D printing, with its own icon. The shared SUITE block was pasted in again from `_edtr-suite/suite-block.js`.
- The splash's row now fits eight apps: the seven others on one line on a computer, and 4 + 3 on a phone (shared styles pasted in again from `_edtr-suite/suite-block.css`).

## 1.20.1 - 2026-09-28 - VCTREDTR joins the family

- **VCTREDTR joins the family.** More apps and the splash's row of apps now include VCTREDTR (vctredtr.app), the new vector drawing app with PowerPoint-style shape merging, with its own icon. The shared SUITE block was pasted in again from `_edtr-suite/suite-block.js`.
- The row of apps on the splash is now an even grid (shared styles pasted in again from `_edtr-suite/suite-block.css`), so the six others fit on one line on a computer, and 3 + 3 on a phone.

## 1.20.0 - 2026-09-26

- **Installing:** the top-bar Install button now runs on the shared `SuiteInstall`, so it and the splash's new **Install app** share the browser's one-time install prompt. On iPhone and iPad the splash explains Share, then Add to Home Screen; in Safari on a Mac, File, then Add to Dock.
- **Check for updates on the splash.** The foot of the splash shows the version and asks the server whether a newer one is out; when there is, **Update now** loads it. The question goes through the service worker (`sw.js` now answers a `suite-check-update` message), which fetches `index.html` with `cache: 'no-store'` and reads its `APP_VERSION`. Nothing else is sent.
- Dave Ghidiu's name in the credits now links to his website, daveghidiu.com.
- Shared SUITE block moves to v4 (`SuiteInstall`, `SuiteUpdate`, the author link).

## 1.19.1 - 2026-09-26

- More apps and the splash now show each app's real icon, instead of a simple drawing on a coloured square. The icons live in the shared block as `SUITE_MARKS` (data: URIs, so they work offline).

## 1.19.0 - 2026-09-25

- **Splash screen** at start-up, with the rest of the family underneath. One button (Set up a recording): SCRNCSTR has no file to open and nothing to back up, since recordings stream straight to disk.
- **Credits** in About: made by Dave Ghidiu with Claude, provided by FLX AI Hub and Finger Lakes Community College.
- **Its own colour: teal** (`#00565d`, 8.4:1 with white), in place of blue. The icon, wordmark and main buttons follow it; dark mode uses a light teal (`#7fd8de`). The icons and the manifest's theme colour are redrawn.
- **Fixed:** in dark mode, buttons filled with the accent colour had white text at 2.9:1. They now use dark text on the light fill (11:1).

## 1.18.0 - 2026-09-24 - Family alignment

- **One help panel** with four tabs - Keyboard shortcuts, About, Changelog,
  More apps - replacing the separate shortcuts and About dialogs. Same tabs,
  same order, as every app in the family.
- **Help button moved** to the right-hand end of the header, where it sits in
  every other app. The keyboard icon beside the wordmark is gone; the one in
  the recording bar stays and opens the Keyboard shortcuts tab. `F1` opens the
  panel as well as `?`.
- **Theme button** (new): light or dark by hand. It starts out following the
  system and remembers a choice in `localStorage` under `scrncstr.theme`,
  kept apart from the other settings so a missing or odd value just means
  "follow the system".
- **More apps tab** (new): the rest of the family - TXTEDTR, PDFEDTR, IMGEDTR,
  SNDEDTR, VIDEDTR, SCRNCSTR - from the shared SUITE block, which is pasted
  identically into every app and needs no network. The logo opens it directly.

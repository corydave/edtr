# PDFEDTR changelog

Newest first. The short form of each entry also lives in the `CHANGELOG`
table inside `index.html` (shown in Help > Changelog), so the tab still works
offline and opened straight off a disk. A new release goes in both.

The version lives in one place - `APP_VERSION` in `index-online.html` - which
fills in the badge beside the wordmark and the help panel.

**Two editions (since 1.13, the same as VCTREDTR):** edit `index-online.html`
(the source; it loads pdf.js and pdf-lib from jsDelivr, pinned and locked with
integrity fingerprints), then run `python3 build-offline.py` in this folder to
make `index.html`, the one-file edition that pdfedtr.app serves and that also
runs straight off a disk. Never hand-edit `index.html`. The library files the
build puts inside it live in `vendor/`.

Releases before 1.4 went out without notes. Rather than guess at them, this
file starts at 1.4.

## 1.29 - 2026-12-09 - Your work isn't saved

- Closing the tab with unsaved work: the browser still asks first (only it can), and if you choose to stay, a box of the family's own offers Export and Save project. Closing the tab with unsaved changes now asks at all (it did not before). New, a sample or opening a project asks with the same box.
- Why not a box straight away: browsers allow only their own plain "Leave site?" question while a tab is closing - no web page can show its own then. So the family's box comes the moment you choose to stay.
- How: the shared SUITE block (pasted in again from `_edtr-suite`) has `suiteUnsaved()` (the box) and `suiteGuardUnsaved()` (the browser's question, then the box), and a crash backup now knows `unsaved()`.

## 1.28 - 2026-12-09 - The splash comes first

- **The splash screen comes first.** Before, the start screen (New, Open, Paste...) showed for a moment, then the splash covered it. Now nothing of the app shows until the splash is up; the app stays hidden behind it and appears when you close it. Opening a file straight into the app skips the splash and shows the app at once, as before.
- How: `data-suite-splash` on the `<html>` tag hides the page until the splash is up, and the shared SUITE block (pasted in again from `_edtr-suite`) adds `suiteReveal()`, which closing the splash calls. A safety net shows the app anyway after 1.5 seconds if no splash appears, so it can never stay blank.

## 1.27 - 2026-11-22 - Double-click a tool to keep it on

- Double-click (or double-tap) a tool and it stays on for as many as you like - a little padlock shows in the corner of its button, and its tooltip says "(locked - Esc to stop)". Works for Text, Red X, Checkmark, Shapes, Form fields, Highlight, Sticky note, Today's date, Cursor, Spotlight, Magnifier and Redact.
- From the keyboard: press a tool's letter twice quickly (T, S, D, C, M), or Shift+its letter, or Enter/Space twice on a focused tool button. In the Shapes, Form field and Highlight menus, Shift+click an item (or Enter twice from the rail button) to pick it and keep it on. Double-clicking Shapes, Form field or Highlight keeps the one shown on the button (the last one used).
- Esc, Select, or any other tool ends the lock and goes back to Select. One more click on the locked tool also unlocks it and goes back to Select.
- One click still uses a tool once and goes back to Select, the same as before - nothing changes for single clicks. Settings > Keep tool after placing still works as it did; the lock is just for now and is not remembered.
- Left out on purpose: Select, Picture (opens a file chooser), Signature (opens a panel) and Step number (already always stays on).
- The same "double-click to lock" rule is coming to every app in the family. Code: `lockTool()`, `unlockTool()`, `syncToolLock()` and a capture-phase click watcher on the rail, next to `setActiveTool()`.

## 1.26 - 2026-11-20 - Samples to practise on

- Samples: three ready-made PDFs to practise on - a field trip permission form to fill in and sign, a three-page course syllabus (with two pages out of order, to fix) and a certificate of completion to type a name on, sign and stamp. Find them on the start screen (the new Samples button) and in Help > Features (Open a sample).
- PDFEDTR makes each sample itself, in code, with pdf-lib (`buildPermissionFormSample()`, `buildSyllabusSample()`, `buildCertificateSample()`), then opens it through `loadPdf()` like any other file, named "<sample> (sample).pdf". Nothing is downloaded, so they work offline and straight off a disk. The chooser is the shared `suiteSamplesOpen()`.
- Opening a sample over a PDF with changes asks first, the same as New PDF.

## 1.25 - 2026-10-30 - A painted splash

- A new splash screen, the family look IMGEDTR started: no white box, just splashes of paint in this app's colour around three panels - a dark card with the icon, the name and the version; big buttons to begin (their small print is now each button's tooltip); and the family of apps underneath. The screenshot across the top made way.
- The shared SUITE block was pasted in again from `_edtr-suite`: `suiteSplashPaint()` gives every splash the painted look (pass `look: 'classic'` for the old one), `suiteMix()` mixes the shades, and a button's detail is its tooltip.

## 1.24 - 2026-10-22 - Two new apps in the family

- Two new apps in the family: TELEDTR, a teleprompter, and WHTBRDR, a whiteboard. Both are in the splash screen's row of apps and in Help > More apps. ANIMEDTR joins the list too, the apps are in A to Z order, and the splash row marks the app you are in with "You are here".
- The shared SUITE block was pasted in again from `_edtr-suite`: TELEDTR and WHTBRDR in `SUITE_APPS` (TELEDTR with `ink`, the drawing colour for a light tile), their icons in `SUITE_MARKS`, and a 6 + 6 splash grid (4 + 4 + 4 on a phone).

## 1.23 - 2026-10-16 - Ready for EDTR Studio

- Ready for EDTR Studio (edtrapps.com/create/), one window with every app: inside the Studio, links to the other apps open them right there, Ctrl+Shift+1 to 9 switch apps (Ctrl+Shift+0 goes to the rail), and the splash leaves out its "More apps" row. On its own, nothing changes.
- The offline copy now only clears its own old caches, so it can share one website with the other apps without wiping theirs.
- The shared SUITE block gained its "EDTR STUDIO" section (`suiteInStudio()`).

## 1.22 - 2026-10-12 - Made for fingers

- Number fields on a phone or tablet open a slider, not the keyboard: tap one and a small panel opens beside it with its name and value, a slider across a sensible range, and - and + buttons (hold to keep going). Tap the lit field again, or the keyboard button, to type an exact number. A slide is one step to undo. With a mouse, nothing changes. (X, Y, W and H run across the page, and move the item as you slide.)
- The resize corner and the turn knob follow the suite's touch standard: 15 px with softly rounded corners, caught from about 22 px away, and the knob 48 px above the box.
- The shared SUITE block was pasted in again (new: the touch standard, `SUITE_TOUCH` and `suiteNumberPop()`).

## 1.21 - 2026-10-11 - The source, front and center

- **About starts with a "View the source on GitHub" button** (github.com/corydave/edtr), with a line on why: free and open source (MIT license), runs in your browser, keeps your files on your device, needs no sign-in, works offline.
- The shared SUITE block was pasted in again from `_edtr-suite` (new: `suiteSourceBox()`, drawn by `renderSuiteCredits()`).

## 1.20 - 2026-10-11 - The Step number tool stays on

- **Step numbers, one click after another.** The Step number tool (N) now stays on after each click, so you can click 1, 2, 3 and on in a row, whatever Settings says. Press Esc, or pick Select or another tool, when you are done; the hint under the toolbar says so. Enter (a step in the middle of the page) keeps it on too.
- The other tools still follow Settings, Keep tool after placing, whose note now mentions that step numbers always stay ready.

## 1.19 - 2026-10-11 - A fresh tour and splash picture, spotlight fixes

- **Features tour refreshed** (Help > Features, and the splash's "See what
  PDFEDTR can do" card): seven cards - Sign a PDF, Turn any PDF into a form,
  Mark it up, Spotlight and step numbers, Redact for real, Rearrange / turn /
  merge pages, and Save it, keep editing. Four new animations; the signature,
  form and pages animations are kept, with updated words. All are fixed SVG in
  `APP_FEATURES`, checked in light and dark mode.
- **New splash picture** (`APP_HERO`, 1120 x 630 WebP, about 32 KB): the 1.19
  interface filling in a made-up workshop sign-up form - ticked checkboxes, a
  picked radio button, a sticky note, a highlight, a signature and a date, with
  the Inspector open. No real people or data.
- **Spotlight spots start as circles** (Dave's call: a circle stretches into an
  oval easily, the reverse is hard). The default spot is a 150 pt circle; the
  Inspector's Spot list is Circle, Oval, Rounded rectangle; a circle stays round
  when resized and when drawn (it takes the longer side of the box you drag, kept
  centred); the shape last picked is used for the next spot.
- **Fixed: a second spotlight didn't show until it was moved or resized.** The
  page's dim layer is drawn by its first spot, which now repaints as soon as
  another spot is placed.
- **"Add a spot"** places the new spot beside the selected one (or below it when
  there's no room), not 10 pt away.

## 1.18 - 2026-10-11 - Project files, radio buttons, a better spotlight

- **Project files (.pdfedtr).** Save project (a new top-bar button beside Open,
  in the More menu on phones, or Ctrl+Shift+S) downloads a `.pdfedtr` file:
  plain JSON holding the PDF (as base64) plus everything placed on it, the page
  order and each page's turn - the same idea as IMGEDTR's `.imgedtr`. Open it
  with Open (or drop it on the drop zone, or the splash's Open card) and
  everything is editable again. Opening a project is treated like opening a
  file from a stranger: only known kinds of object and known settings are kept
  (anything else is dropped), numbers must be numbers, colours must be `#rrggbb`,
  pictures must be plain PNG / JPEG / WebP data, page numbers must exist, and
  the PDF must really be a PDF. A bad file is refused before anything on screen
  changes. Saving warns when there are redactions: a project keeps the original
  PDF, so share downloads, not projects. The crash backup now saves the same
  session and is restored through the same checks.
- **Radio buttons.** Radio groups in a PDF are brought in as radio-button
  objects (one per button, sharing the group name), so they can be picked on
  the page (arrow keys work too), moved and resized, and they are written back
  on redacted pages instead of being lost. The form-field menu has a new Radio
  button; the Inspector shows the group name (renaming it renames the whole
  group), "This choice" (the value saved in the PDF), Add another choice, and
  Clear the pick. Duplicating or pasting a radio button adds another choice to
  its group; duplicated pages get a group of their own. The Fill Existing
  Fields tool and panel are gone - radio buttons were the last thing in it.
- **Spotlight at parity with IMGEDTR.** Several spots per page now share one dim
  layer, so they no longer dim each other (each spot is still its own object).
  New Blur and Soft edge settings. Dim, dim colour, blur and soft edge are shared
  by every spot on the page; shape, corners and ring belong to each spot. In the
  PDF a crisp spotlight is still vector shapes; a blurred or soft one (or one
  whose spots overlap) becomes a 150 dpi picture made by the same routine as the
  screen, with any redaction boxes painted in first so a blur can never show
  what a redaction hides. The Inspector says plainly that blur is not redaction.
- **"Are you sure?" dialog** matching IMGEDTR's, used before New PDF and before
  opening a project over unsaved work (replaces the browser's `confirm()`).

## 1.17 - 2026-10-11 - New PDF, right-click menus, the Inspector at parity

The last of five releases bringing PDFEDTR up to IMGEDTR, plus Dave's
additions.

- **New PDF from scratch.** A "New PDF" card on the splash, a New button at the
  start of the top bar, and the filmstrip's + before any PDF is open all bring
  up a small dialog: page size (Letter, Legal, Tabloid, A4, A5), Portrait or
  Landscape, and how many pages (1 to 100). pdf-lib builds the blank PDF and it
  opens the normal way, so everything works on it - text, shapes, form fields
  for a fillable form. The choice of size is remembered. Before a PDF is open,
  the filmstrip's Insert a PDF button opens one. Starting a new PDF over work
  you have not downloaded asks first.
- **Right-click menus.** On anything placed: Duplicate, Copy, Cut, Paste, Bring
  to front, Send to back, Delete. On an empty spot of the page: Paste here, and
  Text, Sticky note, Today's date, Step number, Red X or Checkmark right where
  you clicked. Press and hold with a finger (iPhones never send right-clicks),
  or Shift+F10 / the Menu key on a selected element. Arrow keys, Enter and
  Escape work inside, and focus goes back where it was.
- **The Inspector, at parity with IMGEDTR.** Headings in IMGEDTR's 12px bold
  uppercase (they were 10px monospace), "Shape properties"-style titles, 13px
  labels, 30px controls. An action bar like IMGEDTR's layer actions:
  Duplicate, Bring to front, Bring forward, Send backward, Send to back, Delete.
  A Name and X / Y / W / H in points for everything. Text, sticky notes,
  highlights, pictures and form fields now use labelled rows with swatches
  (text gets alignment buttons; alt text gets a proper box). The old
  "name and settings" second panel is gone - its name box is in the main one.
- **Arrange** (bring forward / send back) changes what sits on top on a page.
  Step numbers follow the order steps were placed, so arranging never
  renumbers them. Ctrl+D duplicates.
- **Pixelate redaction**, as in IMGEDTR: the area becomes blocks of its own
  average colours (block size 6 to 30 pt), on screen, in magnifiers and in the
  flattened page. Solid stays the default; the Inspector notes that pixelation
  can sometimes be partly undone when the blocks are small.
- **What survives redaction.** Text boxes, notes, checkboxes and dropdowns
  PDFEDTR knows about are written back as real fields on top of the flattened
  page (checked: a redacted page with a checkbox and a dropdown downloads with
  both still working). Links, radio buttons, other kinds of fields and comments
  on that page stop working; the Inspector now says so when the page has any.
- Fixed: picking an item in the phone's More menu with a mouse (a narrow
  desktop window) closed the menu before the item could act.
- Tooltips: the delete handle, colour swatches and the picture turn handle now
  use the shared tooltips.

## 1.16 - 2026-10-11 - Teacher tools, real redaction, scrolling pages

The fourth of five releases bringing PDFEDTR up to IMGEDTR.

- **Teacher tools, the same as IMGEDTR's,** in a new group on the tool rail:
  - **Step numbers** (N): circles that count up by themselves across the whole
    PDF (page by page, then in the order placed) and renumber when one is
    deleted. Numbering 1, 2, 3 / A, B, C / a, b, c / i, ii, iii (one style for
    all of them), colour, number colour and a white ring. A click centres one
    on the spot.
  - **Cursor stamps** (C): IMGEDTR's 13 vector cursors (arrow, link hand, open
    and closed hand, I-beam, move, four resize arrows, crosshair, not allowed,
    click burst). The tip lands where you click; colour and outline in the
    Inspector.
  - **Spotlight**: dims the page everywhere except one oval or rounded
    rectangle (drag it round the part to keep bright). Dim amount and colour,
    and an optional ring. It dims the page only - your marks stay bright, on
    screen and in the PDF.
  - **Magnifier** (M): click what to magnify (or drag round it) and a round or
    rounded-rectangle callout shows it 1.5x to 6x bigger, joined by a line to a
    dashed ring round the spot. Drag the ring (or tab to it and use the arrow
    keys) to change what is magnified. In the PDF the magnified area is drawn
    afresh at about 288 dpi, not copied from the screen.
- **Redact that really removes.** A box over text in a PDF only hides it; the
  text is still in the file. So on download, every page with a redaction is
  drawn by pdf.js as a 200 dpi picture, the boxes are burned in, and the page
  is replaced by that picture alone: no text, links or hidden layers are left
  on it. The page's form fields are taken out first (the ones PDFEDTR knows are
  written back on top, with everything else you placed). The finished file is
  then read back, and nothing is downloaded if a redacted page has any text
  you did not add yourself. A magnifier never shows what a redaction hides.
  Pages without redactions are untouched. The trade-off (explained the first
  time you pick the tool, and in the Inspector): a redacted page's own text can
  no longer be selected or searched.
- **Scroll from page to page.** Over the filmstrip, the mouse wheel goes to the
  next or previous page (sideways scrolling still slides the strip). Over the
  page, keep scrolling past its bottom edge to go to the next page, or up past
  the top for the previous one (new Settings switch, on by default). Trackpad
  scrolling is added up into proper steps, with a short pause after each page
  turn so one flick doesn't fly through the whole PDF.
- **Keep tool after placing** now covers steps, cursors and redactions too.

## 1.15 - 2026-10-11 - Mobile first, and DSKEDTR's filmstrip

The third of five releases bringing PDFEDTR up to IMGEDTR.

- **DSKEDTR's filmstrip.** Pages along the bottom with their numbers under
  them. On the left: **+** (a blank page after the page showing, the same size
  and the same way up) and **Insert a PDF** (all of its pages, after the page
  showing). The old Add pages button and menu in the top bar are gone (pick
  the last page first to add at the end), and so is the old "select pages"
  mode: picking several pages is now built in.
- **The page pill.** Click or tap a page and a pill opens above it, like
  DSKEDTR's: Move left, Move right, Turn left, Turn right, Duplicate, Copy,
  Cut, Paste (after the page showing), Save as a separate PDF, and Delete. A
  greyed button can't act right now (the first page can't move left, the only
  page can't be deleted). Right-click a page for the same pill.
- **Several pages at once.** Ctrl/Cmd+click adds or takes out a page, Shift+click
  picks a run; picked pages get a tick by their number, and every pill action
  works on all of them (move as a block, turn, duplicate, copy, cut, save,
  delete).
- **Keyboard:** the filmstrip is one Tab stop. Left/Right go between pages
  (Shift extends the pick), Home/End, Enter shows a page, Ctrl+Space picks one,
  Alt+Left/Right moves the picked pages, R / Shift+R turns them, Ctrl+D
  duplicates, Ctrl+C/X/V copies, cuts and pastes pages, Delete deletes them;
  Tab goes on to the pill (arrow keys between its buttons, Escape back).
- **Turning pages.** A page's turn is kept beside the page (`state.pageRots`),
  and the download just tells the PDF to show that page turned (/Rotate), so
  the page's own text, links and form fields are untouched. Things placed on
  it are drawn through a matrix from "the page as it looks" to the page's own
  space, so they land where they show on screen and read upright; form fields
  get a turn of their own for the same reason. Turning a page moves each
  overlay with its spot on the paper and keeps it upright and the same size.
- **Duplicate, copy and paste pages** carry everything on them (form fields
  get new names in the PDF so they don't clash). Copied pages stay in this tab
  and paste into the same PDF.
- **Save as a separate PDF**: just the picked pages, with everything on them,
  named `pages-3.pdf` or `pages-2-5.pdf`.
- **Every page change goes through one routine** (`applyPageLayout`), so the
  pages, their turns and the things on them can never fall out of step. Undo,
  redo and crash backups all include the turns.
- **Mobile first, the same layout as IMGEDTR on a phone:** the page and
  filmstrip on top, the Inspector as a sheet with a grab handle (drag to share
  the screen, tap to open or close, arrow keys from the keyboard; its height is
  remembered in Settings as a share of the screen), and the tool rail along the
  bottom. The top bar keeps Open, Undo, Redo, Fit, Download and the Inspector,
  with a **More** menu for zoom, theme, help, settings and install, so nothing
  scrolls off the edge any more.
- **Touch:** two-finger pinch zooms around your fingers (one finger still
  scrolls), and things on the page can be dragged, resized and turned with a
  finger (they used mouse-only events before). On touch screens the handles
  are bigger and sit just outside the box, so even a small mark can be dragged.
- **Fixed: things placed on an already-turned PDF** (common with scans) were
  written to the wrong spot in the download, and that PDF's own form fields came
  in at the wrong spot on screen. Both now use the page as it looks.
- Only one drawing of the page runs at a time, so turning or zooming quickly
  no longer trips a pdf.js error, and the filmstrip rebuilds without flicker.

## 1.14 - 2026-10-11 - Shapes, and Sign a PDF

The second of five releases bringing PDFEDTR up to IMGEDTR.

- **Sign a PDF on the splash.** A second card beside Open a PDF: pick the PDF
  and the signature panel (draw it or type it) opens as soon as it loads. All
  the Open buttons now go through one `openPdfPicker()`, so a cancelled
  "Sign a PDF" never leaves the next Open going to the signature panel.
- **IMGEDTR's Shapes panel.** The Shape tool opens a panel of 23 shapes in
  three groups - Basic (rectangle, ellipse, triangle, right triangle, diamond,
  pentagon, hexagon, octagon, arrow), Symbols (star, heart, solid check mark,
  solid X, plus, #, no sign, warning sign) and Callouts and awards (speech
  bubble, block arrow, location pin, light bulb, award ribbon, badge). The same
  drawings as IMGEDTR, with their usual colours (the warning sign is yellow,
  the no sign red). Arrow keys move around the panel, Enter picks, Escape
  closes; the Shapes button shows the shape it will draw next.
- **One rectangle.** Rectangle and Rounded Rect are now one shape with a
  **Corners** slider (0 to 72 pt) in the Inspector, the way IMGEDTR does it.
  Oval is now Ellipse.
- **Shift keeps proportions** while drawing or resizing a shape (a square, a
  circle, an even star or hexagon); clicking instead of dragging drops a shape
  at its usual proportions. The red X and checkmark always stay square.
- **The shape Inspector, in rows like IMGEDTR's:** Shape (swap for another,
  keeping the box), Make regular, Outline and Fill colour as IMGEDTR's
  swatches plus "any colour", Thickness in points, Fill on or off, Fill
  opacity, Corners, and Flip across / down.
- **Fixed: shapes missing from the download.** Red Xs, green checkmarks,
  rounded rectangles, the arrow's head and the sticky note's folded corner were
  written below the bottom of the page (pdf-lib's `drawSvgPath` measures y
  downward, and they were given upward measurements), so they never showed in
  the downloaded PDF. Every shape is now drawn by one routine, the same numbers
  on screen and in the PDF, checked by rendering a download in Playwright.
- **Outlines are true points.** The outline thickness used to stretch with the
  shape on screen while the PDF used a fixed width, so they rarely matched. It
  is now set in points and drawn the same on both, sitting just inside the box.
  Shapes saved by 1.13 or earlier are upgraded on open without changing how
  they look in the download.
- Inspector buttons now use the shared tooltips and are named for screen
  readers (B reads as "Bold").

## 1.13 - 2026-10-11 - IMGEDTR's look, zoom and Settings

The first of five releases bringing PDFEDTR up to IMGEDTR.

- **IMGEDTR's top bar.** 52px tall (now the family standard), the bold wordmark
  with the version in a pill, and icon buttons in groups: Open and Add pages,
  Undo and Redo, the four zoom controls, then **Download** in the app's colour.
  Inspector, Theme, Help and the new Settings sit at the right-hand end, in the
  family order. The old "browser-only - no uploads" label is gone from the bar;
  the security rules below now enforce it, and About says so.
- **IMGEDTR's icons.** Every tool in the rail uses the same 24x24 line icons as
  IMGEDTR, in 40px buttons, with the chosen tool filled in plum. The red X and
  green checkmark keep their colours so they are easy to spot.
- **IMGEDTR's greys, and the device's own font.** The panels, workspace and
  text colours match IMGEDTR (quiet labels now pass contrast checks), and the
  app uses the system font, so nothing is fetched from Google Fonts any more.
- **Zoom like IMGEDTR.** Zoom out, the zoom level (press it for 100%), zoom in,
  and fit to the page width. Ctrl/Cmd + scroll and a trackpad pinch zoom around
  the pointer; Ctrl/Cmd with `+` `-` `0` `1` work from the keyboard. The zoom
  select box is gone.
- **Opens at the page width** (at most 150%) by default, so a phone shows the
  whole width of the page instead of a cut-off 150%. Settings can change it.
- **Sharp pages on Retina screens and phones.** The page is drawn at the
  screen's real pixel density (up to 3x, capped at about 16 million pixels so a
  big zoom cannot run a phone out of memory).
- **Settings** (the cog): Theme (Match my device, Light, Dark), Open PDFs at,
  Snap to guides, and Keep tool after placing (red X, checkmark, highlight,
  shape and form field stay armed for the next one). Kept in this browser;
  every value is checked when read back. The old theme choice carries over.
- **Snapping** was already there; it can now be switched off in Settings, and
  holding **Alt** (Option) while dragging moves freely for that one drag.
- **Tooltips** like IMGEDTR's on every rail tool and top-bar button, with the
  shortcut in a key cap: after a short pause on hover, at once on keyboard
  focus, never on touch. Buttons also announce their shortcuts to screen readers.
- **Ctrl+O opens a PDF.** It was listed in the old tooltip but never wired up.
- **Security first.** A Content-Security-Policy: the page cannot send data to
  any server (`connect-src 'self'`), runs no plug-ins or frames, and loads code
  only from itself (plus jsDelivr in the source edition). pdf.js and pdf-lib now
  come from jsDelivr's npm mirror with SRI fingerprints, so a changed file is
  refused; pdf.js runs with `isEvalSupported: false`.
- **The build works again.** `build-offline.py` had hard-coded paths into an old
  Claude session. It now runs from its own folder, reads `index-online.html`,
  checks the `vendor/` files against the fingerprints, and writes `index.html`
  (the folder had already switched to this arrangement; the docs had not).
- The thumbnail page numbers sit on a light strip now (the old dark strip was
  hard to read with the new greys).
- `sw.js`: the library addresses point at jsDelivr; the font hosts are gone.

## 1.12 - 2026-10-10 - A new splash

- **A picture of PDFEDTR in use across the top of the splash** - the same picture as on edtrapps.com, built into the app (as a data: URI), so it shows offline too. With it, the small icon beside the name goes, since the picture already shows it.
- **Every way to begin is a card with a picture:** a folder opening for Open (the icon everybody knows), and pictures of their own for the rest.
- **"Pick up where you left off" is smaller and quieter:** a slim row under the cards rather than the big first button. It still only appears when the last session ended without saving, and the app's main way to begin keeps the focus.
- **Links to edtrapps.com and GitHub** under the credits (on the splash and in About): "All the apps at edtrapps.com - Free and open source on GitHub (MIT license)".
- The splash is a little wider (760px) with the picture; on a phone the cards stack in one column. The shared SUITE block was pasted in again from `_edtr-suite`.

## 1.11 - 2026-10-10 - A tour of the features

- **Features, a new first tab in Help:** an animated tour of five of PDFEDTR's favorite features - Turn any PDF into a form, Clickable checkboxes, Draw your signature, Rearrange and merge pages and Highlight, note and date - each with a small looping drawing, a title and a sentence or two. Previous and Next, the dots, or the Left and Right arrow keys move between them; the animation has a pause button, and it starts paused when the device asks for less motion.
- **? or F1 and the Help button now open Help on Features.** Keyboard shortcuts is one tab over.
- **The splash has a "See what PDFEDTR can do" card** that opens the same tour over the splash.
- The shared SUITE block was pasted in again from `_edtr-suite` (new: `renderSuiteFeatures`, `suiteFeaturesOpen`, `suiteFeaturesCard` and their styles). The drawings are inline SVG with SVG's own animation tags, so they work offline and straight off a disk.

## 1.10 - 2026-10-07 - DSKEDTR joins the family

- **DSKEDTR joins the family.** More apps and the splash's row of apps now include DSKEDTR (dskedtr.app), the new desktop publishing app: newsletters, flyers and booklets, with text that flows between boxes, with its own icon. The shared SUITE block was pasted in again from `_edtr-suite/suite-block.js`.
- The splash's row now fits nine apps: the eight others on one line on a computer, and 4 + 4 on a phone (shared styles pasted in again from `_edtr-suite/suite-block.css`).

## 1.9 - 2026-10-03 - Links to the other apps

- Names of the other apps in Help (in the changelog, About and the guides) are now links that open that app. Each link opens in a new tab; this app's own name stays plain. Shared SUITE block: new `suiteLinkApps()` (called from `renderSuiteApps()`, so no app wiring needed).

## 1.8 - 2026-09-29 - 3DEDTR joins the family

- **3DEDTR joins the family.** More apps and the splash's row of apps now include 3DEDTR (3dedtr.app), the new 3D modeling app with shape merging, ready for 3D printing, with its own icon. The shared SUITE block was pasted in again from `_edtr-suite/suite-block.js`.
- The splash's row now fits eight apps: the seven others on one line on a computer, and 4 + 3 on a phone (shared styles pasted in again from `_edtr-suite/suite-block.css`).

## 1.7 - 2026-09-28 - VCTREDTR joins the family

- **VCTREDTR joins the family.** More apps and the splash's row of apps now include VCTREDTR (vctredtr.app), the new vector drawing app with PowerPoint-style shape merging, with its own icon. The shared SUITE block was pasted in again from `_edtr-suite/suite-block.js`.
- The row of apps on the splash is now an even grid (shared styles pasted in again from `_edtr-suite/suite-block.css`), so the six others fit on one line on a computer, and 3 + 3 on a phone.

## 1.6 - 2026-09-26 - Installable, offline, updates

- **Install PDFEDTR as an app.** An Install button appears in the top bar, and **Install app** on the splash, whenever the browser can install it (Chrome, Edge and friends, desktop and Android). On iPhone and iPad the splash explains Share, then Add to Home Screen; in Safari on a Mac, File, then Add to Dock.
- **A real manifest and a service worker.** The manifest used to be a data: URI inside the page, which browsers do not treat as installable - that is why PDFEDTR was the one app with no Install. `build-icons.py` now writes `manifest.webmanifest`, `icon-192.png`, `icon-512.png` and `icon-maskable-512.png` beside `index.html` (upload them with it), and runs from its own folder. The new `sw.js` keeps the app, PDF.js and pdf-lib, so the installed app opens with no network. The page itself is network-first, so uploading a new `index.html` is still the whole deploy.
- **Check for updates on the splash.** The foot of the splash shows the version and asks the server whether a newer one is out; when there is, **Update now** loads it. The question goes through the service worker (`sw.js` now answers a `suite-check-update` message), which fetches `index.html` with `cache: 'no-store'` and reads its `APP_VERSION`. Nothing else is sent.
- Dave Ghidiu's name in the credits now links to his website, daveghidiu.com.
- Shared SUITE block moves to v4 (`SuiteInstall`, `SuiteUpdate`, the author link).

## 1.5.1 - 2026-09-26

- More apps and the splash now show each app's real icon, instead of a simple drawing on a coloured square. The icons live in the shared block as `SUITE_MARKS` (data: URIs, so they work offline).

## 1.5 - 2026-09-25 - New layout, splash, crash backups

- **Layout matching IMGEDTR.** The toolbar is now a tool rail down the left; Open, undo/redo, zoom, Add pages and Download sit in the top bar; the page thumbnails are a filmstrip under the page; and a new **Inspector** on the right holds the selected element's settings (they used to float beside it) and the radio-button fields (they used to float too). The Inspector button shows or hides it; on a phone it is a drawer, and the tools run along the bottom. The app now fits a phone screen.
- **Filmstrip keys:** Left/Right move between pages, Alt+Left/Right moves a page. **Tool rail:** Up/Down move between tools.
- **Splash screen** at start-up (Open a PDF), with the rest of the family underneath. Skipped when a PDF is opened straight into the app.
- **Crash backups.** The PDF (with any added pages) and everything placed on it are kept in this browser while you work. Downloading clears it, so a backup is only offered after a crash or a closed tab - on the splash, and as a backup icon in the top bar.
- **Credits** in About: made by Dave Ghidiu with Claude, provided by FLX AI Hub and Finger Lakes Community College.
- **Em dashes:** the tooltips and messages set from code still had them (1.4 only caught the ones in the HTML). Now hyphens.
- **Its own colour: plum** (`#8a1c5c`, 8.8:1 with white), in place of amber. The icon, wordmark, Download button and highlights follow it; dark mode uses a light plum (`#f4b3d8`) with dark text on it. `icon.svg` and `build-icons.py` (theme colour) are updated and the icon block regenerated.

## 1.4 - 2026-09-25 - Family alignment

- **Help panel** (new): the ? button beside the theme toggle, or press `?` or
  `F1`. Four tabs - Keyboard shortcuts, About, Changelog, More apps - the same
  four, in the same order, as every app in the family. App shortcuts stand
  down while it is open, so arrows move between tabs instead of nudging the
  selection or changing page behind it.
- **More apps** lists the rest of the family (TXTEDTR, PDFEDTR, IMGEDTR,
  SNDEDTR, VIDEDTR, SCRNCSTR) with this app marked "You are here". It is the
  shared SUITE block, pasted identically into every app, so it needs no
  network. Clicking the logo opens it directly.
- **Theme button** uses the family's sun and moon icons, and its name now says
  where it will take you ("Switch to dark mode"). It also sets `data-theme` on
  `<html>` alongside the existing `dark` class, which is what the shared More
  apps styles read.
- **Tooltips** use hyphens instead of em dashes ("Select - Esc", "Undo -
  Ctrl+Z" and four more), and so do three screen-reader labels.
- **Version** comes from a single `APP_VERSION` constant.
- **Renamed** `pdf.html` to `index.html`, matching the other apps, so the
  server serves it at the folder's address. `build-offline.py` and
  `build-icons.py` now read `index.html`. The offline build is still
  `pdf-offline.html`.
- **`icon.svg`** had picked up an 8 KB content-credentials (C2PA) metadata
  block again on the way down from a chat; stripped back to the clean 648-byte
  file. The HTML embeds its own icons, so the app was never affected.

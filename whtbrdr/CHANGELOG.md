# WHTBRDR - changelog

## 0.9.2 - 2026-12-09 - Your work isn't saved

- Closing the tab with unsaved work: the browser still asks first (only it can), and if you choose to stay, a box of the family's own offers Export and Save project. New, Open and a sample over unsaved changes ask with the same box (Save the board goes ahead once it is saved).
- Why not a box straight away: browsers allow only their own plain "Leave site?" question while a tab is closing - no web page can show its own then. So the family's box comes the moment you choose to stay.
- How: the shared SUITE block (pasted in again from `_edtr-suite`) has `suiteUnsaved()` (the box) and `suiteGuardUnsaved()` (the browser's question, then the box), and a crash backup now knows `unsaved()`.

## 0.9.1 - 2026-12-09 - The splash comes first

- **The splash screen comes first.** Before, the start screen (New, Open, Paste...) showed for a moment, then the splash covered it. Now nothing of the app shows until the splash is up; the app stays hidden behind it and appears when you close it. Opening a file straight into the app skips the splash and shows the app at once, as before.
- How: `data-suite-splash` on the `<html>` tag hides the page until the splash is up, and the shared SUITE block (pasted in again from `_edtr-suite`) adds `suiteReveal()`, which closing the splash calls. A safety net shows the app anyway after 1.5 seconds if no splash appears, so it can never stay blank.

## 0.9.0 - 2026-11-22 - Double-click a tool to lock it

- **Shape tools now go back to the pointer after one shape; double-click a tool to keep it.** The arrow, line, rectangle, ellipse, text, sticky note, stamp and step number tools are now "one-shot" (the suite's shared lock-tool spec, the Publisher and PowerPoint way): make one, and Select comes back with the new one picked. Before, they stayed on (the old "Stay in this tool" default).
- **Locking:** double-click (or double-tap) a tool's rail button, press Enter or Space twice on it, press its key twice within 400 ms (A, L, R, O, T, G, N), or Shift and its key, and the tool stays on for as many uses as you like. Its button stays pressed and gets a small padlock badge in the app's rose; its name and tooltip say "(locked - Esc to stop)", the status bar adds "(locked)", and screen readers hear "Rectangle locked. Press Esc to go back to the pointer."
- **Unlocking:** Escape (after its usual steps: dropping a stroke, putting back a move, letting go of what is picked) unlocks and goes back to Select. Picking another tool ends the lock. One more click on the locked tool unlocks it and goes back to Select.
- N twice quickly locks the Step tool instead of dropping a second step. J still drops a sticky note in the middle (it starts typing at once, so J can't be pressed twice): double-click the Sticky note button to lock it.
- The pen, highlighter, eraser and Select stay on as before; double-clicking them does nothing extra. Present mode's tools are unchanged.
- The Inspector's "Stay in this tool" box made way for a hint about the double-click (`settings.stayInTool` is still read from old settings but no longer used). A lock is never saved.
- All in the app's own code (section 9: `pickTool`, `lockTool`, `unlockTool`, `backAfterOneUse`, `showLock`). The shared WHTBRDR BAR and SUITE blocks are unchanged, so the extension and SCRNCSTR are untouched.

## 0.8.1 - 2026-10-30 - A painted splash

- A new splash screen, the family look IMGEDTR started: no white box, just splashes of paint in this app's colour around three panels - a dark card with the icon, the name and the version; big buttons to begin (their small print is now each button's tooltip); and the family of apps underneath. The screenshot across the top made way.
- The shared SUITE block was pasted in again from `_edtr-suite`: `suiteSplashPaint()` gives every splash the painted look (pass `look: 'classic'` for the old one), `suiteMix()` mixes the shades, and a button's detail is its tooltip.

## 0.8.0 - 2026-10-28 - A handle for the rail, and Show clicks

- **The tool rail has a handle** (the shared bar's new section F, the same as the WHTBRDR Chrome extension's and SCRNCSTR's): the **grip** floats the rail anywhere over the app (drag it, or arrow keys on the grip, Shift for bigger steps); **Fold** folds it down to its handle; **Float / Dock** moves it between its column and floating; **Tuck away** folds it by itself a moment after the pointer leaves it, or as soon as a mark starts on the board, and opens it when the pointer or keyboard focus comes back. A folded or floating rail gives its column to the board (`.app:has(...)`), and where it sits is kept in the settings (`settings.rail`, checked by `dockPrefs`). On a phone the rail stays as it was, along the bottom, with no handle (there is no room on its row), even if it was folded or floating on a bigger screen.
- **Present mode's floating bar** has the same handle (`settings.presentDock`): float it anywhere, fold it, dock it back at the bottom.
- **Show clicks** (the ripple button in the status bar, and on Present mode's bar): a ripple where each click lands, for screen recordings and shares (the shared bar's new section G). The shared rule: a click that starts a mark on the board doesn't ripple; every other click does, buttons included. Drawn on one see-through canvas over the window (`.ripple-layer`), never in the way of the mouse; kept in the settings (`settings.ripples`). With "reduce motion" on, a ripple fades without growing.
- **The shared bar is version 2**, pasted in from `_edtr-suite/whtbrdr-bar.js` / `.css`: the handle (`wbDock`), click ripples (`WB_RIPPLE`, `wbRippleAdd`, `wbRippleDraw`), canvas drawing for the extension and SCRNCSTR (section H; the app keeps drawing in SVG), and new icons. It now has three homes: this app, the extension, and SCRNCSTR (its drawing bar since 1.25.0).
- WHTBRDR's color is settled: deep rose `#9f1239` (Dave, 2026-10-22). The extension took it too.

## 0.7.2 - 2026-10-23 - A first page the size of the screen

- **A fresh board fills the screen:** its first page is the display's own shape and size ("Fit the screen": a 1440 x 900 laptop gives a 1080 x 675 pt page, 15 x 9.375 in), instead of a portrait Letter or A4 page. It fills the board with a slim margin, and Present (F5) fills the screen edge to edge.
- **It stays put:** the size is worked out once, as WHTBRDR opens, and is then a size like any other. Resizing the window or opening the Inspector never reshapes what is drawn, and a saved board keeps its size wherever it is opened (on another computer it shows as a custom size).
- **Fit the screen** is the first choice in the New dialog and in the Inspector's page sizes, so it can be picked again later. Picking another size, or opening a PDF or a picture, works as before (a PDF still takes the place of a board that is one blank page).
- A phone held upright gets an upright page (phone testing is still on hold).

## 0.7.1 - 2026-10-22 - Two new apps in the family

- TELEDTR and WHTBRDR are now listed in every app's splash screen and Help > More apps, and the splash row marks the app you are in with "You are here".
- The shared SUITE block was pasted in again from `_edtr-suite`: TELEDTR and WHTBRDR in `SUITE_APPS` (TELEDTR with `ink`, the drawing colour for a light tile), their icons in `SUITE_MARKS`, and a 6 + 6 splash grid (4 + 4 + 4 on a phone).

## 0.7.0 - 2026-10-21 - The Accessibility tab

- **The Accessibility tab** (beside the Inspector; the panel now has two tabs) and a **top-bar button** with the number of problems (DSKEDTR's and ANIMEDTR's pattern; the tab shows the count too). The checker looks at the whole board a moment after every change and lists what it finds, worst first, each with **Go to it** (it goes to the page, picks the marks, and puts the cursor where the fix is: the Description field, or the background picture's):
  - **Fix:** pen strokes and pictures with no description (one row per page), and a background picture with none.
  - **Check:** words with too little contrast against what is under them (4.5:1, or 3:1 at 14 pt and up: WHTBRDR's letters are bold, so that is WCAG's "large text"), read from the page itself (over a PDF page or a background picture, the page is drawn small without its marks and the colors under the words are measured); a sticky note's words against its paper; a step's number against its disc; words under 12 pt (sticky notes: under their usual 11 pt); marks hard to see against the page (under 3:1, WCAG's rule for graphics); marks that run off the page.
  - **Tip:** marks out in the staging area (never exported or read); a page with 8 or more things to read still in the automatic order; PDF pages with no words a screen reader can read (a scan, perhaps), one row per PDF.
- **Reading order** (in the Accessibility tab, under the checker): the order screen readers hear a page's marks in, Tab steps through them on the board, and exported PDFs read them. Automatic (top to bottom, then left to right) until changed: pick one in the list (it is picked on the board too), then **Move up** / **Move down**, **Alt+Up** / **Alt+Down**, or drag it; **Make it automatic** goes back. A group with a description of its own is one entry. **Number them on the page** draws the order on the board (on screen only). Saved with the board (`page.readOrder`), kept by undo, and carried over when a page is duplicated; marks added later go at the end. The list ends with what isn't read (decorative, hidden, or off the page).
- **See it as others do:** a preview of the board as seen with red, green or blue color blindness, with no color, or blurred (DSKEDTR's filters), with a "Preview: ..." bar and Stop preview. On screen only, never in exports; starting Present stops it.
- **A background picture can be described** (Inspector, Background picture: Description, and Decorative). Screen readers hear it with the page, and exported PDFs use it (a decorative one is skipped). A picture made the background keeps its description.
- **How well a color shows up:** a pen's settings show its contrast on a white page and on a dark one; a highlighter's show how dark black words stay under it.
- **The Features tour** is the spec's five: Mark up any PDF, **Step numbers across pages** (new), A graph in one tap, Present and keep drawing, and **Described for everyone** (new). Pens and highlighters, and Zoom where you point, made way.
- **Samples:** a busy page's reading order is set (sticky notes last), so each sample is clean in the checker, tips included.
- **Fixed:** marks out in the staging area, off the page, were still in an exported PDF's reading order (as Figures with nothing drawn); they are left out now, as they are from the page.

## 0.5.2 - 2026-10-21 - Editable PDFs, tags, the descriptions check, samples

- **Marks kept editable** (the Export dialog's new Marks choice, for a PDF): each mark becomes a real PDF annotation that Acrobat, Preview and other PDF apps can move, change or delete. Pen strokes are Ink, a straight highlight is a Highlight (a freehand one is Ink), lines and arrows are Line (an arrow with a closed head), a rectangle is Square (Polygon when turned), an ellipse is Circle, texts and sticky notes are FreeText (with their words; a note keeps its paper color), and pictures, stamps and step numbers are Stamp. Each carries WHTBRDR's own drawing of it as its appearance, so it looks exactly as on the board (checked: poppler draws the editable and the drawn-in PDFs pixel for pixel the same), and its description in `/Contents` (a text's or note's own words). If another app redraws one after changing it, it uses that app's own look (a FreeText in Helvetica, for instance). **Drawn in** is the 0.5.1 PDF. Editable is the first choice for a board that came from a PDF, drawn in otherwise.
- **Tagged PDFs, both kinds:** a structure tree in reading order, the way DSKEDTR writes one. A PDF page's own words are a Div (the page placed whole, so readers find its text inside); each mark is a Figure with its description (or, kept editable, an Annot pointing at its annotation); a group with a description of its own is one element; a text or sticky note drawn in is a P, its own words read as words; the background picture and the coordinate grid ("Coordinate grid: x from -13 to 13, y from -10 to 10, each square 1") are Figures; the page's color, ruled lines, dots and decorative marks are Artifacts. A locked PDF's page, exported as a picture, is a Figure described with its words. The pages say Tab follows the structure. Checked with pikepdf, poppler's `pdfinfo -struct-text` and `qpdf --check`. Not claimed as PDF/UA: the PDF pages placed inside keep their own (untagged) insides.
- **The descriptions check** (in the Export dialog, for a PDF): "2 pen strokes and 1 picture have no description: screen readers will hear only "Black pen stroke" and the like." A row per page with a **Go to it** button, which closes the dialog, goes to the page, picks the marks and (for one) puts the cursor in the Description field, opening the Inspector's Picked section if it was folded. Pen strokes and pictures count, since a computer can't tell what they show; decorative, hidden and grouped-with-a-description marks don't. It warns and never blocks. (The full checker comes with the Accessibility tab in 0.7.0.)
- **Samples** (the splash's new Samples card, and a button in Help, Getting started): **Graphing a line** (y = 2x - 1 on a coordinate grid, its points, its rise and run, a note on the slope), **Marked-up worksheet** (a one-page PDF about the water cycle, written by WHTBRDR itself, with highlights on its key words, a circled term, typed answers with check and star stamps, arrows on its picture and a note) and **Lesson slides** (four 16:9 slides on planting a bean seed, with step numbers 1 to 5 across them). Made in code (section 8o), nothing downloaded, every mark described (each is clean in the check). A sample opens like a saved board (nothing to save yet), goes through the same checks as a file, asks first if the board on screen has changes not saved, and Save names it after the sample.
- **Fixed:** after **New board**, Save (Ctrl+S) wrote the new board over the file that was open, without asking. A new board now has no file until it is saved (Undo still brings the old board back).
- The help panel's Getting started has a Samples section, its Sharing section describes the two kinds of PDF and the check, and "What is coming" names PowerPoint export and the Accessibility tab.

## 0.5.1 - 2026-10-21 - Export: PDF and pictures

- **Export** (a new solid Export button in the top bar, beside Present, or **Ctrl+Shift+E**) opens a small dialog: the format (PDF, or pictures), which pages (all, this page, or the picked pages), and for pictures their type (PNG, JPEG or WebP) and size (1x, 2x or 3x the page's size on screen at 100%; the dialog says how many pixels). The first choice is PDF, or pictures in the board's own picture type when the board came from pictures.
- **PDF:** a page from a PDF goes out as itself, untouched (its own text, drawings and links, still sharp), turned as on the board; your marks are drawn on top as real PDF drawing (lines, shapes and ink stay sharp at any zoom) and your words stay words you can search and copy (WHTBRDR's two fonts go inside the PDF, only the letters used). Blank pages keep their color, lines, graph paper, grid and background picture. Highlights multiply onto the page, as on the board. The PDF's title is the board's name.
- **Pictures:** one page is one file; several come in a zip, named `page-01.png` and so on. Very big pages are kept within what a browser can draw (the dialog says so).
- **How:** the page is drawn the way the board draws it (the same SVG), then that SVG is walked piece by piece and painted again, onto a canvas for pictures or into PDF drawing commands for a PDF, so the two always agree. Checked by turning exported PDFs back into pictures (poppler) and comparing them with the picture export, including turned pages and PDFs whose pages don't start at 0, 0.
- **Not the same as the board, yet:** a PDF locked with a password can't be copied, so its pages go out as pictures of the page (the toast says which); where two highlights cross, the export darkens a little; sticky notes have no shadow; letters WHTBRDR's fonts don't have (they hold Latin letters) are written in Helvetica where it has them, or else become "?" in a PDF (the toast counts them).
- **pdf-lib 1.17.1 and @pdf-lib/fontkit 1.1.1** join pdf.js: loaded only the first time a PDF is exported, from jsDelivr with SRI fingerprints in the online edition and packed inside the offline one (which grows to about 2.4 MB). Their licenses (MIT) are in `vendor/`.
- **`make-export-fonts.py`** (new): pdf-lib can't put a WOFF2 font into a PDF (the letters come out invisible), so this script makes TrueType copies of the page's two fonts and keeps them in `index-online.html` for export. Run it if the fonts change, then `build-offline.py`.
- Exporting clears the crash backup, as saving does (the suite's rule); the board still shows its unsaved dot until it is saved as a `.whtbrdr`.

## 0.5.0 - 2026-10-21 - Saving, opening boards, crash backups

- **Save** (Ctrl+S, or the new disk button by Open): the whole board as a `.whtbrdr` file. Every page and mark, the PDFs byte for byte, and the pictures go inside. In Chrome and Edge the first save asks where (the computer's own Save dialog) and later saves write back to the same file; other browsers download it each time. **Ctrl+Shift+S** saves a copy as a new file. A never-saved board is named after its first PDF ("worksheet.whtbrdr"), or "whiteboard".
- **The file:** a zip, the same shape as ANIMEDTR's `.animedtr`: `mimetype` first (not squeezed), `project.json` (the board), `docs/1.pdf`..., `pictures/1.png`.... Any zip tool can look inside.
- **Open** (Ctrl+O, the Open button, the splash's Open card, a drop, or "Open with WHTBRDR" once installed: the manifest now has a file handler for `.whtbrdr` and PDF files) brings a board back exactly as it was saved, as a fresh start (undo begins again from there). If the board on screen has changes that aren't saved, it asks first: **Save it first**, **Go ahead**, or **Keep working**.
- **Checked before use:** the zip is read with every position and size checked, each file's CRC compared, no locked entries, no "../" folder tricks, and limits on the number of files and how big they unpack (a zip bomb stops early). `project.json` goes through `cleanProject`, a whitelist that rebuilds every page and mark field by field (numbers range-checked, colors matched against #rrggbb, words capped; a text's size is measured again, not taken from the file). Unknown marks are left out, and the toast says how many. The PDFs open through pdf.js and the pictures are checked and redrawn, as when opened on their own.
- **Crash backups** (the suite's `SuiteBackup`): a few seconds after each change, the board (with its PDFs and pictures) is kept in this browser's IndexedDB. Saving clears it. If the tab closes before a save, the next start shows **Pick up where you left off** on the splash and the backup icon in the top bar (Restore, Discard, Not now). Restored work counts as not saved yet.
- **The tab's title** shows the board's name, with a dot while there are changes not saved, and the browser asks before closing the tab only then (it used to ask whenever anything was drawn).
- **Fixed:** the help panel's Getting started still said "Nothing is saved yet", and its "What is coming" still named highlights and saving as next (it should have been updated in 0.4.2).

## 0.4.3 - 2026-10-21 - A big green check and a 3-2-1 countdown

- **A big green check** (Shift+G, G as in grade; or the bar's Effects menu): a green disc (the check stamp's green, with a white edge so it shows on any page) pops up in the middle of the screen, a white check draws itself on it, a ring spreads and green sparks fly out, and after a second and a half it fades. For "That's right!"
- **A 3-2-1 countdown** (Shift+L, L for SCRNCSTR's film leader; or the Effects menu): SCRNCSTR's cinema countdown over the whole screen (half a second of black, then 3, 2 and 1, each with a sweeping hand, crosshairs, rings, a small punch-in and a little film grain), then the page again. Escape stops it early, before it stops presenting. Screen readers hear "Countdown: three, two, one", then the page's name again.
- **Reduced motion:** the check is shown finished and still, then fades; the countdown keeps its changing numbers (a number changing is not motion) but drops the sweep, the punch-in and the grain.
- **The bar's Celebrate button is now Effects** (same party-popper icon), since the menu holds the countdown as well: Confetti, Fireworks, Hearts, A big green check, then Countdown: 3, 2, 1.
- **From the wings:** fireworks on a light page are now drawn in their own colors, with colored heads (white sparks become slate). Adding light to white, as SCRNCSTR does over a recording, washed them out on a white page. On a dark page they still glow.
- **From the wings:** the help panel's Features tour has "Mark up any PDF" (a highlight sweeping over a PDF's words, and the quote it gets) in place of "Any page, any shape", as the spec's tour planned.

## 0.4.2 - 2026-10-20 - PDF words, celebrations, and copying pages

- **Highlights quote the PDF words under them:** "Yellow highlight on: the mitochondria is the powerhouse", in the layers list, "Picked: ...", and what screen readers hear. A word counts when the highlight covers at least half its letters. The quote is worked out from where the highlight is (never stored), so moving a highlight to other words changes it.
- **Shift snaps a highlight to a line of text:** with the highlighter, hold Shift over a PDF's words and the stroke runs straight along that line, as tall as its letters, from the word it started on to the word under the pointer (either way). Off the text, Shift draws a straight line as before.
- **Screen readers hear a PDF page's words** (the board's description, up to 4,000 characters), as well as what is drawn on it. A page with no text says it may be a scan.
- **How it reads the words:** pdf.js gives text in runs (a few words in one font) with where each starts and how wide it is; WHTBRDR shares each run's width out among its letters. Close enough to tell which words a highlight covers. Text from a PDF is only ever shown as plain text, and capped in length.
- **Celebrate, in Present mode:** SCRNCSTR's confetti, fireworks and hearts (the same colors and physics, scaled to the real time between frames so fast screens don't speed them up), from a Celebrate button on the floating bar (a small menu), or Shift+C, Shift+F and Shift+H (plain F and H were taken: full screen and the highlighter). With the device's reduced-motion setting on, each is shown as a still picture that fades away over a second and a half. Fireworks stay small sparks, staggered, never a flash of the whole screen.
- **The magnifying glass zooms further:** from 2 times (where it starts, and never less, as Dave asked) up to 8. The mouse wheel or a trackpad pinch, + and - (with or without Ctrl, instead of the browser's zoom), or two fingers swiping up or spreading; Ctrl+0 goes back to 2. The glass shows its zoom ("3x") for a moment while it changes. (Two fingers not yet tried on a real phone or tablet: phone testing is on hold.)
- **Copy, cut and paste pages** (from the wings, as in DSKEDTR): Ctrl+C, X and V with the keyboard in the filmstrip, the page pill's new Copy, Cut and Paste, and the right-click menu. Pasted pages (fresh copies, marks and backgrounds and all) go after the page on show and are picked. Cut asks nothing (the pages are on the clipboard, and undo brings them back). The copies stay in this tab, since PDF pages and pictures point at files only this tab holds. A picture on the computer's clipboard, pasted with the keyboard in the filmstrip, becomes a page.
- **Fixed:** the Layers section's count ("4 marks") now follows every change; after drawing on a page it said "0 marks" until the Inspector was drawn again.

## 0.4.1 - 2026-10-20 - The page pill

- **The page pill, from DSKEDTR:** click or tap a page in the filmstrip and a small pill of buttons floats just above it: **Move left, Move right | Present from this page, Open a PDF or pictures after this page, Duplicate | Delete** (in the warning color). The same look as DSKEDTR's: round 34px buttons (42px on a touch screen), 20px icons, thin separators, a soft shadow; it stays centered over the page on show and inside the filmstrip's width.
- **It acts on every picked page** and says so: "Duplicate 3 pages", and the pill itself is named "Pages 2 to 4 picked". A button that can't act right now (the first page can't move left, the only page can't be deleted) is grayed but stays in reach, so the arrow keys don't skip over it.
- **From the keyboard:** coming into the filmstrip opens the pill; Tab from the pages reaches it (one Tab stop); Left, Right, Home and End move along it; Escape closes it and puts the keyboard back on the page (a second Escape then lets go of the extra picked pages, as before). It closes on a click anywhere off the filmstrip, or when the keyboard leaves it, but not while "Delete page 3?" or a file chooser is open.
- **The filmstrip's side** keeps just the + (add a page after this one); its copy, move and delete buttons moved into the pill, as in DSKEDTR. The right-click menu on a page gained **Present from this page** and **Open a PDF or pictures after this page**.
- **"Copy this page" is now "Duplicate this page"** (still Ctrl+Shift+D), DSKEDTR's word, so "copy" stays free for the clipboard if pages get copy and paste later.

## 0.4.0 - 2026-10-20 - Open PDFs and pictures

- **Open** (Ctrl+O, the new folder button in the top bar, or "Open a PDF or pictures" on the splash): every page of a PDF becomes a page of the same size, with the PDF under everything you draw, so it can't be picked, moved or erased by accident. A picture becomes a page the size of the picture (as its background picture, so it can still be faded). New pages go in after the page on show; on a board that is still one blank page, they take its place. One undo step either way.
- **Drop** a PDF on the board or the filmstrip to open it the same way. A picture dropped on the filmstrip becomes a page where it lands; dropped on the board, it is still a picture you can move. Several files at once work too.
- **Sharp at any zoom:** pdf.js paints the whole page (2048 pixels on its long side), and when you zoom in past that, it paints just the part on screen again at your screen's own sharpness, a moment after zooming stops. The filmstrip gets small copies, nearest pages first (200 pages took under 4 seconds in testing).
- **A PDF page in the Inspector:** its file, its page number and size (read only: a PDF page keeps the PDF's size), Turn the page (a quarter at a time; what you drew stays put) and Clear the page. Lines or a grid from Background can go over it. "Make every page this size" leaves PDF pages alone.
- **Password-locked PDFs** ask for the password in a dialog ("That password didn't open..." when it is wrong). It goes straight to pdf.js and is never kept: the field is emptied at once.
- **Office files** (Word, PowerPoint, Excel, Pages, Keynote, Numbers, OpenDocument) open a "Save it as a PDF first" dialog with the steps for that program and for Google's, and a button to open the PDF. It says why: converting it here would mean sending it to a server.
- **Turned away, with a reason:** a damaged PDF, a file that is neither a PDF nor a picture, a PDF over 100 MB. A PDF page bigger than 100 inches is shrunk to fit. The board's 500-page limit applies, and the toast says how many pages were left out.
- **Two editions,** the suite's way, as in PDFEDTR: `index-online.html` is now the source (edit it), and fetches pdf.js 5.7.284 from jsDelivr with SRI fingerprints the first time a PDF is opened. `build-offline.py` makes `index.html`, the edition the site serves, with pdf.js packed inside (gzip, then base64, about 700 KB) from `vendor/`; it checks the files against the same fingerprints first, and the page checks them again before unpacking. The offline edition makes no network call at all.
- **Security:** the CSP adds `blob:` to script-src and worker-src (pdf.js runs from a blob: address the page makes itself, after the fingerprint check; worker-src keeps `'self'` for the service worker). The online edition's connect-src adds `https://cdn.jsdelivr.net`, and the build takes it out again. PDF JavaScript never runs, links in a PDF can't be clicked, and pictures inside a PDF are limited to 60 megapixels.
- The help panel: Ctrl+O in the shortcuts, a Getting started step for opening, the About tab says which edition is running and credits pdf.js. "What is coming" was months out of date (it still listed the filmstrip and Present mode); it now names what is actually next.
- `sw.js` keeps the online edition under its own name, so visiting it never replaces the offline page the installed app opens with.
- `_edtr-suite/paste_whtbrdr_bar.py` now pastes the bar into `index-online.html`; run `build-offline.py` after it.

## 0.3.4 - 2026-10-20 - Step numbers, units, and a gentler Escape

- **Step numbers** (N, or the new Step tool on the rail, below Stamp): numbered discs, as in IMGEDTR, that count on from page to page. N puts one in the middle of the board (picked, so the arrow keys move it); with the tool, a click puts one where you click. Their color is one of the five pen colors in the pill (blue at first), sized S / M / L; they stay round and upright.
- **The numbering:** all the steps make one run, page by page. Delete a step and the gap closes; move or copy a page and everything after renumbers (a copied page with steps 4 to 6 becomes 7 to 9). Any step can **start new numbering**, from any number, in 1 2 3, A B C or a b c; a copied page keeps its restart, so a copied "lesson 2" page still starts at 1.
- **For a picked step:** type its number (it moves to that place among the steps on its page), Earlier and Later, Start new numbering here (with Start at and Style), number color, white ring and size, and a line saying what it continues from ("Continues from step 6 on page 2"). Copies take the next numbers.
- **Descriptions:** each step is "Step 3"; words added in the Description field come after the live number ("Step 3: click Submit"). The filmstrip says which steps each page has ("Page 2: Steps 4 to 7").
- **Units:** inches, centimeters, millimeters or points, one choice at the top of the Page section ("Measure in", also in Position and size) for every measurement: page size, position and size, background spacing, the grid's squares. The first choice follows your browser's language. With centimeters or millimeters, a new board starts on A4, and new backgrounds and grids use 5 mm dots and squares (1 cm for large graph paper).
- **Present mode, Escape:** from any tool it goes back to the Pointer first; with the Pointer, it stops. In Chrome and Edge, Escape no longer drops out of full screen on the way (hold it down to leave full screen). **F**, or the new Full screen button on the bar, goes in and out of full screen while presenting.
- **Fixed:** picking "Custom size" for the page now shows its width and height.

## 0.3.3 - 2026-10-20 - Backgrounds and the coordinate grid

- **Backgrounds** (Inspector, with nothing picked): dots, small lines (college ruled), large lines with a red margin line (wide ruled), and small or large graph paper. Each has its own line color and spacing (in inches or millimeters).
- **The coordinate grid,** for graphing: all four quadrants or the first only, the square's size, what a square is worth (0.5, 2, 10...), a number every so many squares, numbers on the axes and axes with arrows (each can be turned off), and the origin wherever you want it (counted in squares). It sits on top of any background.
- **The background picture:** choose one (checked and redrawn like every picture, so hidden data such as GPS is left out), then fit, fill or center it and fade it from 0 to 90%. A picture already on the page becomes the background with "Make it the background" in its Inspector.
- **On every page:** each of the three has "Put it on every page", and a new page takes the background, grid and picture of the page on show.
- None of them are marks: they can't be picked, moved or erased, so drawing (and erasing) on top never disturbs them. They show in the filmstrip, in Present mode and in its magnifying glass, and screen readers hear them in the page's description ("under it, graph paper, a coordinate grid").
- The help panel's tour has a fifth feature, "A graph in one tap".

## 0.3.2 - 2026-10-20 - Present mode

- **Start:** the Present button in the top bar (from the page on show), F5 (from the first page) or Shift+F5 (from this page). The page fills the screen on black, using the browser's full screen where it is allowed. **Escape** stops, back on the page you ended on (leaving the browser's full screen stops too).
- **Moving:** Right, Down, Space, Page Down or Enter go forward; Left, Up, Page Up or Backspace go back; Home and End jump to the ends. Clicker remotes work (they send Page Up and Page Down). A number and then Enter goes to that page (the number keys still pick colors on the way, and Enter puts the tool back). With the Pointer, a click on the page goes forward, and the mouse wheel moves one page per turn.
- **The floating bar** (bottom center; it fades when the mouse is still, and the mouse arrow hides with it): the Pointer, the five pens, S / M / L, the four highlighters, the eraser, the **laser pointer** (K, a glowing dot with a fading tail in the pen's color), the **spotlight** (S, everything dark but a circle around the mouse), the **magnifying glass** (M; + and - zoom it from 1.5 to 5 times; it redraws the page larger, so it stays sharp), **disappearing ink** (strokes fade after a few seconds and are never kept), undo, the page before and after, and Stop. It is one Tab stop, and the arrow keys move along it.
- **B or W** turns the screen black or white, as in PowerPoint ("." and "," too); any key or a click brings the page back.
- **Ink while presenting is real ink.** When you stop, if anything changed, WHTBRDR asks whether to keep it or take it all away; either way is one undo step.
- **Screen readers** hear each page's number and title ("Page 4 of 12: The water cycle"), and the board lists what is on the page in reading order.
- The help panel's tour has a fourth feature, "Present, and keep drawing", and the keyboard list has the presenting keys.

## 0.3.1 - 2026-10-19 - Install it, and a splash

- **Installable:** Install in the top bar (shown only when the browser allows it) or at the foot of the splash gives WHTBRDR its own window and icon. It opens with no network: `sw.js` keeps the page and the icons (never your boards). With a network, each launch loads the newest version, and the splash checks for updates (Update now when there is one). On iPhone and iPad the splash says how to add it to the Home Screen.
- **The splash** at start-up, the family's: a picture of WHTBRDR in use, then **New board** (the page as it is, ready to draw on), **Pick a page size**, **Draw on a picture**, the "See what WHTBRDR can do" tour, the other apps and the credits. A picture pasted or dropped on the splash closes it and goes onto the page. Escape or the X goes straight to the board.
- **Icons:** `icon.svg` and a full set of PNGs (192, 512, a maskable 512 for phones that crop, Apple's 180, a 32 favicon), drawn by `make-icons.py` from the same numbers. `whtbrdr-thumb.webp` is the hub picture, for when WHTBRDR is listed.
- **Next:** Present mode (0.3.2), pulled forward from milestone 6.

## 0.3.0 - 2026-10-19 - Pages

- **The filmstrip** along the bottom shows every page, numbered, with a small live copy of what is drawn on it. The page on show has a thick outline (and "on show" for screen readers); other picked pages a dashed one and a tick.
- **Add a page:** the + button, Ctrl/Cmd+Enter, or the + that shows between pages under the mouse. A new page takes the size and color of the page on show.
- **Copy pages** (Ctrl/Cmd+Shift+D), marks, groups and descriptions and all; the copies go right after. **Move pages** with the arrow buttons, Alt+Left and Alt+Right, or by dragging. **Delete pages** with the button or Delete; it asks first when they have marks, and undo brings them back. A board keeps at least one page.
- **Pick several pages** with Ctrl/Cmd+click, Shift+click or Shift and the arrow keys, to copy, move or delete them together. Right-click a page for the same choices (Shift+F10 or the Menu key from the keyboard).
- **Getting around:** the filmstrip is one Tab stop (the arrow keys go page to page, Home and End to the ends, Enter back to the board), Page Up and Page Down work from the board, and F6 now stops at the filmstrip too. Undo and redo show the page the change was on.
- **Inspector:** "Make every page this size" and "Make every page this color" when there is more than one page.
- **Phones:** the filmstrip folds behind a Pages button in the top bar (not yet checked on a phone).
- **Fixed:** renaming a row in the layers list could stop after the first letter, when the Inspector happened to be redrawn just then (0.2.4).

## 0.2.4 - 2026-10-19 - Describe it, list it, line it up

- **Descriptions (alt text):** every mark gets a description as it is made: "Red arrow pointing right", "Yellow highlight", "Text: Read page 4", "Sticky note: check this date", "Picture: diagram.png". Text and sticky notes follow their own words. The Inspector's **Description** field (at the top of what is picked) replaces it; the reset button puts the written one back. A whole group can have a description of its own, which copy and paste carry along. The description is the mark's name everywhere: the layers list, "Picked: ...", Tab, the menus.
- **Decorative:** a switch for marks that carry no meaning; screen readers skip them (and exports will, later). Typed descriptions are cleaned to one plain line of at most 250 characters and only ever shown as text.
- **The layers list** (an Inspector section, open it once and it stays open): one row per mark, top first, with a color dot; groups open with Right and close with Left, nested as grouped. Highlights sit in a band of their own at the bottom, as they are drawn under the ink. Up and Down pick, Space adds, F2 (or a double-click) describes, H hides, L locks, Alt+Up and Alt+Down move, Delete removes, Enter types in a text or note. The eye and padlock on each row do the same with the mouse, and rows can be dragged among their neighbors.
- **Hide:** a hidden mark isn't drawn and can't be clicked, boxed, erased or reached by Tab or Ctrl/Cmd+A; the layers list brings it back.
- **Snapping:** moving, resizing, dragging a line's end and drawing a shape snap to the page's edges and middle and to other marks' edges and middles, with a pink guide line. Hold Alt to skip it, or switch it off in the Select tool's settings.
- **Line up** (Inspector): align left edges, centers, right edges, tops, middles or bottoms, to each other or to the page (one mark lines up with the page), and space three or more evenly across or down. A group counts as one.
- **Order:** Bring forward and Send backward now step past a mark of the same kind: a highlight past the next highlight, ink past the next ink (each kind is drawn on its own layer, so a step past the other kind showed no change).

## 0.2.3 - 2026-10-19 - Copy, arrange, group and lock

- **Copy, cut, paste, duplicate** (Ctrl/Cmd+C, X, V, D). Copies stay inside WHTBRDR: the computer's clipboard only gets a short note ("WHTBRDR: 2 rectangles") with a one-off code, and Paste brings the marks back only while that note is still there, so pasting can never read outside text or data into a board. A copied picture from anywhere still pastes in as a picture (0.2.2). Each paste lands a little further down and to the right; copied groups paste as new groups of their own.
- **Order:** bring to front or forward, send backward or to the back (Ctrl/Cmd+] and Ctrl/Cmd+[, with Shift for all the way). Highlights stay under the ink, as always.
- **Groups** (Ctrl/Cmd+G, Ctrl/Cmd+Shift+G): a click on any part picks the whole group, and it moves, resizes, turns, copies and deletes as one. Groups can hold groups. Double-click a group to work inside it (a faint dashed frame shows which group); Escape or a click outside steps back out. Ctrl/Cmd+A and the selection box pick only within the group you are in. Tab treats a group as one stop.
- **Lock** (Ctrl/Cmd+Shift+L): a locked mark ignores clicks, drags, the selection box, Ctrl/Cmd+A and the eraser, so you can draw right over it. Tab and a right-click still reach it (it shows a gray dotted frame with no handles), and the page's menu has "Unlock all on this page".
- **The right-click menu** (also Shift+F10 or the Menu key with the board focused): Cut, Copy, Paste, Duplicate, Delete, the four order moves, Group, Ungroup, Work inside the group, Lock, and Type in it or Its own size where they fit. Arrow keys, Home and End move through it; Escape closes it and puts focus back. A long press on a touch screen stays the selection box.
- **Inspector:** Duplicate, and an Arrange row (Front, Forward, Backward, Back, Group, Ungroup, Lock). Something locked shows only Unlock and Let go.
- The help panel lists the new keys.

## 0.2.2 - 2026-10-19 - Pictures and stamps

- **Pictures:** I (or the Picture button), paste (Ctrl/Cmd+V), or drop files on the board. PNG, JPEG, GIF (its first frame) and WebP, recognized by their first bytes, under 30 MB and 60 megapixels (read from the file's header before it is opened). Every picture is redrawn on the way in, so hidden data such as GPS and camera details is left out, and kept at most 4096 pixels on its long side. They come in no bigger than 60% of the page, picked; "Its own size" puts one back to its size. Pictures are kept apart from the undo list, so undo never copies their bytes.
- **Stamps (G):** PDFEDTR's green check and red X, plus an orange star and a blue question mark. Pick one in the pill (S / M / L size it) and click; Enter puts one in the middle. They stay square; their color can be set for new ones (Inspector, with the tool) or changed on picked ones, and a picked stamp can be switched to another.
- **Eraser:** leaves pictures alone (they have Delete), takes stamps away whole.
- **Phones:** the four shapes fold into one Shapes button (the four sit in the pill while one is in use), separators go, and Picture moves to the top bar, so every tool fits on the rail without scrolling.
- The shared bar learned the fold, a home's own tools on its rail, and their choices in its pill, and no longer shows the browser's blue flash on a tap; the extension took it as 1.3.2 (nothing changes there).

## 0.2.1 - 2026-10-19 - The extension's tools

- **Arrow (A), line (L), rectangle (R), ellipse (O)** on the rail, in the pen colors and S / M / L, drawn like the extension's (Shift: 45 degree steps, squares, circles).
- **Text (T):** click and type, Enter for a new line, Escape or Ctrl/Cmd+Enter to finish. F switches the font: Atkinson Hyperlegible (the default) or Comfortaa, both built into the app from the extension's own files (SIL Open Font License). A pen color, size or font picked while typing restyles the words.
- **Sticky notes:** J drops one in the middle, or pick the tool and click where it goes; it grows to fit its words. The Inspector sets new notes' paper, and a picked note's paper (four colors, or any).
- **One model for everything:** shapes, text and notes pick, move, resize and turn like strokes. One line or arrow gets a handle on each end. Double-click or Enter types in a text or note again. The Inspector shows only what fits what is picked: color, paper, line width, font, letter size, Type in it.
- **Keyboard:** with the board focused, Enter puts a new shape, text or note in the middle, picked.
- **Stay in this tool** (on, the extension's way); off, each new thing is picked and Select comes back.
- **Eraser:** shapes and text go whole; sticky notes stay (they have Delete).

## 0.2.0 - 2026-10-19 - Pick it up, move it, rub it out

- **Select (V):** click picks, Shift+click adds or takes away, dragging on an empty spot draws a selection box (anything it touches; Alt for only what is wholly inside), Ctrl/Cmd+A picks everything on the page, and Ctrl/Cmd+click picks without leaving a pen.
- **Move, resize and turn** with the frame's handles (the suite's finger-sized ones on a touch screen): Shift on a corner keeps the shape, Shift while turning steps by 15 degrees. A stroke made bigger gets thicker with it. A perfectly straight line shows only its two end handles.
- **Touch:** tap picks, drag moves, press and hold an empty spot for a selection box; dragging from an empty spot slides the page.
- **Keyboard:** arrow keys nudge (Shift: 10 points; quick nudges join into one undo step), Delete or Backspace removes, Tab and Shift+Tab step through the page's marks in reading order, and Escape steps back one thing at a time (a stroke being drawn, a move under way, what is picked, then the Select tool).
- **Inspector** for what is picked: color, line width, and X, Y, width, height and turn by number (inches or millimeters, "Keep the shape" on by default). The Inspector button gets a dot when something is picked but the Inspector is hidden.
- **Eraser (E):** whole strokes, or part of a stroke (press E again, or pick it in the Inspector), which cuts a stroke where it rubs. Small, Medium and Large size it; each sweep is one undo step.
- The shared bar gained the eraser's sizes and lets each home word a tool's tip; the extension took it as 1.3.1.

## 0.1.1 - 2026-10-19 - One bar with the extension

- **The annotation bar is shared with the WHTBRDR Chrome extension** (1.3.0): the same tools, colors, sizes, names, icons and keys, from one master in `_edtr-suite/whtbrdr-bar.js` and `.css`, copied into both by `_edtr-suite/paste_whtbrdr_bar.py`. The rail and the pill at the top of the board are built from it.
- **Keys:** 1-5 pick a pen and 6-9 a highlighter, whatever tool is in use; [ and ] change the size; P and H still pick the tool.
- **Sizes:** Small, Medium and Large for every tool (in the pill), as in the extension. The Inspector can still set an exact size for the pen or the highlighter.
- **Colors:** the extension's five pens; yellow, green, pink and now blue highlighters. Colors changed in 0.1.0 start over on these.
- **Highlights:** see-through instead of blended on a dark page color, so they don't vanish; one being drawn no longer looks darker where it crosses another.
- **Fixed:** a Shift straight line could jump back at the end.
- **The SUITE block** is now the master copy, with WHTBRDR in it (still `listed: false`).

## 0.1.0 - 2026-10-19 - The shell and one page

The first version (milestone 1 of the spec), built in a chat: the suite shell, pens and highlighters with stylus pressure and palm rejection, page sizes, zoom and slide, undo for everything, the help panel, dark mode and the phone layout.

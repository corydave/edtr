# DSKEDTR changelog

## 0.49.2 - 2026-12-09 - Your work isn't saved

- Closing the tab with unsaved work: the browser still asks first (only it can), and if you choose to stay, a box of the family's own offers Export and Save project. New, Open project and opening a Publisher file over unsaved work ask with the same box.
- Why not a box straight away: browsers allow only their own plain "Leave site?" question while a tab is closing - no web page can show its own then. So the family's box comes the moment you choose to stay.
- How: the shared SUITE block (pasted in again from `_edtr-suite`) has `suiteUnsaved()` (the box) and `suiteGuardUnsaved()` (the browser's question, then the box), and a crash backup now knows `unsaved()`.

## 0.49.1 - 2026-12-09 - The splash comes first

- **The splash screen comes first.** Before, the start screen (New, Open, Paste...) showed for a moment, then the splash covered it. Now nothing of the app shows until the splash is up; the app stays hidden behind it and appears when you close it. Opening a file straight into the app skips the splash and shows the app at once, as before.
- How: `data-suite-splash` on the `<html>` tag hides the page until the splash is up, and the shared SUITE block (pasted in again from `_edtr-suite`) adds `suiteReveal()`, which closing the splash calls. A safety net shows the app anyway after 1.5 seconds if no splash appears, so it can never stay blank.

## 0.49.0 - 2026-11-22 - Double-click a tool to lock it

- **Double-click a tool to lock it**, the same as the rest of the EDTR suite. One click on Text box, Line, Picture, Table or a shape still makes one thing and goes back to the pointer. Double-click (or double-tap) the tool, press its key twice quickly, or Shift + its key, and it stays on so you can make as many as you like in a row. A small padlock shows on its button. Escape, or clicking the tool again, goes back to the pointer; picking another tool ends the lock.
- **In the Shapes gallery**, double-click a shape (or Shift + click it, or press Enter twice) to lock it. R, O and P work twice too.
- With Text box or Table locked, a click away from the one you are typing in makes the next one there. Escape while typing still just stops typing (and ends the lock).
- Select and Reading order already stay on, so a double-click does nothing extra for them. A lock is never remembered for next time.

## 0.48.1 - 2026-11-17

- **Adding points is easier to find.** While a polygon's points are being changed, a small round + sits halfway along each edge (click or tap it, or anywhere on the edge, for a new point there), the pointer becomes an arrow with a + over an edge and a move pointer over a point, and the floating pill has **Add point** (after the picked point, halfway to the next), beside Delete point and Done.
- On an open polygon, adding a point after the last one (Insert, or Add point) puts it halfway along the last edge instead of saying no.

## 0.48.0 - 2026-11-16

Polygons, sliders, and five fixes.

- **Polygon tool** (P, or Polygon in the Shapes gallery). Click on the page for each corner; a line follows the pointer to show the next edge, and Shift keeps it at 15° steps. Click the first corner again to close the shape, or double-click (or press Enter) to finish it open: its outline stops at the last corner, but it still fills, as if an edge ran back to the first. Backspace takes the last corner away, Escape cancels. On a touch screen the floating pill offers Done, Back and Cancel (it waits at the top of the page area, out of the way of the next corner). From the keyboard, Enter on the page with the Polygon tool makes a triangle, ready to have its points changed.
- **Edit points.** Double-click a polygon, press Enter, or use Edit points (in the pill, or in Look): drag a point to move it, click an edge to add a point there, Delete takes the picked point away. From the keyboard, Tab and Shift+Tab go from point to point, the arrow keys move it (Shift: 10 points), Insert or + adds one halfway to the next; Enter or Escape when done. Look's "Close the outline" opens or closes it later. A turned polygon keeps its turn, and its other points stay exactly where they are.
- **Sliders in the Inspector**, after IMGEDTR: outline width, rounded corners, the drop shadow, text size and kerning, the paragraph styles' size, line and letter spacing, space before and after and indents, the equation size, the text wrap distance, the gap between columns and the space inside table cells. The exact number is still beside each slider, to type or to step with the arrow keys (it is what screen readers use). Positions, sizes and counts keep plain number fields.
- **Lock in the floating pill**, beside Arrange (Unlock was already there for locked things).
- **Fixed: a shape drawn while zoomed in landed much bigger than drawn.** A drag under 9 points counted as a click, which makes a ready-made 1-inch shape; zoomed in to 400%, a 30-pixel drag is only 7 points. The test is now in screen pixels, and a real drag keeps its size (the same for text boxes, tables and picture frames).
- **Fixed: clicking out of a text box sometimes made a new, empty one.** Typing switches to the Text tool, so a click on empty space made a box. Now a click away while typing only stops typing (and picks what was clicked, if anything), and the tool goes back to Select. A box just made and never typed in is taken away again when you click off it, as in PowerPoint (and its step leaves the undo list too).
- **Fixed: some paragraphs wouldn't change alignment.** Paragraphs from a Publisher file, or from a document made elsewhere, can carry an alignment of their own, which the style's alignment buttons didn't touch. Now the buttons change those paragraphs' own alignment, the buttons show what is on the page, and the note in Paragraph says so. (Rotation had nothing to do with it.)
- **Fixed: the sizing arrows on a turned object.** Each handle showed its arrows by name, so the top handle of a box turned 90° showed up-and-down while it pulls sideways. Each now shows the double arrow nearest the way it really pulls.

## 0.47.0 - 2026-11-08

Equations, three ways.

- **The Equation button** on the rail (E) opens a dialog with three tabs that all make the same thing. **Build it**: MathLive's visual editor. Type as on a calculator (/ makes a fraction, ^ a power) or use its keyboard of symbols, which opens by itself on a touch screen. **Type LaTeX**: for people who know it, with buttons for the usual pieces (fraction, root, power, sum, integral, matrix, Greek letters, signs). **Chemistry**: formulas and reactions written the mhchem way (`2H2 + O2 -> 2H2O`), with buttons for arrows, states and charges, and examples to start from. The tab used last opens next time.
- **A preview as you type**, and a plain description of any mistake (a missing brace, a command it doesn't know). Add stays off until it is right.
- **An object of its own**, like a picture: move it, size it from its corners (it always keeps its shape), turn it, wrap text around it, colour it, give it a shadow. The Inspector's Equation section shows its LaTeX, changes it, and sets the size of its letters in points. Double-click it, press Enter, or use the pill's button to change it: it stays where it is, at the size it is.
- **Alt text written for you**: the equation read aloud ("x squared plus half"; for chemistry, "2 H 2 plus O 2 gives 2 H 2 O"). Edit it and it is yours; "Use the automatic words" brings them back.
- **Everywhere it goes**: an equation is drawn as outlines, exactly like a shape, so the page, the PNG and the PDF are crisp at any size and never need the equation tools again. A tagged PDF marks it as a Formula with its alt text; the web page export has real MathML (which screen readers can step through), with the alt text as well.
- **Inside the one-file edition**: MathJax 3.2.2 (Apache licence 2.0; it draws the equations) and MathLive 0.111.1 (MIT; the visual editor, with the KaTeX fonts) are in index.html as text, run only when the equation editor first opens, so DSKEDTR starts no slower. index.html grows from 5.1 MB to 8.6 MB. The online edition fetches them from jsDelivr the first time (fingerprint-checked) and keeps them for offline use.
- **Safe by design**: the LaTeX only ever goes to MathJax, inside the editor, with a fixed list of packages: none that make links, load files, add styles or define commands. What goes in the document is the outline (numbers, checked like any shape when a file opens), the LaTeX as plain text, and three small settings. Older DSKEDTRs open the file and see a plain shape.
- KaTeX was the first idea, but it writes HTML, which can't become part of the page drawing or a PDF. MathJax reads the same LaTeX (and mhchem) and can write pure outlines. The visual editor uses KaTeX's fonts.

## 0.46.3 - 2026-10-30

- A new splash screen, the family look IMGEDTR started: no white box, just splashes of paint in this app's colour around three panels - a dark card with the icon, the name and the version; big buttons to begin (their small print is now each button's tooltip); and the family of apps underneath. The screenshot across the top made way.
- The shared SUITE block was pasted in again from `_edtr-suite`: `suiteSplashPaint()` gives every splash the painted look (pass `look: 'classic'` for the old one), `suiteMix()` mixes the shades, and a button's detail is its tooltip.

## 0.46.2 - 2026-10-22

- Two new apps in the family: TELEDTR, a teleprompter, and WHTBRDR, a whiteboard. Both are in the splash screen's row of apps and in Help > More apps. ANIMEDTR joins the list too, the apps are in A to Z order, and the splash row marks the app you are in with "You are here".
- The shared SUITE block was pasted in again from `_edtr-suite`: TELEDTR and WHTBRDR in `SUITE_APPS` (TELEDTR with `ink`, the drawing colour for a light tile), their icons in `SUITE_MARKS`, and a 6 + 6 splash grid (4 + 4 + 4 on a phone).

## 0.46.1 - 2026-10-16

- Ready for EDTR Studio (edtrapps.com/create/), one window with every app: inside the Studio, links to the other apps open them right there, Ctrl+Shift+1 to 9 switch apps (Ctrl+Shift+0 goes to the rail), and the splash leaves out its "More apps" row. On its own, nothing changes.
- The shared SUITE block gained its "EDTR STUDIO" section (`suiteInStudio()`).

## 0.46.0 - 2026-10-16

- **DSKEDTR is teal.** The icon is now a teal plate (`#37c6d0`) with the two white pages; their text lines are deep teal. The splash picture, the top bar's mark, the app icons (home screen, browser tab, install) and the browser's toolbar colour follow.
- **Teal, readable everywhere.** `#37c6d0` is too light for white text (2.1:1) or for marks on the white page, so buttons, pressed tools, the wordmark, links, and the handles, outlines and link ports drawn on the page use a deep teal of the same hue, `#195d61` (7.6:1 with white, and on white). Soft highlights (text being selected, a drop target, a cell being typed in) use the bright teal. In dark mode, teal text is `#37c6d0` itself (8.4:1 on the panels).
- **The sample newsletter keeps its green.** It is a school's document, not DSKEDTR's colour; the Lakeside colour scheme (and new tables' pale header row, which follows the colour scheme) are unchanged.
- **The other apps** show DSKEDTR's new tile in More apps and on their splash screens, and edtrapps.app and the apps page show the new colour and icon. Only DSKEDTR's entries changed in them.

## 0.45.0 - 2026-10-15

The PDF follows PDF/UA, the standard for accessible PDFs, and says so.

- **The PDF/UA claim, and XMP metadata.** Every PDF now carries an XMP packet (the small piece of XML that checkers read) with its title, language, dates, the program, and `pdfuaid:part 1`: "this file follows PDF/UA-1". The dates in it and in the document information are the same moment.
- **Headings never skip a level.** PDF/UA wants the first heading read to be an H1, and no H2 before an H1. A Subheading read before any Heading (a sidebar first in the reading order, or a page with no Heading) is now tagged H1. The page looks the same.
- **A list inside a list** is tagged inside the words of the item above it (its LBody), not beside them, as PDF/UA asks.
- **Links that were left out of the structure:** a link in a master page's words (a web address in the footer) gets a Link element of its own, described by its words and read at the end of its page; on two or four copies of a page to a sheet, every copy's link joins the first copy's Link element.
- **Letters no font has (an emoji, another alphabet)** are no longer the font's "missing letter" glyph as text (PDF/UA forbids it): they are drawn as the same box, as a shape, with the real letter as its ActualText, so they are still read and found. Fixed on the way: such a letter's ActualText held only half of an emoji.
- Checked with the PDF/UA-1 rules veraPDF uses for structure, marked content, annotations, metadata and fonts (every font embedded, widths matching the font, every letter mapped to Unicode, no missing-letter glyph), across forty test PDFs: the sample, booklets, two and four to a sheet, tables, lists, links, curves, drop caps, masters and placeholders. veraPDF itself couldn't be run here; see the SPEC for how to run it.

## 0.44.0 - 2026-10-15

A touch pass: the things that needed Shift, Ctrl or a mouse now work with a finger.

- **Pick several with a finger.** Press and hold something on the page for half a second to add it to what is picked (or take it out). From then on a tap adds or takes out, as Shift+click does, a drag on a picked one moves them all, and a drag on the empty page adds what the rectangle touches. The quick-action pill shows a pressed **Pick several** button the whole time (tap it to stop, or tap the empty page). The button also works on its own, without a hold. A message at the top of the page says what happened.
- **Just one thing in a group.** On a touch screen, tap a picked group again (a second tap, not a double tap) to pick just the one you tapped, as Ctrl+click does with a mouse.
- **Pick several pages.** Hold a page in the filmstrip to add it to the pick; then taps add or take out pages until the page's pill closes. (On a touch screen pages are moved with the pill's arrows, or by holding and dragging in All pages.)
- **No Shift on a phone, so:** turning something with a finger settles on 15 degree steps when it comes close to one, and a picture's corner handles keep its shape (its side handles still stretch it).
- **Tab stops on the ruler.** While typing, the top ruler shows the paragraph style's tab stops (left, centre and right marks, as word processors draw them) over the column the cursor is in. Drag one along to move it, drag it down off the ruler to remove it, or click or tap the ruler to add one. With a mouse too. Each change is one undo step; the Inspector's Tab stops list is the keyboard way.
- **Fixed: the turn handle could be hidden on a phone.** When a box was too tall for the pill to sit above or below it, the pill went to the top of the page area, right over the turn handle, so a tall box couldn't be turned with a finger. The pill now takes the place that covers the fewest handles and link ports.

## 0.43.2 - 2026-10-12

- The shared SUITE block was pasted in again: the other apps now share DSKEDTR's touch handles and number slider (as `SUITE_TOUCH` and `suiteNumberPop()`). DSKEDTR keeps its own versions of both.

## 0.43.1 - 2026-10-12

- **Touch handles are a little smaller and softly rounded.** On a phone or tablet the resize handles are 15 px (from 18), with gently rounded corners (the crop handles too). How far away a finger can catch one is unchanged (about 22 px), so they are just as easy to grab. With a mouse, nothing changes.

## 0.43.0 - 2026-10-12

- **Number fields on a phone or tablet open a slider, not the keyboard.** Tap a number field in the Inspector (X, Y, Width, Height, Outline width, font size, spacing, shadow, table sizes, guide and tab stop positions) or in Page setup and the Calendar, and a small panel opens just below it (or above, near the bottom of the screen): its name and value, a slider across a sensible range (X runs across the page, Width up to the page width, Outline width 0 to 24 pt, Rotation -180 to 180), and - and + buttons that take one step (hold them to keep going). The field lights up so you can see which one you are changing. For an exact number, tap the lit field again, or the keyboard button, and the keyboard comes up as usual. A slide is one step to undo. Tap anywhere else, or press Escape, to close it. With a mouse, or arriving by a keyboard, fields work as before.
- **A tap on the grey around the page lets go of what is picked**, as a click there already did with a mouse. A drag on the grey still scrolls and keeps what is picked.

## 0.42.2 - 2026-10-12

- **Bigger handles on a touch screen.** The resize handles are drawn twice the size on a phone or tablet, a finger can catch one from about 22 px away (a target about 44 px across), the turn handle sits higher so it never crowds the top handle, and a table's column tabs are bigger too. When a handle and a link port are both within reach, the one nearer the finger wins; on narrow boxes the ports sit a little further out. With a mouse, nothing changes.

## 0.42.1 - 2026-10-11

- **The splash says "A four-page school newsletter"** for Explore the sample. It still said two pages after the sample grew in 0.42.0.

## 0.42.0 - 2026-10-11

- **The sample newsletter has four pages.** Page 3, "Around the School", has a feature story that runs on to page 4 (with its "Continued on page 4" and "Continued from page 3" lines), a bulleted field trip checklist in a tinted sidebar, and a table of after-school clubs. Page 4, the back page, has the end of that story, a boxed book fair notice, a numbered list of ways to help, two short items and the school's contact details in a band. Every page uses Master A, so the footer counts "Page 3 of 4" by itself. Try Two pages side by side, All pages, or ticking Booklet in the View menu.
- **A new Reading order icon:** an open book with an arrow under it ("read in this order"). The old one, three joined dots, looked like Share.

## 0.41.2 - 2026-10-11

- **The top bar is the family's standard 52px tall**, and Inspector headings and labels match IMGEDTR's (headings 12px bold capitals with .08em spacing, labels 13px).
- **About starts with a "View the source on GitHub" button** (github.com/corydave/edtr), with a line on why: free and open source (MIT license), runs in your browser, keeps your files on your device, needs no sign-in, works offline.
- The shared SUITE block was pasted in again from `_edtr-suite` (new: `suiteSourceBox()`, drawn by `renderSuiteCredits()`).

## 0.41.1 - 2026-10-11

- **The staging area has no edge any more.** Before, the grey around the
  page stopped a fixed way out, so a shape dragged further was cut off,
  and the grey past that point only looked like staging area. Now all the
  grey you can see is staging area, and it grows to fit anything you put
  out there (with room to spare), so you can always scroll to it. The page
  stays exactly where it is while it grows or shrinks.

## 0.41.0 - 2026-10-10

- **A picture of DSKEDTR in use across the top of the splash** - the same picture as on edtrapps.com, built into the app (as a data: URI), so it shows offline too. With it, the small icon beside the name goes, since the picture already shows it.
- **Every way to begin is a card with a picture:** a folder opening for Open (the icon everybody knows), and pictures of their own for the rest - three publications fanned out for templates.
- **"Pick up where you left off" is smaller and quieter:** a slim row under the cards rather than the big first button. It still only appears when the last session ended without saving, and the app's main way to begin keeps the focus.
- **Links to edtrapps.com and GitHub** under the credits (on the splash and in About): "All the apps at edtrapps.com - Free and open source on GitHub (MIT license)".
- The splash is a little wider (760px) with the picture; on a phone the cards stack in one column. The shared SUITE block was pasted in again from `_edtr-suite`.

## 0.40.0 - 2026-10-10

- **Features, a new first tab in Help:** an animated tour of five of DSKEDTR's favorite features - Lay out a newsletter, Text that flows between boxes, Master pages and page numbers, Opens Publisher files and Made for every reader - each with a small looping drawing, a title and a sentence or two. Previous and Next, the dots, or the Left and Right arrow keys move between them; the animation has a pause button, and it starts paused when the device asks for less motion.
- **? or F1 and the Help button now open Help on Features.** Keyboard shortcuts is one tab over.
- **The splash has a "See what DSKEDTR can do" card** that opens the same tour over the splash.
- The shared SUITE block was pasted in again from `_edtr-suite` (new: `renderSuiteFeatures`, `suiteFeaturesOpen`, `suiteFeaturesCard` and their styles). The drawings are inline SVG with SVG's own animation tags, so they work offline and straight off a disk.

## 0.39.2 - 2026-10-10

- **Two pages side by side stay still.** Clicking the other page (or
  picking it in the filmstrip) makes it the page you work on without the
  pair jumping across the window, at any zoom.

## 0.39.1 - 2026-10-10

- **Zoom goes up to 800%** (it stopped at 400%).
- **Zooming in and out keeps your place.** Ctrl + and Ctrl - (and the
  zoom buttons) now keep whatever is in the middle of the window in the
  middle, instead of drifting off into the grey around the page.

## 0.39.0 - 2026-10-10

- **Pick several pages in the filmstrip.** Shift+click picks a run of
  pages, Ctrl+click (Cmd+click on a Mac) adds or takes out one. From the
  keyboard: Shift with the arrows stretches the pick, Ctrl with the arrows
  moves without changing it, Space adds or takes out a page, Ctrl+A picks
  them all, Escape goes back to one. Picked pages get a tick. Move left
  and right (or Alt+arrows, or dragging), Master page, Duplicate (Ctrl+D)
  and Delete then work on all of them, as one undo step.
- **Copy, cut and paste pages.** Ctrl+C, Ctrl+X and Ctrl+V in the
  filmstrip, or the new Copy, Cut and Paste buttons in the page's pill.
  Pasted pages go after the picked page, in the same document, another
  one, or another DSKEDTR tab. Their master pages, pictures and fonts come
  along. Text boxes linked across the copied pages stay linked. Other apps
  get the words. The copy never leaves your computer: it is forgotten when
  the tab that copied it closes, or after two hours.
- **Duplicate keeps linked boxes linked** when they are on the same page.
- **Booklets are easier to set up.** Facing pages (page 1 on its own,
  then 2 and 3, 4 and 5 side by side) is now also a box in Document, and
  "Booklet: page 1 on its own" in the View menu, as well as in Page setup.
- Fixed: Undo after deleting a page that held the end of a linked story
  stopped with an error.

## 0.38.1 - 2026-10-10

- **Preview no longer covers the page.** The Preview banner (and the
  master-page banner) now sit in their own strip above the rulers, so
  text right at the top of the page stays visible.
- **Guides live in the Inspector.** With nothing picked, a new **Guides
  and grid** section sits right under Document: Show guides, Show grid,
  Show rulers and Snap boxes, units, grid spacing, adding and listing
  guides, quick guide sets and column guides. The Guides button in the
  top bar just turns guides on and off (Ctrl+;); its little arrow and
  pop-up panel are gone.

## 0.38.0 - 2026-10-10

- **Spell checking.** Words the dictionary doesn't know get a red wavy
  line on the page (never in the PDF, the PNG or Preview). Right-click
  one (or press the menu key) for suggestions, Ignore all, or Add to
  dictionary. **F7** (or Check spelling in Find and replace) goes through
  the whole document one word at a time, from the cursor: Change, Change
  all, Ignore, Ignore all, Add to dictionary. Words you add (names,
  terms) are saved inside the document. The word list (about 124,000
  English words, from SCOWL) is inside DSKEDTR, so it works offline and
  nothing is sent anywhere. Words in capitals (FLCC), with digits (18th)
  and in other alphabets are left alone; documents in other languages
  aren't checked. View, Spelling marks turns the lines off. (It found
  three typos in the Multiple Locus worksheet.)
- **Find and replace.** Ctrl+F (Cmd+F), or the new button beside Undo
  and Redo. It looks through every page, in reading order, then the
  master pages: Enter for the next, Shift+Enter for the one before,
  Match case, Whole words only, Replace, and Replace all (one undo puts
  them all back). It stays open beside the page while you work, and
  Escape puts the cursor on what it found.
- **Small caps.** Ctrl+Shift+K (Cmd+Shift+K), or the new button in
  Characters. The text stays as typed (so it is read, searched and copied
  that way, in the PDF too); the lower-case letters are drawn as smaller
  capitals. Publisher files keep theirs (they came in as capitals before).
- **Screen readers hear list items.** Moving into a list item (with
  the arrows, a click, or Enter making a new one) says "Item 3", or
  "Bulleted item, level 2"; reading a line with the arrows starts with
  its number.
- Project files are now version 22 (small caps, and the document's own
  words).
- The one-file app is about 4.8 MB now (the word list is about a
  quarter of a megabyte of it).

## 0.37.0 - 2026-10-10

- **Bulleted and numbered lists.** The Paragraph section has a List
  row: Bullets, Numbers, and a level out or in. Or press Ctrl+Shift+8
  for bullets and Ctrl+Shift+7 for numbers (Cmd on a Mac), as in Google
  Docs. The bullets and numbers are drawn, not typed, so they renumber
  themselves as you add, delete or move items, and each item's words
  hang neatly after its marker, however many lines it takes.
  - Enter in an item makes the next item; Enter on an empty item ends
    the list. Backspace at the start of an item takes its bullet or
    number away.
  - Tab at the start of an item moves it in a level (Shift+Tab, out),
    up to five levels: bullets go •, ◦, ▪, and numbers 1., a., i.
    Ctrl+] and Ctrl+[ do the same anywhere in the item. (If you have
    just arrived in a text box by pressing Tab, Tab still moves on, so
    the keyboard is never caught.)
  - Style: 1. 1) a. a) A. i. I., bullets or dashes. Numbering carries
    on through the whole text box (and its linked boxes), even past
    paragraphs that aren't in the list; "Number from" starts it again.
  - The PDF tags them as real lists (L, LI, Lbl, LBody), so screen
    readers say "list, 3 items"; the web page export uses ul, ol and
    li.
- **Superscript and subscript.** x² and H₂O: Ctrl+. and Ctrl+, (Cmd on
  a Mac), or the two new buttons in Characters. The letters are drawn
  smaller and raised or lowered; their size stays what it was, so
  turning it off puts them back exactly. In the PDF, the web page (sup
  and sub) and the PNG.
- **Publisher files keep their superscripts and subscripts.** The
  Weekly Review worksheet's x² and the degree signs in (3x + 10)° now
  come across as they were.
- The Inspector's Size field shows the size the words say (it showed a
  smaller one for a missing font's stand-in).
- Project files are now version 21 (they can have lists, superscript
  and subscript).

## 0.36.2 - 2026-10-10

- Fixed: while typing, the cursor was drawn one step behind: after
  typing a letter it showed before that letter (Backspace still deleted
  the right one, since only the drawing was late). It is now drawn where
  the next letter goes after typing, deleting, Enter and pasting.

## 0.36.1 - 2026-10-10

- **Move pages in All pages.** Drag a page to a new place: a bar shows
  where it will go, and a small copy of it follows the pointer (the pages
  scroll when you reach the top or bottom). On a touch screen, hold a
  page for a moment, then drag; a quick swipe still scrolls. From the
  keyboard, Alt (Option on a Mac) with the arrow keys moves the page
  that has focus. Escape cancels a drag, and one Undo puts a move back.
  Facing pages re-pair into their spreads as pages move.

## 0.36.0 - 2026-10-10

- **A View menu.** The eye in the top bar now opens a menu: **One
  page**, **Two pages side by side**, **All pages**, and **Preview** (W
  still turns Preview on and off). Two pages shows pages 1 and 2, 3 and
  4 and so on, with a small gap; a document with facing pages shows its
  spreads, as before, and can now be seen one page at a time too. Click
  the other page to work on it, drag things across, or link a text box
  straight to a box on it.
- **All pages** shows every page as a picture (facing pages in their
  spreads, a red dot where text doesn't fit). Click a page, or move with
  the arrow keys and press Enter, to work on it; Escape goes back. Zoom
  in and out make the pictures bigger or smaller.
- **Preview is plainly Preview.** Everything but the page (the top bar,
  the tools, the pages strip and the Inspector) is shaded and can't be
  used, so it is clear nothing can be changed. The banner over the page
  has the page before and after (two at a time in Two pages), zoom out
  and in, and Back to editing (or W, or Escape).
- **Zoom keys work everywhere.** Ctrl (Cmd on a Mac) with + or =, - and
  0 zoom the page even while typing in a text box, where the browser
  used to zoom the whole window instead. The number pad's + and - work
  too.

## 0.35.0 - 2026-10-10

- **Missing fonts are named.** When a document uses a font DSKEDTR
  doesn't have (Stencil, Impact, Bell MT, from a Publisher file), it is
  listed as missing, by its own name, with a built-in font standing in
  until you add it. The stand-in is set to the missing font's letter
  widths, so lines break about where they did. Document, Your fonts shows
  each one with four choices: **Add its file…**, **From this computer**
  (Chrome and Edge, after the browser asks), **Google Fonts…**, or **Keep
  the stand-in**. The font lists say "Stencil (missing: Archivo Black
  stands in)".
- **Fonts from Google Fonts, only when you ask.** "Google Fonts…" (in
  Your fonts, or beside a missing font) gets a free font by its name,
  suggesting a close match for common Publisher fonts (Stardos Stencil
  for Stencil, Anton for Impact). It says first what it sends: only the
  font's name, to jsDelivr, which serves Google Fonts' files. The font is
  then saved inside the project, so it works offline from then on.
  DSKEDTR still goes online for nothing else.
- **Six fonts with the same letter widths as Office's.** Tinos (Times
  New Roman), Arimo (Arial), Carlito (Calibri), Caladea (Cambria),
  Gelasio (Georgia) and Cousine (Courier New) are built in. Publisher
  files set in those fonts now break their lines exactly where they did.
- **Publisher drop caps** come across as the story's drop cap.
- Project files are now version 20 (they can name missing fonts).
- The one-file app is about 4.5 MB now (the six new fonts add about
  half a megabyte).

## 0.34.0 - 2026-10-09

- **Indents.** A paragraph style can now push its lines in from the
  left and right edges, and its first line further in, or further out:
  a **hanging indent** (say Indent left 18, First line -18) for "a)" and
  "1." questions, where the lines after the first line up under the
  words. A tab after "a)" goes to where those lines start, as in
  Publisher and Word. The three fields are in the Paragraph section,
  under the role's style. The PDF, the web page and the tab stops all
  follow them.
- **Publisher files keep their indents and tab stops.** Worksheets that
  used hanging indents in Publisher now come in with them, and a
  paragraph whose indents or tab stops differ from its role's style keeps
  its own (as alignment already did). The Paragraph section says so, and
  "Use the style's settings" drops them. Publisher 2000 tab stops are now
  read too (they were missed before).
- Project files are now version 19.

## 0.33.1 - 2026-10-09

- **Export can save the project too.** Its last choice, "A DSKEDTR
  project (.dskedtr)", does what Save project does, with the file name
  typed there, so the .dskedtr file is wherever you look for it.

## 0.33.0 - 2026-10-09

- **Smaller project files.** A .dskedtr file is now a zip (the same kind
  of box .docx and .epub files are): the document, plus each picture and
  font as the file it is. Before, pictures went inside as text, which
  made them a third bigger. Nothing else changes: Save project (the disk
  button, Ctrl+Shift+S) makes one, Open brings it back, and projects saved
  by earlier versions still open. Any zip tool can look inside.
- Opening one is as careful as before: every position and size in the
  zip is checked, each file's check number must match (so damage is
  caught), a picture that would unpack to more than 40 MB is left out,
  and names inside are only looked up, never used as paths.
- **The Inspector button is filled** in DSKEDTR's colour while the
  Inspector is open, so you can tell at a glance, in light and dark (it
  was a small dot before, easy to miss).

## 0.32.0 - 2026-10-08 (opening Publisher files)

- **Open Publisher files (.pub).** Open (Ctrl+O), or drop one on the
  window: files from Publisher 2000 to today open as a DSKEDTR document
  you can edit. Pages and their size, master pages, text boxes with their
  words (bold, italics, underlines, sizes, colours, tab stops), tables
  (with merged cells), pictures, clip art and embedded equations (drawn
  from the pictures Publisher keeps of them), shapes, lines, arrows,
  groups, turned boxes and the scheme colours all come across, in the
  places Publisher put them.
- **Honest roles.** Each paragraph gets a role from how it looks (big
  short lines are headings, small print is a caption), and each role's
  style takes the look most of its paragraphs have, so the Inspector and
  the screen reader structure work straight away.
- **Fonts.** A .pub doesn't carry its fonts, so the closest built-in font
  stands in (Times New Roman: Literata; Arial and Calibri: Atkinson
  Hyperlegible; Comic Sans: Comic Neue, and so on). Where a stand-in is
  wider, its letters are set a little closer or smaller so lines break
  where they did, and a box that still overflows is fitted. Greek
  letters, arrows and maths signs (and the Symbol font's letters) come
  through as real characters, drawn from two small built-in Symbols fonts
  (from DejaVu) when a font lacks them.
- **A report** says what came across, which font stands in for which,
  and anything left out. Nothing is saved until you save it as a DSKEDTR
  project; the .pub itself is never changed. Installed, DSKEDTR can open
  .pub files from the computer's files.
- **A paragraph's own alignment.** Paragraphs from a Publisher file keep
  their alignment even when their role's style says otherwise. The
  Paragraph section says so, with "Use the style's alignment" to drop it.
  (Project files are now version 18.)
- **Careful with files from anywhere.** The file is read as data: every
  position and length in it is checked, every loop has a limit, pictures
  are redrawn, and the result goes through the same checks as a project.
  Damaged copies of the test files open or are refused with a reason,
  never crash. Publisher 98 and older files can't be opened yet.
- Thanks to libmspub (the Document Liberation Project), whose source was
  the map of the format; DSKEDTR's importer is its own code.

## 0.31.0 - 2026-10-08

- **Faster in long documents.** DSKEDTR now lays out only the stories
  that changed (a story whose words, boxes and the things wrapped around
  them are as they were keeps its layout), keeps each text box's drawing
  until its lines change, and draws letters from shapes it has already
  worked out. Typing in a 22-page newsletter is about five times quicker
  (around 16 ms a key, down from about 90), and moving and resizing
  things is quicker too. Nothing looks different: the layouts it keeps
  are checked against fresh ones after every kind of change.

## 0.30.0 - 2026-10-08

- **Merged cells.** While you type in a cell, the Table section can merge
  it with the cell to its right or below it, again and again for bigger
  ones, and split it back. Nothing is lost: the other cells' words join
  it. Screen readers hear how many rows and columns a merged cell spans,
  and the PDF and web page say so too.
- **Cell colours.** A colour behind this cell, this row or this column
  (with the scheme's swatches), over the header and band colours.
- **Words in the middle or at the bottom** of their cells ("Words in the
  cells").
- **Row heights.** Drag the line under a row on the page, or type its
  height. Words can still make a row taller, so a table never hides
  text.
- **Long tables.** "Move this row and the ones below to the next page"
  continues a table on the next page (adding one if needed), with its
  header row repeated there. The checker suggests it when a table runs
  off the bottom of its page. Projects are now version 17.

## 0.29.0 - 2026-10-08

- **An accessible web page.** Export can now make one HTML file as well
  as a PDF or PNG. The document becomes a web page that fits any screen,
  from a phone to a projector, and works with screen readers, magnifiers
  and reading apps. It follows each page's reading order, with headings
  and paragraphs, bold, italics, colours and links, tables with their
  column headings, and pictures and meaningful shapes with their alt
  text. Decoration and master pages (footers, page numbers) are left out,
  as in the tagged PDF.
- The file is safe to share: everything is inside it (pictures too),
  nothing in it can run, and it loads nothing from anywhere. It passes an
  automatic accessibility check (axe) with no problems.

## 0.28.0 - 2026-10-08

- **Calendars.** A Calendar building block: pick the month and year,
  whether the week starts on Sunday or Monday, and the whole page or the
  top half. The month arrives as a heading and a real table, with the
  days of the week as its header row (so a screen reader says which day
  each date is) and a row for each week, with room to write in each day.
  Type in a day's cell to add an event. Day and month names follow the
  document's language (lundi, octubre...), and the colours follow its
  scheme.
- A new **Monthly calendar** template: a photo frame on top, then this
  month.

## 0.27.0 - 2026-10-08

- **Text on a curve.** A text box can bend its text into an arch (like a
  rainbow), a dip (like a smile) or all the way round a circle, for
  badges, seals, banners and headings: "Shape of the text" in Text flow,
  with a Bend slider for arches and dips. Each letter follows the curve
  and turns with it, and links stay underlined along it. The words are
  still real text: typed, checked, read in order and copied as usual, and
  real, selectable text in the PDF. While you type in the box it shows
  straight, so the cursor is where you expect, and it bends again when
  you're done. A curved box has one column and ignores text wrap.
  Projects are now version 16.

## 0.26.0 - 2026-10-08

- **Hyphenation.** Long words can break with a hyphen at the ends of
  lines, which keeps narrow columns and justified text even. Turn it on
  for a role in Paragraph ("Hyphenate long words at the ends of lines").
  Words break where a US English dictionary says they may (the same
  patterns TeX uses), with at least two letters before a break and three
  after; words in capitals and short words are left whole, and no more
  than two lines in a row end with a hyphen. The hyphen is only drawn:
  the text itself doesn't change, so the word is still read, searched and
  copied whole, in DSKEDTR and in the PDF. English documents only, for
  now. The newsletter template uses it in its columns. Projects are now
  version 15.

## 0.25.0 - 2026-10-08

- **Drop caps.** A story can start with a drop cap: its first letter, two
  to five lines tall, with the lines beside it moved over to make room
  (Story, in the Inspector). It can use Heading 1's font, and the colour
  scheme's Main colour (which then changes with the scheme). The letter is
  still part of the text, so it is typed, copied, searched and read
  aloud as usual, and the tagged PDF reads the word whole.
- **Tab stops and leaders.** Put a tab between words (Insert, Tab in
  Characters, or Ctrl+Alt+Shift+T while typing; Tab itself still moves to
  the next story, so the keyboard is never trapped). Set where tabs go
  for each role in Paragraph: up to eight stops, each left, centred or
  right aligned, or right at the box's edge, with dots or a line leading
  up to them. That covers price lists, programs, tables of contents and
  fill-in forms. With no stops set, tabs go every half inch. The dots are
  the font's own full stops, lined up in neat columns, and in the PDF
  they are decoration (not read, not copied). Projects are now version 14.

## 0.24.0 - 2026-10-08

- **Colour schemes.** Every document now has a colour scheme: six colours
  that go together (Text, Main, Accent 1, Accent 2, Pale and Light). The
  Colour scheme button in the Document section opens a gallery of 13
  schemes, each card showing your page in its colours. Pick one and
  everything that used the old scheme's colours changes to match,
  including lighter and darker shades of them; colours you chose yourself
  stay as they are. One undo puts it back. You can also change any of
  the six colours yourself, and DSKEDTR warns when text would be hard to
  read.
- Each template comes in its own scheme (the tri-fold and sign in Harbor,
  the certificate in Harvest, the card in Ember), so one click restyles a
  template. New shapes, lines, tables and building blocks start in the
  document's scheme.
- **Scheme swatches** under the Inspector's colour fields (fill, outline,
  text colour, paragraph style colour and table shading): one Tab stop,
  arrow keys to move along. Pressing one while words are highlighted
  colours them and keeps them highlighted. Projects are now version 13.

## 0.23.0 - 2026-10-08

- **Crop to shape.** Put a shape over a picture where you want the cut
  (a star, a heart, any gallery shape, a rectangle, an ellipse or a
  merged shape; pick several and they are joined), pick the picture and
  the shape, and choose Crop to shape: in the floating pill, beside Merge
  Shapes in Arrange, or Alt+Shift+P. The picture's frame becomes that
  outline right where the shape was, like a cookie cutter, and the shape
  goes. The picture stays where it was inside the frame; if it no longer
  reaches every edge, it grows or slides only as much as it needs to.
  It works on turned pictures too, and one undo puts everything back.
- **Picture placeholders on master pages.** An empty picture frame on a
  master page is now a placeholder: every page that uses the master can
  put its own picture in it. On a page, placeholders show in teal with
  "Double-click or drop a picture"; drop a picture file on one (it lights
  up and says "this page only"), double-click or double-tap it, or use the
  "Add a picture to ..." buttons in the Document section (the keyboard
  way). The page gets its own copy of the frame, with the same place,
  shape, outline, text wrap and alt text, and the picture in it; it moves,
  crops, prints and is read in the PDF like any picture. Delete it to get
  the empty placeholder back. Projects are now version 12.

## 0.22.0 - 2026-10-08

- **Tagged PDF.** The PDF now carries the document's structure as well as
  its look, so screen readers, reading apps and copy-and-paste get the
  words in the right order with their meaning: headings and paragraphs
  (Heading 1 and 2 as H1 and H2, Body and Caption as P) in each page's
  reading order, a story that continues on another page kept in one
  piece; pictures and shapes with alt text as figures carrying that alt
  text; tables as tables, the header row's cells marked as column
  headings; links as links, their clickable areas joined to their words,
  with Tab moving through them in reading order; and letters in a font
  that can't go inside a PDF (drawn as shapes) carrying their real words,
  in their place.
- Everything else is marked as an artifact, so it is skipped:
  decoration, the lines and shading of tables, underlines, a master
  page's repeated things (footers, page numbers), "Continued on page..."
  lines, crop, cut and fold marks, and the extra copies when two or four
  go on a sheet. The Export dialog and the help say the PDF is tagged.

## 0.21.3 - 2026-10-07

- **Two new shapes** in the gallery's Basic shapes: a puffy square (a
  rounded square pinched in at the middle of each side) and a scalloped
  circle (thirteen soft bumps round the edge). Like every gallery shape
  they can be drawn with the Shapes tool or used as a picture frame's
  shape, and they print as smooth curves.

## 0.21.2 - 2026-10-07

- **See where a picture will land.** While picture files are dragged over
  the page, the frame under the pointer turns green (in its own shape:
  rectangle, ellipse or gallery shape) with a label: "Drop to fill this
  frame", or "Drop to replace this picture" when it already has one. The
  highlight goes when the pointer leaves the page, the files are dropped,
  or the drag ends.

## 0.21.1 - 2026-10-07

- **Rows and columns anywhere in a table.** While you type in a cell, the
  floating pill appears above the table with six buttons for that cell:
  insert a row above or below, insert a column left or right, delete its
  row, delete its column. A mouse press or tap on them leaves the cursor
  in its cell, so you can keep typing. From the keyboard, Alt+F10 jumps
  from the cell to the pill and Escape goes back to the cell. (The Table
  section's buttons already worked beside the cell being typed in; with
  the table picked they work at the end, and the section now says how to
  reach the middle.)

## 0.21.0 - 2026-10-07

- **Folds.** Page setup has a Folds list: half-fold, tent fold, tri-fold,
  Z-fold, gate fold and quarter-fold. Folds show on the page as violet
  dash-dot lines marked "Fold" (never printed), things snap to them like
  guides, and with crop marks the PDF gets dashed fold marks outside the
  trim. Picking a fold that is usually made from a wide sheet turns the
  page to landscape (and says so). The tri-fold brochure and greeting card
  templates use folds now instead of plain guides.
- **Booklets.** The Export dialog has a new "Arrange the pages" choice.
  Booklet puts two pages on each side of a sheet in the order that reads
  right once the stack is folded and stapled (8 and 1, then 2 and 7...),
  adding blank pages at the end to make a multiple of four. The dialog
  says how many sheets and how to print them (both sides, flipping on the
  short edge). The bleed and crop marks work here too, with a fold mark at
  the spine.
- **Copies to cut apart.** Two or four copies of each page on a sheet,
  touching so one cut separates them, with cut marks at every cut. On
  Letter or A4 paper they are made a little smaller when they don't fit
  (the dialog says by how much); Exact size keeps them full size on a
  sheet just big enough, for a print shop. Text and links stay real in
  every copy.
- Project files are now version 11.

## 0.20.0 - 2026-10-07

- **Templates.** The New button now opens a New dialog: a blank Letter
  page, a blank page of any size (Page setup), or one of six templates,
  each an original design with sample words and empty picture frames:
  a flyer, a two-page newsletter (a master page with page numbers, a
  story in two columns that continues on page 2, a sidebar, a pull quote
  and an events table), a tri-fold brochure (both sides, with guides on
  the folds), a certificate, a greeting card folded in half, and a sign.
  Each is drawn small in the dialog by the same code that draws the page.
  The splash's second choice is now Start from a template. Every template
  opens with all its text fitting and nothing for the checker to fix
  except its empty picture frames.
- **Building blocks.** A new rail button (K) opens a gallery of
  ready-made pieces to add to the page showing, in the document's own
  styles: a pull quote, a sidebar, a coupon, event details (a table), a
  picture with a caption, a section heading, a masthead (placed at the top
  margin), a contact strip (at the bottom margin) and a page border (just
  outside the margins). A block with several parts arrives as a group, in
  one undo step.
- Paste and building blocks share one way of adding things to a page, so
  a pasted or added table gets the next free name (Table 2, Table 3...).

## 0.19.0 - 2026-10-07

- **Tables.** A new Table tool on the rail (B): drag on the page for a
  table that size, or click for one that fits its words. It starts with
  three rows and three columns, the first a header row, and the cursor in
  the first cell. Tab goes to the next cell, row by row (Shift+Tab back);
  after the last cell, Tab goes on to the next story as before, so the
  keyboard is never trapped. Each row grows to fit what is typed in it; a
  table never hides text. Every cell is a small text box of its own, so
  roles, bold, links, fonts and page numbers all work in cells.
- **The Table section** of the Inspector: the number of rows and columns;
  insert a row above or below, or a column left or right, of the cell you
  are typing in (or add one at the end); delete a row or column; this
  column's width; the space inside cells; even column widths; the header
  row and banded rows, with their colours. The lines and the colour behind
  the cells are in Look, with opacity and a drop shadow.
- **On the page:** double-click a cell (or press Enter with the table
  picked) to type in it; Escape picks the whole table. Drag the line
  between two columns, or the green tab above it, to share their width.
  Resizing the table makes every row or column bigger or smaller in step.
  The floating pill can add a row or a column. A table with no lines shows
  its grid faintly (never printed).
- **Accessible from the start.** A screen reader hears where each cell is
  ("Table 1, row 2 of 4, column 3 of 3 (Room)": its column's heading), and
  the table is one item in the reading order, read row by row. The header
  row is bold through its style, so Ctrl+B can still un-bold a word there.
  The checker suggests a header row when a table has none.
- **Everywhere else:** the PDF has the cells as real, selectable text (with
  working links), the lines and shading as vector drawing; PNG export,
  thumbnails, master pages, copy and paste (other apps get the words with
  tabs between cells), duplicate, undo, facing pages and saving all work
  with tables.
- Project files are now version 10.

## 0.18.0 - 2026-10-07

- **Facing pages.** Page setup has a new "For printing" part. Tick Facing
  pages for a booklet or magazine: page 1 stands alone on the right, then
  pages 2 and 3, 4 and 5 and so on show side by side as spreads. The left
  and right margins become inside and outside, mirrored on left-hand pages.
  Click the other page of a spread to work on it (the spread stays still),
  or drag something across the spine to move it onto that page. A text box
  can link to a box on the other page with one click. The page you are on
  has a thin green outline; the filmstrip pairs the spreads; zoom to fit
  shows the whole spread.
- **Bleed.** Also in Page setup: how far colour and pictures may run past
  the page edge, to be trimmed off (0.125 in is usual). A red dashed line
  shows it on the page (open at the spine of a spread).
- **Crop marks and the bleed in the PDF.** The Export dialog can include
  the bleed and add crop marks. The PDF pages then get room around them,
  with the page marked as the trim box and the bleed as the bleed box, the
  way print shops expect. Anything in the grey staging area is still cut
  off.
- Project files are now version 9.

## 0.17.0 - 2026-10-07

- **Columns inside one text box.** Text flow, in the Inspector, now has
  Columns (1 to 6) and the Gap between them (a quarter of an inch to
  start). The text fills the first column from the top, then the next,
  then goes on to the next linked box. Dashed lines show the gaps on the
  page (they never print). Text wrap works inside each column, a click
  lands in the column under the pointer, and "Continued on page..." sits at
  the foot of the last column.
- Project files are now version 8.

## 0.16.0 - 2026-10-07

- **A tidier filmstrip.** Its own buttons are now just **+** and **Master
  pages** (the way into the master page editor).
- **+ asks which master page.** With master pages in the document, + opens a
  short menu: "No master page" or one of the masters, with the page
  showing's own master already picked. With none, it simply adds a page.
- **The page pill.** Click or tap a page in the filmstrip and a pill opens
  above it: Move left, Move right, Master page (which master this page
  uses), Duplicate and Delete. Move left and right are the no-drag way to put
  pages in order, on a phone and on a computer (dragging and Alt with Left
  or Right still work). A greyed arrow means that page is already at that
  end. While the master pages are showing, the pill acts on the master
  (Duplicate and Delete). From the keyboard, Tab from the pages reaches it;
  Left and Right move along it; Escape closes it.

## 0.15.1 - 2026-10-07

- **DSKEDTR joins the family.** It now shows in the other apps' More apps and on their splash screens, with its own icon (the shared block's `listed: false` is gone).
- With nine apps in the family, the splash's row shows the eight others on one line on a computer, and 4 + 4 on a phone (shared styles pasted in again from `_edtr-suite/suite-block.css`).

## 0.15.0 - 2026-10-07

- **Arrange in the quick pill.** A stack-of-layers button opens a small menu:
  Bring to front, Bring forward, Send backward, Send to back (with their
  keys). It stays open, so stepping something forward three times is three
  taps; tap elsewhere or press Escape to close it.
- **Group and Ungroup in the pill.** With two or more things picked, the
  pill offers Group; with a group (or anything in one) picked, Ungroup.
  Several picked things also get Arrange, Duplicate, Copy, Paste and
  Delete.
- **A Master button in the filmstrip** (the page with a masthead, beside
  Add, Duplicate and Delete). It lists None and every master page, with the
  one this page uses ticked, plus "Use it for every page" and "Edit master
  pages" (or "Make a master page" when there are none yet). The same choice
  is still in the Inspector's Document section.
- **The page area is now a Tab stop**, with a focus ring, so the keyboard
  can always reach it (to scroll, and for the page's own keys), even on a
  page with no text boxes yet.

## 0.14.0 - 2026-10-07

- **On a phone, the Inspector is a sheet with a grab handle.** It starts two
  thirds of the way down the screen. Drag the handle up or down to share
  the screen between the page and the Inspector; the page shrinks instead
  of being covered, and the window itself no longer scrolls. Drag it to the
  bottom (or tap it) to close it to just the handle; tap again to open it.
  From the keyboard the handle takes Up, Down, Home, End, Enter and Space.
  The height is remembered in this browser. The filmstrip is smaller on a
  phone too.
- **New link tabs on text boxes.** The in-port and out-port are now round
  tabs outside the box: the in-port just above the top edge, a little in
  from the left corner; the out-port just below the bottom edge, a little in
  from the right corner (on a very small box they sit off the corners). They
  never crowd the resize handles, and a finger gets extra room around them.
  The out-port shows a chain link: white when free, red when text is left
  over, green when the text flows on. The in-port's arrow turns green when
  text arrives from another box; tap it to go to that box.
- **A floating pill of quick actions** above (or below) whatever is picked:
  Link or Unlink for a text box, Crop for a picture, Unlock for something
  locked, then Duplicate, Copy, Paste (once something is copied) and
  Delete. It steps aside while you drag, link or type. On a touch screen,
  a Paste pill appears when nothing is picked but something is copied.
  Alt+F10 jumps to it from the keyboard; Left and Right move along it;
  Escape goes back to the page.
- Fixed: duplicating a text box (Ctrl+D or Duplicate) raised an error
  behind the scenes because the copy was picked before its text was laid
  out.

## 0.13.3 - 2026-10-07

- **Fixed: on a Chromebook the page crept down over the filmstrip** after the
  splash closed. The rulers are drawn with one dot per screen pixel, and
  Chrome on ChromeOS let that dot count make the desk taller; each redraw
  then made it taller again. The desk's frame now never grows past its
  space (and clips anything that tries), and the rulers are sized only by
  their place in the layout.

## 0.13.2 - 2026-10-07

- **One Shapes button.** The rail's Rectangle, Ellipse and star buttons are
  now a single Shapes button (a square, a circle and a triangle). A click,
  or U, opens the gallery; Rectangle and Ellipse are the first two in Basic
  shapes. Picking one picks the tool that draws it, and the button stays
  pressed while you draw. R and O still pick Rectangle and Ellipse straight
  away. The picture-frame gallery leaves Rectangle and Ellipse out, since
  the Picture section has its own choices for those.

## 0.13.1 - 2026-10-07

- **The Shapes button is easier to find.** One click on the Shapes button
  on the rail (the star, between the ellipse and the line) now opens the
  gallery of all 115 shapes; before, the first click only picked the tool.
  A small triangle in its corner shows that it opens a menu, as in
  VCTREDTR. U still picks the tool, and U again opens the gallery.

## 0.13.0 - 2026-10-07

- **Inspector button** in the top bar (three sliders, before Theme and
  Help, as in the other apps): hides or shows the right-hand column, so
  the page gets the room. A dot on it means something is picked while it
  is hidden. Remembered in this browser. The Accessibility button opens it
  again when needed.
- **Opacity** for pictures, shapes and lines: Look, Opacity (5 to 100%).
  It is see-through on the desk, in the PNG and in the PDF.
- **Drop shadows** for pictures, shapes and lines: Look, Drop shadow, with
  how far across and down, softness, strength and colour. A shadow falls
  the same way however the object is turned. In the PDF the object stays
  sharp and its shadow is a soft picture underneath (PDF has no blur).
- **Pictures in any shape:** Picture, Frame shape, "Choose a shape..." opens
  the Shapes gallery (without the lines) and cuts the picture to a heart, a
  star, a shield or any other closed shape. Crop and Fill still work; clicks
  outside the shape miss it; text wrap follows it.
- **Rounded corners for pictures** are now in Picture, beside the frame
  shape (they were hidden under Look).
- **Locking**, easier to find: a Lock button in Arrange and Ctrl+Shift+L
  (Cmd+Shift+L), as well as the padlock in Layers. Clicking a locked thing on
  the page now says how to unlock it, and clicking something that belongs
  to a master page says where to change it. Layers has "Unlock everything on
  this page" when anything there is locked.
- Project files are now version 7.

## 0.12.1 - 2026-10-06

- The Units, grid and guides panel now hangs from the arrow that opens it
  (beside Guides in the top bar), like any menu, instead of sitting over
  the right-hand column. It stays inside the window, and on a phone it
  follows the arrow when the top bar scrolls sideways. It still stays open
  while you drag guides; the arrow, its X or Escape closes it.

## 0.12.0 - 2026-10-06

- **Master pages:** things that show on many pages at once, like a
  masthead, a footer or page numbers. The new Master pages button (under
  the page buttons, beside the filmstrip) lists the masters instead of the
  pages; edit one like any page, with a banner saying which. The add, copy
  and delete buttons work on masters while they show. A master's things
  are drawn behind each page's own, print on every page that uses it, and
  can only be changed on the master.
- **Which pages use which master:** in Document (nothing picked), "Master
  page for page 3", with "Use it for every page". A new page uses the same
  master as the page before it. The filmstrip marks each page with its
  master. A master can hand **even pages** to another master (Master page,
  "On even pages, use"), for left- and right-hand pages.
- **Page numbers:** in a text box, Insert, Page number (or Ctrl+Alt+Shift+N,
  Cmd+Option+Shift+N on a Mac) and Number of pages. On a master they show
  as #; each page shows its own number, as real text in the PDF. Master
  page, "Add a page number" puts a footer box with one at the bottom.
- **"Continued on page 3" and "Continued from page 2":** two choices in
  Text flow for a text box whose story runs onto another page. The line
  appears only when the text really does come from, or go on to, a box on
  another page, in the Caption style in italics, and keeps its page number
  right as pages move.
- The sample newsletter has Master A, with a footer rule and "Page 1 of 2",
  and its main story says where it continues.
- Text never flows between a master and a page; master text is reached
  with Tab only while that master is showing; the Accessibility checker
  checks masters' pictures and shapes for alt text too.
- Project files are now version 6.

## 0.11.0 - 2026-10-06

- **115 shapes, in sections like Publisher's** (the Shapes tool, U, then U
  again or a second click for the gallery): Recently used, Lines, Basic
  shapes, Block arrows, Flowchart, Callouts, Stars and banners, Shields and
  Signs and symbols. The gallery is a grid of small pictures; the name of
  the one under the pointer or focus shows below it (and every button is
  named for screen readers). Arrow keys move around it (up and down by
  rows, across sections), Home and End jump to the ends.
- **The nine shields from VCTREDTR**, with exactly the same outlines:
  Classic, Heater, Pointed, Round, Arched, Dipped, Notched, Peaked and
  Scalloped.
- **New lines:** Arrow line and Double arrow line (drawn from where the
  drag starts to where it ends; Shift for 45 degrees), plus curves, an arc,
  an elbow, a wavy line, a zigzag, brackets and braces (outline only).
- **Arrowheads on any line:** Look, Arrowheads: none, at the end, at the
  start, or both. They grow with the line's thickness and print in the
  PDF and PNG.
- New basic shapes (trapezoid, heptagon to dodecagon, pie, teardrop, arch,
  half frame, L-shape, plaque, snipped and folded corners, cylinder, cube,
  ring, "no" sign, smiley face), block arrows (four directions, up-down,
  four-way, notched, striped, pentagon, bent and U-turn), 25 flowchart
  shapes, more callouts (square, pointing left, thought bubble), more
  stars (4 to 32 points, an explosion) and banners (wave, double wave),
  and symbols (sun, check mark, X mark, house, gear).
- A click without a drag makes a shape at its own proportions, fitting a
  1.5 inch square, so a bracket comes out tall and thin.
- A line from the gallery can be picked by clicking on the line itself.
- Recently used shapes are remembered in this browser only.
- Project files are now version 5 (lines can have arrowheads).

## 0.10.0 - 2026-10-06

Phase 2 begins: text wrap.

- **Text wrap** for any picture, shape or line: pick it, open Text wrap in
  the Inspector, and choose how text goes around it:
  - **No wrap** (as before): text runs over or under it.
  - **Around its box.**
  - **Tight**, around its shape: an ellipse, a star, a merged shape, or,
    for a **PNG with a see-through background, around what shows** (the
    see-through part is left out). A JPEG photo has no see-through parts,
    so tight follows its frame.
  - **Above and below only**: nothing beside it.
  - **Distance from the text**, in the units you use (1/8 inch to start).
- A line goes on the wider side of what it wraps around, never on both
  sides at once (easier to read), and needs room for about six letters;
  where there isn't, or a word would have to be cut in two, the text
  carries on below.
- Picked objects show their wrap: a dashed outline (traced, for a PNG)
  with a pale band as wide as the distance.
- A wrap never pushes text out of a box that sits entirely on top of it,
  so a coloured panel can wrap the column beside it and still hold its
  own text.
- Works with turned text boxes, linked boxes, undo, copy and paste, saved
  projects (now version 4), the PDF and the PNG.
- Fixed: fields with units in their labels (Rounded corners, Distance,
  column Gap, Page setup's Width and Height) showed the label broken over
  three lines.

## 0.9.0 - 2026-10-06

- **Nine more fonts, built in** (all free, SIL Open Font License), each
  with bold and italics unless noted: Andika (made for beginning readers),
  Lexend (made for easy reading; no italics), Comfortaa (rounded; no
  italics), Comic Neue (casual), Literata (serif for long reading),
  Fraunces (headline serif), Zilla Slab (friendly slab), Archivo Black
  (big, blocky headlines; one weight) and Atkinson Hyperlegible Mono.
  Atkinson Hyperlegible stays the default. Pick one for a paragraph style
  (Paragraph, Font, with a sample line) or for any words (Characters,
  Font). Fonts load the first time they are used, so the app still starts
  quickly. A font without bold or italics uses the nearest style it has,
  and Characters says so.
- **Your own fonts:** add .ttf, .otf or .woff files (Document, "Add font
  files...", the end of either font list, or drop them on the page). They
  are grouped into families by the name inside them and saved inside the
  project, so it opens the same anywhere. Each file is checked first (a
  real font, at most 15 MB, 40 per document); WOFF2 and font collections
  can't be read yet, and DSKEDTR says so. Remove one from Document: words
  using it go back to Atkinson Hyperlegible (one undo step).
- **Font licences are respected in PDFs.** A font file says whether it may
  be put inside documents. One that says no is drawn as shapes in the PDF
  instead of being embedded, and both the font list and the Accessibility
  checker warn that its text can't be selected, searched or read aloud
  there.
- The checker suggests a reading font when Body or Caption text is in a
  headline font (Archivo Black).
- Project files are now version 3 (they can carry fonts). Older versions
  of DSKEDTR will refuse them; this version opens the older ones.
- The one-file app is about 3.1 MB now (the fonts are about 0.8 MB of it).

## 0.8.0 - 2026-10-06

Milestone 6, the last of phase 1: formatting inside a paragraph.

- **Bold, italic and underline** for any words: Ctrl+B, Ctrl+I, Ctrl+U
  (Cmd on a Mac), or the new **Characters** section of the Inspector while
  typing. With nothing highlighted, they set how the next letters you type
  look. Bold off in a heading makes words NOT bold there. Italics are the
  real Atkinson Hyperlegible italics, not slanted letters.
- **Colour and size** for any words, in Characters, with the contrast
  against white paper shown right there. A line grows to fit its biggest
  letters. "Style's" puts the paragraph style's colour back.
- **Links:** highlight words, press Ctrl+K (or use Characters), type an
  address and press Enter. "flcc.edu" becomes https://flcc.edu and an
  email address becomes a mailto: link; anything that isn't a web, email
  or phone address is refused. Links are always underlined (so they never
  rely on colour alone), and in the PDF they can be clicked, with the
  link's words as the description screen readers announce.
- **Kerning by hand:** with the cursor between two letters, Alt+Left /
  Right (Ctrl+Cmd+Left / Right on a Mac, where Option+arrows move by word)
  closes up or opens the gap, by 1/100 of the letters' size (Shift: five
  times as much). With words highlighted, it spaces all their letters. The
  Kerning field in Characters takes exact numbers.
- **Clear formatting** (Ctrl+backslash, or the button): back to the paragraph
  style. Links stay.
- Formatting comes along when copying words inside a story, when copying
  and pasting text boxes, in undo, saved projects, the PDF, the PNG and the
  page thumbnails. The sample newsletter now has bold dates and days and
  an italic phrase.
- The Accessibility checker measures the contrast of each colour on a line
  separately, warns about links whose words don't say where they go
  ("click here"), suggests words instead of bare web addresses, and warns
  about formatted words under 9 pt.
- Project files are now version 2. Older versions of DSKEDTR will refuse
  them (rather than quietly losing the formatting); this version opens the
  older ones.
- The PDF only includes the fonts the document uses.
- Fixed: the alignment buttons in Paragraph didn't show which one was
  chosen. Small buttons that are on (alignment, Bold) are now emerald with
  a ring.
- Fixed: pasting a single copied text box showed an error in the browser
  console (the Inspector looked at the new text before it was laid out).

## 0.7.2 - 2026-10-06

- **Preview (the eye in the top bar, or W):** see the page as it will
  print. Guides, the grid, margins, box edges, handles and the cursor are
  hidden, and so is everything outside the page: whatever waits in the
  staging area, and any part hanging off an edge. Preview is for looking,
  so a click or drag on the page slides the view instead of moving things;
  Page Up / Page Down, zooming and undo still work. W, Escape, the
  banner's "Back to editing" button, picking a tool or starting to type
  all go back to editing. It works alongside the colour vision preview.

## 0.7.1 - 2026-10-06

- **The staging area:** the grey around the page is now somewhere to keep
  things. Drag anything off the page (a spare photo, a heading you're not
  sure about) and it stays there, visible and editable, on that page's
  desk. Things out there are never printed or exported, never read by
  screen readers, and the Accessibility checker leaves them alone (it just
  mentions, as a tip, what is waiting out there). Something half on the
  page still prints its half, and the checker still says it runs off the
  page. Rulers, zooming and Fit page all measure from the page as before.
  On a touch screen, one finger on an empty spot in the staging area still
  slides the view.
- **Ctrl+Shift+drag copies too** (Cmd+Shift on a Mac), in a straight line,
  as in PowerPoint. Ctrl+drag still copies freely.
- **Space to slide the page is steady now.** Holding Space made the browser
  scroll a screenful with each repeat of the key, which caused the jitter
  and the jump after letting go. And Space now works in the middle of a
  drag: hold it while moving something and the view slides along, with
  the thing still under the pointer, to carry it a long way.
- Fixed: after moving, resizing or turning something with the mouse, the
  crash backup and the Accessibility checker didn't update until the next
  other change.

## 0.7.0 - 2026-10-06

- **More shapes:** a Shapes tool (U) on the rail with 24 shapes: triangle,
  right triangle, diamond, parallelogram, pentagon, hexagon, octagon, half
  circle, star, seal, burst, heart, arrow, double arrow, chevron, speech
  bubble, speech box, cloud, lightning bolt, crescent moon, cross, ribbon
  banner, map pin and border frame (many the same drawings as VCTREDTR's).
  The button shows the shape it draws; press it (or U) again for the
  gallery, which works with the arrow keys. Drag on the page to draw one
  (Shift keeps it in proportion), click for one at its natural shape, or
  press Enter for one in the middle. Each fills, outlines, turns, resizes,
  merges, exports and takes alt text like any shape.
- **Rounded corners** for rectangles and rectangular picture frames
  (Rounded corners, in Look), in the units you picked. Merge Shapes, the
  PDF and PNG keep them.
- **Copy, cut and paste:** Ctrl+C, Ctrl+X and Ctrl+V (Cmd on a Mac) for what
  is picked: text boxes (with their text), shapes, lines and pictures,
  groups kept together. Pasting on the same page puts the copy a little
  down and to the right (further each time); on another page, in the same
  place. It even pastes into another document opened in the same tab,
  pictures included. Copied text boxes put their text on the clipboard
  too, for other apps. Text copied from another app pastes as a new text
  box in the middle of the page. While typing in a text box, Ctrl+C and
  Ctrl+V work on the text as always.
- **Ctrl+drag copies** (Cmd+drag on a Mac): the original stays put and a
  copy moves, as one undo step. A Ctrl+click without a drag still picks one
  object inside a group, as before. (Alt stays "no snapping for this drag".)
- Fixed: changing a shape's fill, outline or outline width in Look showed an
  error and didn’t redraw the page until the next change.

## 0.6.1 - 2026-10-06

- **Guides find the middle.** A guide dragged near the middle of the page
  catches it from further away, and while you drag, a pink line with a
  label says what it lines up with: "Middle of the page", "Middle of the
  margins", "Margin" or "Page edge". Shapes and boxes you move get the same
  labels. The middle of the margins is a new snapping point too (it differs
  from the page's middle when the margins aren't even). Alt (Option) still
  gives a free drag.
- **Quick guides** in the units, grid and guides panel: Middle, Thirds,
  Quarters, Tri-fold (the page's width in three equal panels) and Half-fold.
  Each adds to the guides you have, never doubling one, and is one undo step.
- **Zooming zooms the page, not the web page:** Ctrl (Cmd on a Mac) + scroll
  wheel and a trackpad pinch zoom the page around the pointer, in every
  browser (Safari's own trackpad gestures included). Plain scrolling still
  scrolls. The browser's own zoom still works everywhere else.
- **Touch screens:** two fingers pinch to zoom and slide to move around. One
  finger on the page draws, moves and picks things (before, the browser
  could take a one-finger drag as scrolling and stop it halfway); one finger
  on the grey around the page slides it. A second finger landing undoes
  whatever the first had started, so a pinch never moves anything.

## 0.6.0 - 2026-10-06 (phase 1, milestone 5: accessibility tools and type)

- **Centimetres.** A Units choice for every measurement in DSKEDTR:
  inches, centimetres, millimetres or points. It is in Page setup and in
  the units, grid and guides panel (the arrow beside Guides). The rulers,
  the Inspector's position and size, Page setup, margins, guides and column
  gaps all follow it; switching converts any number you were typing. It
  starts in inches for US English and in centimetres everywhere else, and
  is remembered in this browser. (Documents still store points, so nothing
  in a document changes when you switch.)
- **Styles: how each role looks.** While typing, the Paragraph section shows
  the style of the paragraph's role (Heading 1, Heading 2, Body, Caption):
  size, weight, line spacing, letter spacing, kerning on or off, space
  before and after, alignment (left, centre, right, justified) and colour.
  A change applies to every paragraph with that role in the document, and
  only changes its look, never what it means to a screen reader. Each style
  shows its contrast on white paper as you pick a colour. Reset this style
  puts it back. Styles are saved in projects (and checked when opened), and
  the PDF follows them exactly, letter for letter.
- **The Accessibility tab**, beside the Inspector, and a top-bar button that
  shows how many problems there are. It checks again by itself a moment
  after every change, and lists, most serious first: a missing document
  title; pictures and shapes without alt text; low contrast, measured from
  the page itself (so text over shapes and photos is checked too) against
  WCAG's 4.5:1, or 3:1 for large text; text that doesn't fit; text under 9
  pt; justified text (a tip); missing or skipped headings (tips); pictures
  that will print blurry; things running off the page; and empty picture
  frames (a tip). Each has a "Go to it" or "Fix" button that goes to the
  page, picks the object and opens the right Inspector field.
- **See the page as someone else does:** red-blind, green-blind, blue-blind,
  no colour, or blurred (low vision). It is a preview on the desk only,
  with a banner and a Stop button; exports never change.
- **Export's "Before you share it" list** is now the checker's list (its
  problems, not its tips).
- **The units, grid and guides panel no longer gets in the way:** on a wide
  screen it sits over the right-hand column, and it stays open while you
  drag guides on the page; its X, the arrow or Escape closes it.
- Fixed: on phones, the filmstrip and the side panel could slide under the
  page; now the whole window scrolls and each part keeps its full height.
- Not yet: styles for words inside a paragraph (bold or a colour for one
  word) and kerning between two chosen letters. Both need the text to
  carry formatting per letter, which is the next big change to the text
  engine.

## 0.5.1 - 2026-10-06

- **Rulers, grid, guides and snapping are in the top bar** now, since they
  are about the whole document, not what is picked. Four toggle buttons
  (filled when on): Rulers, Grid, Guides and Snap. The small arrow beside
  Guides opens a panel with the grid's spacing (1/8, 1/4, 1/2 or 1 inch, 5
  mm or 1 cm) and everything the Guides section of the Inspector had (add a
  guide, exact positions, column guides, Remove all). That section is gone
  from the Inspector.
- **Rulers** along the top and left of the page, in inches from the page's
  top-left corner. They mark where the pointer is and the extent of what is
  picked. **Drag out of a ruler onto the page to make a guide** (from the
  top ruler an across guide, from the left one an up-and-down guide); let
  go off the page and no guide is made.
- **A grid** on the page (never printed), with a darker line every inch (or
  cm). With Snap on, things and guides snap to the grid, unless a page edge,
  margin, guide or other object is even closer.
- **Snap** is one switch for all snapping (it was always on before, and the
  Guides section had its own "Snap to guides"). Alt (Option) while
  dragging still gives one free drag.
- Keys: Alt+Shift+R rulers, Ctrl+' grid, Ctrl+; guides, Ctrl+Shift+; snap.
- These four are view settings, remembered in this browser, not part of the
  document: switching them is no longer an undo step, and they no longer
  count as unsaved work. The guides themselves are still saved with the
  document. (Projects saved by 0.5.0 still open; their old show/snap
  settings are simply ignored.)

## 0.5.0 - 2026-10-06 (phase 1, milestone 4: files and the suite)

- **Save project** (the disk button, Ctrl+Shift+S): the whole document in a
  .dskedtr file, pictures inside, so it opens again exactly as it was.
  **Open** (the folder button, Ctrl+O, or drop the file anywhere in the
  window) brings it back. Opening is careful: the file is read as data and
  the document rebuilt from it field by field, keeping only what DSKEDTR
  knows and checking every number, colour, name and piece of text; each
  picture must really be a JPEG or PNG, at most 8000 pixels a side (checked
  before it is decoded), that decodes, or it is left out.
- **Export** (the green button, Ctrl+S): a PDF of every page, or a PNG
  picture of the page showing (96, 150 or 300 pixels per inch). The PDF has
  each page at its real size, text as real text in the document's own font
  (embedded, so it can be selected, searched and copied, with every letter
  exactly where the page shows it), shapes and merged shapes as sharp
  outlines, pictures at full resolution, and the document's title and
  language. Before you export, the Export box points out text that doesn't
  fit, pictures or shapes still missing alt text, and a missing title. Not
  yet: a tagged PDF (headings, reading order and alt text for screen
  readers inside the PDF); that is planned.
- **New document** (the page-with-a-plus button): an empty Letter page. It
  asks first when there is unsaved work.
- **The splash** when DSKEDTR opens, as in the other apps: New document,
  Pick a size (opens Page setup), Open a project, or Explore the sample,
  with the rest of the family underneath.
- **Crash backups:** while there is unsaved work, a copy is kept in this
  browser a few seconds after each change. Saving or exporting removes it.
  If the tab closes some other way (a crash, a closed laptop), the next
  start offers "Pick up where you left off", and a backup button appears in
  the top bar. A backup is opened with the same checks as any file.
- **The full help panel:** Keyboard shortcuts, Getting started (a newsletter
  from start to finish), About (privacy, the libraries and their licences,
  credits), Changelog and More apps. The DSKEDTR mark in the top bar opens
  More apps; the version shows beside the name.
- **Install as an app** (the Install button, when the browser offers it),
  with its own icons; it then opens with no internet. Installed, a .dskedtr
  file can be opened with DSKEDTR from the computer's files. The splash
  checks for a newer version.
- Messages now show on screen too (they were only read out to screen
  readers): a picture that can't be added, a file that can't be opened,
  "Saved...". Page setup says what is wrong inside its own box.
- Fixed: Page setup would not apply A4, A5 or a custom size whose inches
  aren't a multiple of 1/8 (the browser's own check refused them without
  saying why). Named sizes are now also kept exactly (A4 is 595.28 x 841.89
  points, not rounded through inches).
- DSKEDTR is in the shared block's list of apps, marked as not shown yet,
  so the other apps don't list it until it is ready.

## 0.4.1 - 2026-10-06

- **The sample now has pictures** (page 2), so pictures can be tried without
  adding a file: an original illustration of the outdoor concert (drawn by
  the app itself as it starts, so nothing is downloaded and the one-file
  edition stays one file), with its alt text and a place in the reading
  order; and an empty round frame with an outline, a placeholder for "Book
  fair photo (to come)". Double-click the illustration to crop it; pick it
  to try Fill, Show it all, Centre, the size slider and the frame shape.
- Fixed: an empty ellipse frame's cross ran past its edge; it now stops at
  the ellipse.

## 0.4.0 - 2026-10-06 (phase 1, milestone 3: pictures and Merge Shapes)

- **Pictures.** A Picture tool on the rail (F): click on the page to add a
  picture there, or drag to draw a frame first. Pictures can also be
  dropped on the page (dropped on a frame, they fill it) or pasted (a paste
  fills a picked empty frame, otherwise it adds a new picture). From the
  keyboard: pick the tool, then Enter. JPEG, PNG, GIF, WebP, AVIF and BMP,
  up to 40 MB.
- **Privacy:** every picture is decoded and redrawn as it comes in, and only
  the redrawn copy is kept, so hidden data in the file (a phone photo's GPS
  location, camera details) is left behind. Nothing leaves the browser.
  Huge pictures are kept at most 4000 pixels on the long side.
- **Alt text, right away.** A small "Describe this picture" box opens the
  moment a picture lands: Save, It's decoration, or Later (the Meaning
  heading keeps saying "needs alt text" until it has some). A picture with
  alt text joins the page's reading order.
- **Picture frames,** rectangle or ellipse. An empty frame is a pale
  placeholder with a cross that never prints; double-click it (or Enter)
  to choose its picture.
- **Cropping:** double-click a picture (or Enter, or the Crop button). The
  whole picture shows faintly around the frame: drag to move it inside the
  frame, drag its corners to size it, arrow keys to nudge; Escape or Enter
  when done. Buttons: Fill frame, Show it all, Centre, and a size slider.
  Resizing a frame keeps a filled or fitted picture filling or fitting it.
- **A blurry-print warning** when a picture will print under 150 pixels per
  inch at its size, on the Picture heading too. New pictures start no
  bigger than 3 inches and never below 150 pixels per inch.
- **Replace picture** keeps the frame, its place and shape, then asks you
  to check the alt text still fits.
- **Merge Shapes:** Union, Combine, Fragment, Intersect and Subtract, as in
  PowerPoint and VCTREDTR (same icons and Alt+Shift+U/C/F/I/S shortcuts,
  same Paper.js engine), in Arrange. Rectangles, ellipses and earlier
  merged shapes can be merged; the first one picked gives its look (each
  Fragment piece takes the look of the shape on top there). The result is
  a merged shape you can move, resize, turn, fill, outline, merge again and
  give alt text. Clicks only pick it where it really is, not in the empty
  corners of its box.
- The one-file edition now carries Paper.js too (0.67 MB).

Known limits:

- Pictures aren't saved anywhere yet: project files and backups come in
  milestone 4.
- Text doesn't wrap around pictures yet (phase 2).
- Shaped picture frames (a photo in a star) didn't make this milestone.

## 0.3.2 - 2026-10-06

- **Undo and Redo in the top bar,** where VCTREDTR, IMGEDTR and 3DEDTR have
  them, greyed out when there is nothing to undo or redo. Pressing them
  with the mouse keeps the cursor in the story you were typing in.
- The zoom buttons' tooltips now show their real shortcuts (Ctrl/Cmd + =,
  -, 0), and zoom sits next to Undo and Redo on the left.
- Fixed: deleting a text box (with Delete or the Arrange button) failed
  part-way in 0.2.0 to 0.3.1 when naming it for screen readers: the box was
  gone but an error stopped the announcement.

## 0.3.1 - 2026-10-06 (a tidier Inspector, and guides)

- **Every Inspector section folds,** and they **start folded**: you see a
  short list of headings and open what you need. Sections you open stay
  open next time (remembered in this browser), as in 3DEDTR. Headings are
  full-width buttons 44 px tall, easy to hit with a finger. On a heading,
  Up/Down/Home/End move between headings; Alt+Page Down / Alt+Page Up jump
  between headings from anywhere in the Inspector.
- **Folded headings still warn:** Story says "doesn't fit" and Meaning says
  "needs alt text" right on the heading.
- **Arrange is compact:** small captioned groups of icon buttons, split by
  thin rules. Align (six icons in one row, with "Align to" beside its
  label), Space evenly and Order side by side, then Group and Copy and
  remove. Every icon has a name for screen readers and a tooltip with its
  shortcut.
- **Look and Meaning** are now two sections, so alt text has its own place.
- **Guides:** lines to line things up against, the same on every page and
  never printed (teal). Add one up-and-down or across, or add column guides
  inside the margins (choose the number of columns and the gap). Type an
  exact position in the Guides list, remove one with its X button, or drag
  a guide on the page with the Select tool (drag it off the page to remove
  it). Objects snap to guides; "Show guides" and "Snap to guides" turn them
  off. The sample has guides at its column edges. Undo covers all of it.
- Clicking on the page takes focus out of an Inspector field, so Ctrl+Z
  and Delete act on the page.

## 0.3.0 - 2026-10-06 (phase 1, milestone 2: pages and layers)

- **Pages.** One page at a time on the desk, with a **filmstrip** along the
  bottom: live thumbnails, page numbers, and a red dot on any page with
  text that doesn't fit. Click a thumbnail, or use Left/Right in the strip
  (Home/End for the ends); Alt+Left/Right or drag moves a page. Buttons add
  a page after this one, duplicate it (text boxes keep the text they show,
  unlinked) or delete it. Page Up/Page Down on the page go back and forth.
- **Stories run across pages.** The sample's main story now continues on
  page 2. Typing or arrowing past the end of a box follows the text onto
  the next page, and "to p. 2" / "from p. 1" labels mark the jumps. Boxes
  on any page can be linked (the "Continues in" list names the page).
- **Page Setup** (Inspector, with nothing picked): size (Letter, Legal,
  Tabloid, Half Letter, A4, A5 or custom), orientation and margins, for
  every page. When the size changes, everything **stays where it is**,
  lined up to the corner, edge or centre you pick in a 3 by 3 grid. Or
  choose to stretch boxes and shapes to fit (text keeps its size). It says
  how many objects ended up partly off the page.
- **Layers list** (an ARIA tree, front-most first): Up/Down pick, Right/Left
  open and close groups, F2 or double-click renames, H hides, L locks,
  Delete deletes, Alt+Up/Down moves forward and backward, Enter types in a
  text box. Eye and lock buttons for the mouse. This is the keyboard way to
  reach every object.
- **Groups:** Ctrl/Cmd+G and Ctrl/Cmd+Shift+G (and buttons in Arrange).
  Clicking any member picks the group; Ctrl/Cmd+click picks just one.
  Align and Space evenly treat a group as one object. The sample's sidebar
  is a group.
- **Hide and lock.** Hidden objects aren't drawn or read; locked ones can't
  be picked on the page or moved, but their text can still be edited.
- **Rotation:** a rotate handle above a picked object (Shift: 15 degree
  steps) and a Rotation field. Turned text boxes still take clicks,
  selection and typing; resizing a turned object moves the edges the way
  they look.
- **Reading order per page,** with the heading naming the page. A story is
  read on the page where it starts. Tab moves through the stories page by
  page.
- The Layers and Reading order sections fold away and stay folded.

Known limits:

- Lines don't rotate (drag their ends instead).
- Resizing several objects at once when some are turned is approximate.
- Grouping is one level deep (no groups inside groups).

## 0.2.0 - 2026-10-06 (phase 1, milestone 1: objects)

- **Inspector no longer jumps.** The lines that change length (the box
  note, the story line, "All the text fits") always keep room for two lines.
- **Tools on the rail**, with VCTREDTR's letters: Select (V), Text box (T),
  Rectangle (R), Ellipse (O), Line (L). Reading order moved to N.
- **Draw** text boxes, rectangles, ellipses and lines by dragging (Shift:
  square, circle, 45 degree line). A click without a drag makes a
  default-size one. From the keyboard: pick a tool, then Enter on the page
  adds one in the middle. A new text box starts typing at once.
- **Select tool:** click to pick, Shift+click to add or remove, drag on
  empty page to pick everything the box touches, Ctrl/Cmd+A for all. Drag
  to move (Shift: straight), drag a handle to resize (Shift on a corner:
  keep the shape), drag a line's ends. Arrow keys move 1 pt (Shift: 10 pt).
  Double-click a text box (or Enter) to type in it; Escape while typing
  picks the box.
- **Snapping** to the page edges and centre, the margins and other objects'
  edges and centres, with pink guide lines. Hold Alt to turn it off for one
  drag.
- **Linking text boxes:** click a box's out-port (the square on its right
  edge), then click an empty box. Or use "Continues in" in the Inspector,
  which also works from the keyboard. "Stop the flow here" ends a chain;
  the text after it returns to the overflow.
- **Arrange:** align edges, centres and middles (to the selection, the
  margins or the page), space three or more evenly, to front, forward,
  backward, to back, duplicate (Ctrl/Cmd+D), delete. Deleting a box in a
  chain keeps its text in the story.
- **Shapes and lines** have fill, outline colour (picker or hex code) and
  outline width. Each is either decoration (screen readers skip it) or has
  alt text; one with alt text joins the reading order.
- **Document title and language** in the Inspector when nothing is picked.
- **Margin guides** (blue, never printed).
- Undo and redo cover all of it.

Known limits:

- No rotation yet.
- From the keyboard, objects are picked by Escape from a story's text or
  Ctrl/Cmd+A. The layers list (next milestone) will reach any object.
- Ports and handles can crowd each other on very small boxes.

## 0.1.0 - 2026-10-06 (phase 0: the text engine test)

The first piece of DSKEDTR: a one-page test of the text engine, before the
rest of the app is built on it.

- **Text that flows between linked boxes.** The sample newsletter's main
  story runs through two linked text boxes. Our own line breaking, using the
  font's real letter widths and kerning (opentype.js), decides what fits.
- **Overflow mark.** When a story doesn't fit, its last box turns red with a
  red "+" mark, the Inspector says how many words are left over, and screen
  readers hear it once.
- **Typing through a real, invisible text box.** Each story lives in a
  hidden textarea, so typing, accents, other-language input (IMEs), copy
  and paste, Select All, word-by-word moves and screen readers all use the
  browser's own text handling. The page draws the result as vector shapes.
- **Cursor and selection drawn on the page:** click, Shift+click, drag,
  double-click a word, triple-click a paragraph. Up/Down, Home/End and Page
  Up/Down follow the lines on the page, across boxes, remembering the
  column. Cmd+Left/Right on a Mac go to the line's ends.
- **Paragraph roles:** Heading 1, Heading 2, Body, Caption, from the
  Inspector or Ctrl+Alt (Cmd+Option) + 1 / 2 / 0 / 9. Enter after a heading
  starts a Body paragraph; Enter at the start of a heading keeps both as
  headings.
- **Reading order for page 1.** Automatic (top to bottom, then left to
  right) until changed. Change it in the Inspector list (Up/Down to pick,
  Alt+Up/Down to move, drag, or the Move buttons) or with the Reading order
  tool (click items on the page in order). Tab moves between stories in
  reading order. Decoration (the rule and the sidebar background) is listed
  as not read.
- **Undo and redo** for typing (grouped), roles, reading order and box
  sizes: Ctrl/Cmd+Z, Ctrl/Cmd+Shift+Z, Ctrl+Y, and the browser's Edit menu.
- **Box position and size** in the Inspector, in inches, for testing the
  flow.
- Zoom, Space+drag to slide the page, light and dark mode, a short Help
  (? or F1), phone layout.
- Two editions, like VCTREDTR: `index-online.html` (the source) and
  `index.html`, the one-file edition made by `build-offline.py`.

Known limits in this test:

- Letters the font doesn't have (Japanese, emoji) show as empty boxes. A
  fallback font is needed later.
- No spell check marks: the browser can only draw them in a visible text
  box. Spell check needs its own word list later.
- Copy and paste are plain text. The right-click menu on the page is the
  browser's, so it can't paste into a story.
- Layout is redone in full on every keystroke (about 16 ms for this page in
  testing). Fine for a page; a long newsletter will need layout that only
  redoes what changed.
- A heading can be left alone at the bottom of a box (no "keep with next"
  yet).

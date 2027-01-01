# Changelog

## 2.31.3

- Rebuilt with updated system software (no change to EBaC itself):
  - Home Assistant base image 3.24-2026.11.1 -> 3.24-2026.12.0

## 2.31.2

- **EBaC 2.5.1.** The same program as 2.5.0, with a new release number:
  EBaC's number now goes up whenever it's built differently (a new
  compiler, library or base image), not only when its code changes, so no
  two releases share a number. The browser version's update to Emscripten
  7.0.5 and xterm.js 6.0.0 is the first such release.

## 2.31.1

- Built from the same EBaC commit as the browser version again. The
  browser version is now built with Emscripten 7.0.5 and the newest
  terminal libraries, checked each month from now on. EBaC itself is
  unchanged (still **2.5.0**).

## 2.31.0

- **Books, not only Bibles, from Project Gutenberg** (**A**, then **P**):
  five of its most read, which number their chapters but not their
  verses: Alice's Adventures in Wonderland (11, `ALICE-PG`), A Christmas
  Carol (46, `CAROL-PG`), Dracula (345, `DRACULA-PG`), Pride and Prejudice
  (1342, `PRIDE-PG`) and Moby-Dick (2701, `MOBYDICK-PG`).
- Each paragraph is a verse, so `Dracula 3:12` is chapter 3's twelfth
  paragraph, and searching, reading and voice work as for any
  translation. Each chapter's heading and title come before its verse 1;
  what comes before chapter 1 (title page, preface, contents) is kept as
  chapter 0; poems and letters keep their lines; illustrations' captions
  are notes.
- A reference to a book whose name starts with "The" now finds it.
- EBaC itself is now **2.5.0**.

## 2.30.1

- EBaC itself is now **2.4.0** (it said 2.3.4 since November, through
  several releases with new features). From now on its own number goes
  up with each release that changes the program, so the number shown on
  its Information screen, and when you ask "what version of EBaC is
  this?", tells you whether you are up to date.

## 2.30.0

- **A fourth place to add from: W)ayback Machine** (**A**, then **W**):
  texts from web sites now gone, as the Internet Archive keeps them. The
  first is the LOLCat Bible Translation Project (`LOLCAT-WB`), the whole
  Bible in lolcat, written by its readers on lolcatbible.com (2007-2010),
  under the GNU Free Documentation License 1.2.
- The archive is slow, and asks to be asked slowly, so a text is added **a
  part at a time**: a sample of four chapters (under a minute), the books
  or chapters you type (`genesis, psalms 23`), or all the rest (about two
  hours). Each part is added to what you have; a download stopped part way
  goes on from there the next time. Chapters not downloaded yet, or never
  translated on the site, are there with their verses empty, so every
  reference has its place.
- Everything that is text is kept: headings, and picture captions and
  other words as notes (which voice leaves out).

## 2.29.0

- **Three more texts from Project Gutenberg** (**A**, then **P**):
  - **2100**: the Bible in Swedish (`SVB-PG`, Bibeln, Gamla och Nya
    Testamentet).
  - **2143**: the New Testament in Danish (`DNT-PG`, Bibelen, Det nye
    Testamente).
  - **64440**: the New Testament and the Psalms in Low German, in Johann
    Bugenhagen's translation (`PLATTNT-PG`).
- They are read by one set of rules for texts whose verses are numbered
  at the start of their lines, described for each text, so that more can
  be added without a program of their own. Verses keep the numbers they
  are printed with: a verse a translation leaves out stays an empty verse,
  so the verses after it are found by their own numbers, and a misprinted
  number stays as printed, in its place.
- The list of texts on **P**'s screen is now in order of ebook number.

## 2.28.1

- Rebuilt with updated system software (no change to EBaC itself):
  - zlib 1.3.2-r1 -> 1.4-r0
  - openssl 3.5.9-r0 -> 3.5.10-r0
  - Home Assistant base image 3.24-2026.10.3 -> 3.24-2026.11.1

## 2.28.0

- **A beep for what can't be done**, the screen left as it is:
  - **.** (or a short swipe up) at the end of the Bible beeps, as space
    does, rather than saying "Error! Can't advance one verse".
  - Going on past the end of the search results, or back before their
    beginning, beeps, rather than showing a nearly empty screen or the
    first screen again.
  - On the list of translations, a number that isn't on it beeps and
    lets you try again, rather than going back to the main menu.
  - On the main menu and the Add menu, a swipe up or down beeps rather
    than doing nothing; a swipe sideways goes back from the Add menu.
- Any other key EBaC doesn't use still brings up the screen's help.

## 2.27.1

- **The mouse's wheel faster still** on a passage, when turned quickly;
  one notch still goes on just one verse.

## 2.27.0

- **The mouse's wheel goes faster when turned fast.** On a passage, a
  wheel turned quickly kept only its first notch or two; now each notch
  goes on a verse, while one notch still goes just one.
- **A hand where a click does something.** With a mouse, the pointer
  turns into a hand over a choice that a click would make, as over a
  link.
- **A blank row under "Main Menu"**, so clicking the heading no longer
  brings up the list of translations.

## 2.26.0

- **The Song of Songs' speakers are set apart.** Translations that name
  who speaks ("Young Woman", "Young Man" in the New Living Translation;
  "Beloved", "Lover" in the World English Bible; "She", "He" in the
  NIV) ran the names into the verses as plain words. Now each is on a
  line of its own with **===** in the margin, and voice doesn't say it.
  Found as a translation is added, in any language.
- **Psalm 119's letters** (Aleph, Beth...) are marked **===** too, as
  headings, rather than **---** as notes.
- A translation you added before this keeps its old layout until you
  remove it and add it again.

## 2.25.0

- **The beep, the flash and the buzz can each be turned off**, in the
  app's Configuration tab: **Beep**, **Flash the screen** and
  **Vibrate**. All three are on unless you turn them off: the beep could
  wake someone asleep nearby, and a flash could harm someone with
  photosensitive epilepsy.

## 2.24.0

- **The bell is heard, and seen.** Where EBaC beeps (nowhere to go, as
  at Genesis 1:1, or no room for another key), the page now plays a
  short beep, turns the screen white for a moment, and on a phone that
  can, buzzes briefly. Before, nothing happened. The sound needs a key
  or a tap on the page first, as browsers require.

## 2.23.0

- **Text uses the screen's last column.** Verses wrapped one column
  short, leaving the last column always empty (the left one in Hebrew
  and other right-to-left languages); now lines reach the edge.
- **No row left empty at the bottom** of a passage when the next verse
  would just fit: a verse ending with a space, its last line exactly
  full, was counted a line taller than it is.

## 2.22.2

- **LARGER and smaller on the main menu** can be clicked or tapped: the
  word itself, the space around it, or half a row above or below makes
  the letters larger or smaller, as F and f do, without bringing up the
  keyboard.

## 2.22.1

- **A spinner while the names of the languages are downloaded**, the
  first time the translations of thiagobodruk/bible or
  scrollmapper/bible_databases are listed: it could take a while on a
  slow computer, with nothing moving.

## 2.22.0

- **The mouse's wheel, slower.** On a passage, a notch of the wheel
  goes on (or back) one verse, not four or more. On the search
  results, it goes a screen on or back, rather than bringing up the
  help; two or three notches turned a little are still one screen, so
  no results go by unseen. Turning it longer goes on.
- **. and , on the search results** go a screen on and back, as n and p
  do, and as they go a verse on the passage.
- **Clicks on a menu's words** are no longer missed when the mouse
  moves a little as it clicks.

## 2.21.0

- **The Hebrew letters in Psalm 119, on lines of their own.** Many
  translations print the Hebrew letter that begins each stanza of
  Psalm 119 as a word in the verse ("...with all their hearts. Beth").
  It now has its own line, with "---" in the margin, as other notes do,
  so it can't be mistaken for the verse's words; Aleph comes before
  119:1. The same in the other acrostics, where a translation marks
  them (Lamentations, Proverbs 31, and several psalms). A translation
  added before keeps its old text until you remove it and add it again.

## 2.20.3

- **Asking for another Project Gutenberg ebook.** For an ebook EBaC
  can't add yet, it now gives the address of a form on GitHub for
  asking, with the ebook's number already filled in.

## 2.20.2

- **The spinner in every long step**, not only while downloading: while
  a new translation's text is read, its books written and its index
  built, too, so no step looks stuck on a slow device.

## 2.20.1

- **A spinner while a download waits.** When adding a translation (**A**),
  a slow download no longer looks stuck: a \ | / - turns in one place
  where the cursor is until it is done, then disappears.

## 2.20.0

- **Larger or smaller text.** On the main menu, **F** makes the text a
  pixel larger and **f** a pixel smaller. Pinch to do the same on any
  screen (fingers apart: larger; together: smaller), or, with a mouse,
  turn the wheel on the main menu (up: larger). Each is gentle on
  purpose: a pinch or a notch of the wheel is a small step, so a big
  change takes several. The screen refits to the new size, and your
  browser keeps it for next time.
- **The Information screens** list where translations come from
  (thiagobodruk/bible, scrollmapper/bible_databases and Project
  Gutenberg) and, among the platforms, the Home Assistant voice
  integration and web browsers. Blank lines are left out only when the
  screen is too short to show them.
- **The Add menu** reads T)hiagoBodruk and S)crollMapper, so the letter
  to press shows as a capital.

## 2.19.2

- **Project Gutenberg's texts from its mirror first.** P under A, and
  voice, now download the text from Gutenberg's own mirror,
  gutenberg.pglaf.org (the same file, byte for byte), and from
  www.gutenberg.org only if the mirror can't be reached: Gutenberg says
  its website is for people reading it, not programs. The ebook's page
  (title, last update, copyright status) is still read from
  www.gutenberg.org, the only place it is.

## 2.19.1

- **Project Gutenberg's texts from its mirror while its site is down.**
  When www.gutenberg.org can't be reached (as since November 16), P
  under A, and voice, download the text from Gutenberg's mirror,
  gutenberg.pglaf.org: the same file, byte for byte, and EBaC says so.
  (Its page can't be read meanwhile, so the license is read from the
  text, as before when the page couldn't be read.)

## 2.19.0

- **Adding a translation is EBaC's own now.** A on the main menu (T, S
  or P) no longer starts a shell script: the importer is part of EBaC
  itself, written in C, the same for every place EBaC runs, its web
  page too. What you see and what it adds are the same as before,
  checked byte for byte against the scripts for every translation each
  place offers, and screen by screen. Voice (adding and removing
  translations) uses it too. The scripts (add-thiagobodruk.sh,
  add-scrollmapper.sh, add-gutenberg.sh, importer.sh) are gone, and
  their links are removed from the app's folder.
- **Adding shows each step as it starts**, and keys pressed while it
  works no longer pass over "Press any key".
- **After adding, EBaC reads the new translation.** It showed the new
  one's name, but read the one shown before (View then stopped).
- **Project Gutenberg**: an ebook number typed with a leading 0 (017) is
  read as 17 (the script read it as 15); renaming a text added before
  its name had -PG says its new name.

## 2.18.2

- **The search screen fits a phone.** Its help was laid out for 80
  columns: on a phone its lines wrapped, and with the keyboard up it was
  taller than the screen, so its first lines scrolled away as you typed.
  Now it is in one column on a narrow screen (two, as before, where they
  fit), and shows only what fits above the line you type on.
- **A blank search isn't kept in the search history.** Enter on an empty
  search line goes back to the main menu; it was also kept as the newest
  search, so Up showed nothing, and the search before it was one more Up
  away.

## 2.18.1

- **EBaC no longer needs ncurses.** ttyd's web terminal is always xterm,
  so the app now runs bible-xterm, EBaC built with xterm's few terminal
  codes written in (as EBaC in a web browser is), and ncurses is no
  longer installed. Every screen is the same as before but one line of
  the Information screen, "Terminal library: xterm, built in".
- **A resize is noticed at once in every wait for a key**, as EBaC in a
  web browser needed (a phone's keyboard coming or going there); here it
  was already, so nothing seen changes.

## 2.18.0

- **Chapters stand apart.** Reading a passage, each chapter's first
  verse now has a blank line before it, as a paragraph's does (2.17.0):
  its verse 1, or, where a chapter has a summary before verse 1 (the
  Douay-Rheims, `DRC-PG`, marked `===`), before that summary. Not in a
  book's first chapter, below its heading; not at the top of a screen,
  or in a list of verses found. A verse 1 that also starts a paragraph
  (with ¶) gets one blank line, not two. It is counted in what fits on
  a screen.

## 2.17.1

- **Paragraphs marked at a verse's end or within it.** Besides a ¶ at
  the start of a verse (2.17.0), a translation may put it at the end of
  the verse before a paragraph (the American King James Version,
  `AKJV-SM`): a blank line now follows that verse. Or within a verse,
  where a paragraph starts partway (an epistle's closing line in the
  King James Version, Pure Cambridge Edition): the rest of the verse
  starts on a new line, after a blank one. Each is counted in what fits
  on a screen. The ¶ is shown where the text has it; voice doesn't say
  it (with the integration 0.8.8).

## 2.17.0

- **Paragraphs, as on the printed page.** Some translations mark where a
  paragraph begins with a pilcrow, ¶, at the start of the verse (the
  King James Version, Pure Cambridge Edition, `KJVPCE-SM`, has nearly
  3,000). Reading a passage, such a verse now has a blank line before
  it. The blank line is counted in what fits on a screen, so a verse
  that would no longer fit goes to the next one. There is none at the
  top of a screen, below a book's heading, or in a list of verses
  found.

## 2.16.5

- **The importer for scrollmapper/bible_databases is now
  `add-scrollmapper.sh`** (it was `add-translation.sh`), so each of the
  three is named for its source, beside `add-thiagobodruk.sh` and
  `add-gutenberg.sh`. Nothing changes in how translations are added or
  removed; the old name's link in EBaC's folder is removed.

## 2.16.4

- **The page now really uses the whole width of the window from the
  start.** The web terminal sized itself once, then switched to a faster
  way of drawing whose characters measure narrower, and never sized
  itself again: it kept about a tenth fewer columns than the window
  holds, until the window was resized. The page now has it size itself
  again once the first screen is drawn. (2.16.3's change was right, but
  not this.)

## 2.16.3

- **EBaC uses the whole width of the window from the start.** A resize
  just as EBaC started (the web page fitting itself as it connects)
  could be missed, so every page was laid out narrower than the window,
  until the window was resized again. EBaC now asks the window's size
  each time it lays out a page.

## 2.16.2

- **A row of hyphens in a verse is kept**, as the publisher placed it, on
  a line of its own with `---` in the margin; the note after it (John
  7:52 in the New Living Translation) is on the next line, also marked
  `---`. In 2.16.1 the row was dropped, the `---` alone standing for it.
  Voice still leaves both out. Remove and add a translation again for
  this.

## 2.16.1

- **A dash between two words separates them in searches.** In
  "yourself—no prophet" (New Living Translation, John 7:52) neither
  "yourself" nor "no" was found, as the index took them as one word. Now
  an em dash, en dash, or two hyphens (`--`) end a word, as a space does
  (one hyphen still joins: "father-in-law"). The app indexes your added
  translations again when it starts, so this needs nothing from you
  (it takes a little while, once).
- **A row of hyphens in a verse starts a note on a line of its own.** The
  New Living Translation from thiagobodruk/bible has one after John
  7:52, John 8:11 and Mark 16:8, with a note after the first and last.
  It read as part of the verse; now it is a line with `---` in the
  margin, as other notes are, as a printed Bible shows it. A translation
  added before keeps the row in its verse until removed and added again.

## 2.16.0

- **Translations from scrollmapper/bible_databases end in `-SM`**, as
  those from thiagobodruk/bible end in `-TB` and those from Project
  Gutenberg in `-PG`. Every translation you add now says where it came
  from: the part before the dash is the translation's own short name
  (`KJVA` in `KJVA-SM`), and the two letters say which of A's three to
  go back to, to remove or update it. EBaC's own (`AV`) has none.
- Ones you added before keep their old names (such as `WLC`). **A**,
  **S** lists each under that name with "(old name)", where **r**
  removes it; then add it again as `WLC-SM`.
- Short names may now be up to 31 characters (19 before), so the
  longest, `FreOltramare1874-SM`, fits.

## 2.15.7

- **A chapter's heading has `===` in the margin**, where a verse's
  number goes, as a note has `---`: "The history of Cain and Abel." in
  the Douay-Rheims no longer reads as the end of the verse above it.

## 2.15.6

- **Translations keep the source's own characters.** Adding a
  translation no longer turns curly quotes, dashes, the ellipsis or the
  pilcrow into plain ones: the text is as the source has it. A search
  typed with a plain apostrophe still finds every kind (`don't` finds
  `don’t`), and found words are highlighted however they are written.
  Translations added before keep their plain punctuation until removed
  and added again.

## 2.15.5

- **C's line, on a short list, names both ways to choose**: a number
  alone, and d first to start with it from now on ("Number: choose; d,
  number: default (x: back)" on a phone). Before, it named only the second.

## 2.15.4

- **Removing the translation you are reading, then searching, no longer
  stops EBaC.** With the main menu on the screen when it was removed (by
  voice, say), S filled the search line with x's and EBaC stopped with
  "Out of room in string!". Now it goes back to the main menu, which says
  the translation was removed and carries on with another.
- **A search line too long** is refused with a beep, key by key, instead
  of EBaC stopping. The same where a book's name is typed.

## 2.15.3

- **Translations added or removed by someone else are seen at once.**
  Another user, or voice through the EBaC integration, may add or remove a
  translation while you read. **C** now reads the list again each time,
  so it always shows them as they are: one just added is there, one just
  removed isn't, with no need to leave EBaC and start it again.
- **Removing the translation you are reading no longer stops EBaC.**
  Before, EBaC stopped with "Can't Open ... for reading" the next time it
  opened a book. Now it says "The translation ... has been removed, by
  another EBaC or by voice", and carries on with the first translation
  still listed.
- The list of translations is never read half written while it is being
  changed.
- **A** names the second place as GitHub does: **scrollmapper/bible_databases**.

## 2.15.2

- **A book's whole name chooses it**, even where another book's name
  begins with it: `esther` is Esther in the KJVA-TB, which also has a
  longer name beginning "Esther" (`estherg` chooses that one). Before, it
  matched both, and a space or Enter ends a name, so there was nothing
  more to type. The same at the V prompt, after @ in a search, and in a
  reference said to Assist ("Esther 1:1").
- **A name that matches several books lists them**, one to a line, after
  "There is more than one book that matches that name", so you can see
  what more to type: `phil` lists Philippians and Philemon.

## 2.15.1

- **Verses in Japanese and Chinese are shown whole.** EBaC read a verse a
  word at a time, keeping 80 bytes of a word, and these texts have no
  spaces between words: a verse was cut after 26 characters, ending in
  part of the 27th, shown as another character (Genesis 1:2 in JNIV-TB,
  and two verses in three of that translation). The text added was always
  whole, so nothing needs adding again.

## 2.15.0

- **A book can be typed by its short name** in translations from
  thiagobodruk/bible (-TB), wherever a book name is typed (V, @ in a
  search, a reference): `gn` Genesis, `jo` John, `ez` Ezekiel, `1sm`
  1 Samuel. They are the collection's own (from the Portuguese names: `sl`
  Psalms, `ap` Revelation), the same in almost every translation there, in
  Latin letters even where the names are in Japanese or Korean. A -TB
  translation added before this gets them when added again.

## 2.14.0

- **Adding translations by voice from any of the three places**:
  thiagobodruk/bible, scrollmapper's bible_databases, or Project Gutenberg
  (its texts EBaC knows, by ebook number). Which one is the EBaC
  integration's new Source setting (integration 0.8.0 or later). Removing
  by voice uses whichever place the translation came from.

## 2.13.2

- Adding several translations at once: one blank line between them, not two.

## 2.13.1

- **What you type in the lists for adding translations stays on the
  screen** when the list is drawn again, as when the phone's keyboard is
  hidden: before, it vanished from the screen but was still sent with
  Enter.
- After adding or removing more than one translation, each result starts
  at the left margin (the second had a stray indent).

## 2.13.0

- **A third place to add translations from: thiagobodruk/bible on GitHub**
  (A, then T): some 140 Bibles in 85 languages, among them the New
  International Version and the New Living Translation. Their short names
  end in -TB (NIV-TB, NLT-TB, KJVA-TB), so the same Bible from each place
  can be kept side by side. Some, such as the NIV and the NLT, are still
  under copyright: EBaC says so and asks whether you agree, as for every
  translation.
- The Add screen's letters now name each place: **T** (or 1)
  thiagobodruk/bible, **S** (or 2) scrollmapper's bible_databases (was
  G), **P** (or 3) Project Gutenberg.

## 2.12.15

- **Long swipes on a Hebrew search line go the way they point**: a long
  swipe left goes to the line's left end, right to its right end (they
  went to the start and end, which in Hebrew are the other way round).
- On a Hebrew search line, the cursor at the start sits on the first
  letter, as on an English line, and moves one letter at a time.

## 2.12.14

- **Hebrew verses have their reference on the right, in Hebrew letters**,
  as Hebrew Bibles show them: the text right aligned, then chapter and
  verse at the screen's edge, chapter first (Genesis 1:13 is א:יג; 15
  and 16 are טו and טז). Lists of search results keep the reference on
  the left, in Hebrew letters. English verses are unchanged.
- The list of translations uses its short heading in a narrow window
  however few translations there are (the long one wrapped on a phone).

## 2.12.13

- **The list of translations says "(page 1 of 2)"** when it takes more
  than one page, as the lists for adding translations do: with a phone's
  keyboard up, the first page looked like the whole list. Paging (n/p) is
  only offered when there is more than one page.

## 2.12.12

- **The Hebrew name in the Westminster Leningrad Codex is said as tradition
  reads it**, through the EBaC integration's "EBaC voice" (0.7.2 or
  later): אֲדֹנָי (Adonai), or אֱלֹהִים (Elohim) where it has Elohim's
  vowels, with any letter joined to its front kept.

## 2.12.11

- **Assist shows יהוה as the text has it again**, while you still hear
  "Adonai": the change is now made only in what is heard, by the EBaC
  integration's "EBaC voice" (integration 0.7.0 or later; choose it in a
  voice assistant). Without it, the name is spoken as the voice reads it.

## 2.12.10

- **Voice says יהוה as "Adonai"**, the word traditionally read in its
  place. Written with no vowels, the name was read wrongly (a Hebrew
  voice said "yo"). The screen and searching keep the text as it is.

## 2.12.9

- **Fixed: pasting on a phone put the text in twice** ("jesusjesus"), so
  a word copied from a verse and pasted into a search found nothing.
  Pasting with Ctrl+V on a computer wasn't affected.

## 2.12.8

- **Fixed: the mouse wheel did nothing** since 2.12.6. It moves back or
  on by verses again, as before (about six a notch).

## 2.12.7

- **A mouse click goes on from "Press any key"**, as a tap does (the
  Information screen's pages, for one). Before, only a key or a tap did,
  and clicks there were mostly ignored. A click that ends selecting text
  to copy still leaves the screen as it is.

## 2.12.6

- **Fixed: the page could freeze while its size changed quickly**
  (dragging a browser window's edge about, and possibly turning a phone
  or the keyboard coming and going): the screen stopped redrawing, lines
  wrapped, and keys did nothing until the page was reloaded. The page's
  terminal now keeps one line it has scrolled past, not none, which
  avoids a fault in it that this set off.

## 2.12.5

- Nothing new to see: the app now builds its web page, its gestures and
  its start from EBaC's own `docker/` folder, the same files as EBaC's
  new standalone Docker image (for people without Home Assistant), so
  every improvement reaches both. (gestures.js, make-index.sh,
  ebac-setup, ebac-session and ebac-api's scripts moved there.)

## 2.12.4

- **Voice understands "Koran", "Coran" and other ways the Qur'an's name
  is heard**, as well as "Quran". The forms are in a file, `spoken`,
  beside `groups`: a book to a line, more can be added. After updating,
  reload the EBaC integration (or restart Home Assistant) so Assist
  learns them.

## 2.12.3

- **Two more texts from Project Gutenberg** (**A**, then **P**):
  - **8294**, the World English Bible (**WEB-PG**), with its notes in
    {braces} as printed. A search finds a word even when a note is
    joined to it ("God{...}"), and "God created" finds Genesis 1:1.
  - **16955**, the Qur'an in three translations, added as three:
    **YUSUFALI-PG** (Abdullah Yusuf Ali), **PICKTHALL-PG** (Marmaduke
    Pickthall) and **SHAKIR-PG** (Mohammad Habib Shakir). Open EBaC in
    three windows, one in each, to compare them side by side.
    References are as the Qur'an is cited (Qur'an 2:255); each surah's
    name and heading come before its verse 1.
- Voice reads only the text: notes in {braces} are left out, and a
  psalm's title is read without its << >>. "Quran" is understood.

## 2.12.2

- **Notes marked in the Douay-Rheims.** Each of Challoner's notes has
  **---** in the margin on its first line, where a verse's number goes,
  so someone reading aloud sees where the verse ends and the note
  begins. Voice (Assist) now reads only the verse, not its notes. A
  Douay-Rheims added before: press **A**, **P**, **1581** again (it
  replaces the copy you have, though Gutenberg's version is the same).

## 2.12.1

- Docs: **Removing EBaC**. Uninstalling the app deletes the
  translations you added, everyone's search history and its options;
  how to back up first and get them back, and removing the voice
  integration too (whose 0.6.3 raises a repair when the app can't be
  reached). EBaC itself is unchanged.

## 2.12.0

- **The Douay-Rheims Bible from Project Gutenberg.** Press **A**, **P**
  and type **1581** to add it, as **DRC-PG** (GitHub's **DRC** can be
  kept beside it). Unlike GitHub's, it has Challoner's notes, each on
  lines of its own under the verse it explains (searches find them),
  each book's introduction and each chapter's summary before its verse
  1, the psalms' Latin titles, and the edition's appendices (the Prayer
  of Manasses, 3 and 4 Esdras, and more, in their 1600s spelling).
- The **P** screen lists the ebooks EBaC knows.
- Built from EBaC commit `9311b66`.

## 2.11.0

- **One A for adding, from anywhere.** The main menu's **A** now asks
  where to add from: **G** (or **1**) for GitHub's Bible translations,
  as **A** did before, or **P** (or **2**) for Project Gutenberg, which
  was **P** on the main menu (now gone from it). **X** goes back. More
  places can be added there later.
- **Gutenberg texts' names end in -PG**, so the same Bible from both
  places can be kept side by side: the Douay-Rheims from GitHub is
  **DRC**, from Project Gutenberg **DRC-PG**. Your Book of Mormon is
  renamed from **BOM** to **BOM-PG** the next time you press **A**,
  **P** (it keeps its place). If you chose BOM for voice, choose
  BOM-PG under the EBaC integration's **Configure**.
- Built from EBaC commit `01eb514`.

## 2.10.12

- **Hebrew (and any right-to-left translation) is searched right to
  left.** With such a translation chosen, the search line starts at the
  right edge of the screen and grows to the left as you type or paste;
  English words and numbers in it still read left to right. Backspace
  erases the last letter typed, and the arrow keys move the way they
  point.
- **Copying Hebrew from the screen works.** Text you highlight is put
  on the clipboard in reading order (before, its letters came out
  backwards), so pasting it into a search finds it.
- Punctuation at the ends of a search word, such as a period or the
  Hebrew sof pasuq copied along with it, is ignored.
- Built from EBaC commit `cbe50f1`.

## 2.10.11

- **Backspace keeps working after pasting** (on the search line, say)
  with a phone's keyboard: after a few, it seemed to stop, as the
  keyboard was deleting text it thought was still in its typing box.
  Now each Backspace erases one letter, with any vowel points on it
  (Hebrew too).

## 2.10.10

- In **A**'s lists of languages and translations, paging back with
  **p** after the keyboard came or went no longer shows a row 0: each
  page starts where it should for the screen's size.
- Built from EBaC commit `185c227`.

## 2.10.9

- **Screens fit above the phone's keyboard.** On phones where the
  keyboard is drawn over the page instead of making it smaller (the
  Home Assistant app on Android), EBaC was still told the full height,
  so the bottom of a screen, such as the list of languages under **A**,
  was hidden behind the keyboard, and a second page could seem blank.
  Now the terminal is made only as tall as the part of the page above
  the keyboard, and every screen is drawn to fit; when the keyboard is
  hidden, it is the full height again.

## 2.10.8

- The **Troubleshooting box** also shows the terminal's size (rows and
  columns) each time it changes, and which screen EBaC is on, to track
  down screens that don't fit above the phone's keyboard.

## 2.10.7

- **P no longer adds the same version twice.** It now recognizes the
  version you have by the file's fingerprint, its size and date, or the
  date on its Gutenberg page, before downloading; and, if none of
  those can tell, by comparing the downloaded text with yours, adding
  nothing if they match. (Remove and add the Book of Mormon once more
  so its copy records all of these.)
- Reading the ebook's page on gutenberg.org is more forgiving of how
  the page is laid out, and if it still can't be used, P says why.
- Built from EBaC commit `a3e05b7`.

## 2.10.6

- The free-space check before adding now looks at both places a text
  goes: where it is first downloaded, and where translations are kept.
- The "Allow voice to add translations" option no longer warns about
  filling the disk, since adding can't.
- Built from EBaC commit `344fb97`.

## 2.10.5

- **P (Project Gutenberg) asks before it downloads.** It reads the
  ebook's small page on gutenberg.org first, shows the title, when it
  was last updated and its copyright status, and asks whether you agree
  to the license; the book itself is downloaded only after you say yes
  (and only if it isn't the version you already have, and there's
  room).
- Built from EBaC commit `5c5560f`.

## 2.10.4

- **The disk can't be filled by adding translations.** Adding (in the
  app, from Project Gutenberg, or by voice) stops while less than 1 GB
  is free, with "not enough disk space".
- **The search history no longer grows without end.** It keeps the
  newest few thousand searches, dropping the oldest.
- Removing a Project Gutenberg text (P) takes `r` and digits only.
- Built from EBaC commit `c4e9b0e`.

## 2.10.3

- Rebuilt with updated system software (no change to EBaC itself):
  - Home Assistant base image 3.24-2026.10.1 -> 3.24-2026.10.3

## 2.10.2

- **Right-to-left lines are aligned on the right.** A line that is
  mostly Hebrew, Arabic or another right-to-left script now ends at the
  right edge of the screen, with the spare room on the left, as such
  text is written. English with a Hebrew word in it, or a line half and
  half, stays on the left.
- Built from EBaC commit `c635816`.

## 2.10.1

- **No more empty space after a very long verse.** On the passage
  screen, the last part of a verse taller than the screen is now
  followed by the verses after it, as many as fit, instead of standing
  alone.
- Stepping with `.` onto an empty row no longer leaves part of the
  "Press ? for menu." prompt behind.
- Paging back with p through a very long verse shows the screenful just
  before, even when its start was shown below other verses.
- **Search results:** p goes back to a very long result (shown cut to
  fit) from the screen after it; before, it stayed put.
- Adding a text from Project Gutenberg no longer shows
  "tr: write error: Broken pipe".
- Built from EBaC commit `2f2d47b`.

## 2.10.0

- **Gutenberg texts keep their layout.** The front matter and each
  book's heading and summary are shown as the original lays them out:
  each title line, name and line of contents on its own row, blank lines
  kept, and each paragraph wrapped to your screen. To see it in a text
  you've already added (the Book of Mormon), remove it and add it again:
  P, then r and its number; then P and its number.
- A very long verse that follows others now starts in the room left
  below them, instead of on a screen of its own.
- Built from EBaC commit `6b5f58d`.

## 2.9.2

- **Paging near a very long verse works again.** Around a verse taller
  than the screen (such as the Book of Mormon's introductions, or its
  testimonies on a phone), some keys didn't move or skipped: now n, p,
  `.` and `,` (and the swipes for them) step through it part by part,
  and f and b always go to the next book or the start of this one. Only
  at the very first or last verse is there nowhere to go.
- f now goes to the book after the one at the top of the screen (before,
  a book whose start was showing lower on the screen was skipped).
- Built from EBaC commit `909726f`.

## 2.9.1

- P downloads the ebook straight from Gutenberg
  (https://www.gutenberg.org/ebooks/NUMBER.txt.utf-8), without asking
  Gutendex first, which refused (403).
- Built from EBaC commit `171b688`.

## 2.9.0

- **P asks for the ebook number** (the EBook-No. on its page at
  gutenberg.org: 17 for the Book of Mormon), not an address to paste.
  EBaC finds the address of its plain text from Gutendex, a catalogue of
  Gutenberg's ebooks, then downloads it.
- Built from EBaC commit `8a3bdbe`.

## 2.8.1

- A short swipe left erases a character on P's address line and the
  license question too (it showed ^H there).

## 2.8.0

- **Texts from Project Gutenberg (P on the main menu).** Find a text on
  gutenberg.org, open its "Plain Text UTF-8" file, and paste its
  address: EBaC downloads it, shows its license, and adds it. The first
  it knows is the Book of Mormon (ebook 17, as BOM); others are added
  one at a time. P, then r and a number, removes one.
- Nothing in such a text is left out: its front matter (title page,
  testimonies, contents) comes before chapter 1 of its first book, and
  each book's heading and summary before its verse 1, shown as plain
  text without numbers. Comma (or a swipe down) from 1:1 reaches them.
- A verse taller than the screen is shown a screenful at a time.
- Updating re-indexes the translations you've added (the index program
  changed), which takes a little while at the first start.
- Built from EBaC commit `fb2ad6b`.

## 2.7.2

- **Allow voice to remove translations** checked without **Allow voice to
  add translations**: Home Assistant's Configuration tab can't stop it
  being saved that way, but it does nothing (as before), and now the
  option's description and the app's log say so.

## 2.7.1

- Adding a translation by voice: more reliable in the background.
- Built from EBaC commit `81a261c`.

## 2.7.0

- **Adding and removing translations by voice**, for the EBaC integration
  0.5.0: "add translation LITV", "remove translation LITV". Two new
  options, under **Configuration**, both off unless you check them:
  **Allow voice to add translations** and **Allow voice to remove
  translations**. Anyone who can talk to a voice assistant can use them,
  with no password, so each says its risk. The integration has its own
  checkboxes too, and both must be on. Restart the app after changing
  them.
- A translation added by voice goes at the end of EBaC's list, so EBaC
  here still starts with the same one.
- Voice can also ask for EBaC's version ("what version of EBaC is this?")
  and a translation's license.
- Built from EBaC commit `a5193fc`.

## 2.6.16

- The Information page (**I**) also names the voice integration's
  repository, for help or to report a problem with Assist.
- Built from EBaC commit `ea59f0c`.

## 2.6.15

- **Easier to follow when adding several translations.** A blank line
  now separates each one, so each one's last line shows how it ended.
- Built from EBaC commit `d2f6b38`.

## 2.6.14

- **No needless downloads.** Choosing a translation you've already added
  (**A**) downloads it again only if its text has changed since. If it
  is the same version, EBaC says "you already have this version" and
  changes nothing; to download it again anyway, remove it first (**r**
  and its number), then add it. Translations added before this version
  are downloaded once more, the next time they are chosen, so that their
  version is known from then on.
- Built from EBaC commit `cd8d1a0`.

## 2.6.13

- **Choose the default translation.** On **C**hange, a translation's
  number chooses it for now, as before; **d** and its number (**d** then
  **3**, or **d12** and Enter in a long list) chooses it and makes it
  the default, the one EBaC starts with from then on, for every Home
  Assistant user. The main menu then says "now the default".
- Built from EBaC commit `aa0b56b`.

## 2.6.12

- **Enter by tap or swipe while typing.** Typing a book, chapter or
  verse: with the keyboard up, a tap is Enter, and so is a swipe right
  (a swipe left still erases). Typing a search: with the keyboard up, a
  tap is Enter (swipes still move the cursor and step through earlier
  searches). With the keyboard hidden, a tap brings it up, as before.
- Built from EBaC commit `e454434` (unchanged).

## 2.6.11

- **Exit can be tapped** on the main menu, like every other item.
- Built from EBaC commit `e454434` (unchanged).

## 2.6.10

- Voice: when several verses are read in a row ("read on"), each after
  the first is introduced by its number alone ("15. And he said unto
  them..."), not "Verse 15.", so the reading flows. The first still has
  its whole reference, and a new chapter says "Chapter 4, verse 1."
- Built from EBaC commit `e454434`.

## 2.6.9

- **Swipes when adding translations** (**A**): on the lists of languages
  and of translations, swipe up for the next page and down for the
  previous; swipe left or right for Enter. So type a number, such as 1
  for English, and swipe to choose it; or swipe alone to go back. A
  number half typed is cleared before a page turn. A swipe never
  answers the license question (where swiping up would be "n", no).
- Built from EBaC commit `0b08954`.

## 2.6.8

- For the EBaC integration (0.4.0): a search's results can be gone
  through by voice, as on EBaC's list screen ("result two", "next
  result", "more results", "back to the results"); each result is
  spoken with its whole reference.
- Built from EBaC commit `8254b96`.

## 2.6.7

- The book's name above a passage (such as "2 Corinthians (KJV)") is
  placed to fit the screen: on a phone it no longer wraps onto a second
  line.
- Built from EBaC commit `0ee7888`.

## 2.6.6

- **White on black.** EBaC's screen is now pure white text on a black
  background, for the most contrast (it was light grey on dark grey),
  so small marks such as Hebrew's vowel points are easier to see.
- **Ancient Hebrew** is now listed by name in the list of languages (**A**
  at the main menu), beside Ancient Greek, instead of as "hbo". Its
  texts, such as the Westminster Leningrad Codex (WLC), have the vowel
  points. Other languages Unicode has no name for (Tausug, Central Sama,
  Beaver) are named too, from IANA's registry of language codes. The
  first time **A** is pressed after updating, the names are fetched
  again, which takes a few seconds.
- Built from EBaC commit `a6a68a5`.

## 2.6.5

- A translation's license page address is shown whole, on one line
  (wrapped by the screen), so a double-click selects all of it to copy.
- Turning the phone, or the keyboard coming up, while EBaC asks whether
  you agree to a license no longer repeats the question across the
  screen.
- Built from EBaC commit `9d853d7`.

## 2.6.4

- The list of languages (**A** at the main menu) says it takes one
  language: "Type the number of one language, then Enter." Typing
  several, as the list of translations after it allows, is answered
  "One language at a time: translations come next." (It used to say
  "Not in the list", as if the numbers were wrong.)
- Built from EBaC commit `84b47c2`.

## 2.6.3

- For the EBaC integration: the translations' titles are given whole
  (long ones, and those in Cyrillic, were cut short), so "which
  translation is this?" and "change translation" say them in full.
- Built from EBaC commit `cb2b7a3`.

## 2.6.2

- **Licenses.** Before a translation is added (**A** at the main menu),
  EBaC shows its license, such as "Public Domain", "GPL" or
  "Copyrighted; Free non-commercial distribution", and the address of
  its page at CrossWire, and asks whether you agree to it: **y** adds
  it, **n** skips it. It asks every time, a fresh copy too, since a
  license can change. What was agreed to, and when, is kept in the
  translation's folder (a file named license).
- Built from EBaC commit `3a6bd27`.

## 2.6.1

- ebac-api also lists the numbers it understands ("a hundred and
  nineteen", "cxix"), and books as "1st Samuel" too, for the EBaC
  integration's sentences; a run of verses read aloud says only what is
  new ("Verse 17.", "Chapter 4, verse 1.").
- Built from EBaC commit `0b362fb`.

## 2.6.0

EBaC 2.4, the first step to voice:

- The app now also runs **ebac-api**, which answers in JSON for the
  coming EBaC integration (voice: "Genesis one colon one", "next
  verse"). It is reachable only inside Home Assistant (port 8080 of its
  internal network, not published), and only reads. The app tells Home
  Assistant it is there, so the integration will find it by itself.
- EBaC understands references as they are spoken: "John three
  sixteen", "first Corinthians thirteen four", "Jude three".
- Nothing changes in EBaC's screens.
- Built from EBaC commit `25aebf9`.

## 2.5.3

- This app's repository is now **github.com/neilbrookins/ebac-ha-app**
  (it was ebac-ha), so that it isn't mistaken for an integration. The
  old address still works: Home Assistant keeps finding updates there,
  and there is nothing to change in an existing installation (changing
  it would install the app afresh, without the translations added).
- Built from EBaC commit `92edb86`.

## 2.5.2

- The Information pages (**I** at the main menu) say where to get help
  or report a problem, by opening an issue on GitHub: for the program,
  this app, and the texts it downloads (instead of the old SourceForge
  page). The computers EBaC has run on are listed in the order it was
  ported to them, from 1992, now ending with the Macintosh and Home
  Assistant. Every line fits a phone's screen.
- Built from EBaC commit `d005876`.

## 2.5.1

- The languages now show their names (such as "Español, Spanish"), not
  only codes such as "es".
- The heading of the language and translation lists is two lines, so
  the page number isn't cut off on a phone.
- A translation whose text is missing where EBaC downloads it (the
  Reina Valera Gómez, for one) is now said to be so.
- Built from EBaC commit `7079a04`.

## 2.5.0

EBaC 2.3.2:

- **Translations in every language.** Pressing **A** now lists the
  languages first, each by its own name and its name in English, such
  as "Español, Spanish (4)", English at the top; then that language's
  translations. 140 translations in 56 languages are offered at the
  moment, and new ones appear on their own. The names of the languages
  come from Unicode's language database (fetched the first time, a few
  seconds, then kept).
- Languages often written without spaces between words (Chinese,
  Japanese, Thai) are marked, as searching them works poorly.
- A slip in a text (an unclosed note) no longer stops a translation
  being added.
- The translations you have added are indexed again, once, at the first
  start (a few seconds each).
- Built from EBaC commit `2033f7d`.

## 2.4.1

EBaC 2.3.1:

- **Hebrew reads right to left.** The terminal shows every line from
  left to right, so Hebrew words (such as the name of God in the
  Restored Name King James Version) appeared back to front. Now each
  stretch of Hebrew is turned about as it is shown, leaving the English
  around it as it is; two Hebrew words together change places too,
  numbers keep their order, and vowel points stay with their letters.
  Highlighting follows the letters. (While you type Hebrew on the search
  line, it still shows in the order typed.)
- The translations you have added are indexed again, once, at the first
  start (a few seconds each; the indexes come out the same).
- Built from EBaC commit `9b82a13`.

## 2.4.0

EBaC 2.3: text with letters beyond ASCII (accented letters, Hebrew,
Greek) is handled properly.

- **Words with such letters are found.** Before, the index cut an
  accented letter off the start or end of a word, and left out words of
  Hebrew letters altogether: the Hebrew name of God in the Restored Name
  King James Version (8,227 times) couldn't be searched for. Now it can,
  and is highlighted.
- Capital letters with accents count as small ones, as A to Z always
  have. Accents are matched exactly as you type them.
- On the search line and the book prompt, Backspace and the arrow keys
  take a whole letter, and the cursor stays in step.
- Lines wrap, and book names line up, correctly with such letters.
- Book names of translations you add keep their accented letters.
- The translations you have added are indexed again, once, when the app
  starts after this update (a few seconds each).
- Built from EBaC commit `c4cf5ba`.

## 2.3.0

EBaC 2.2:

- **Groups of books in searches.** `=` and a group's name means every
  book of the group: `faith =nt 0` finds "faith" in the New Testament.
  The groups: `=ot`, `=nt`, `=law`, `=history`, `=poetry`,
  `=majorprophets`, `=minorprophets`, `=gospels`, `=synoptics`, `=paul`,
  `=pastoral`, `=general` and `=john`, and in the King James Version
  with the Apocrypha, `=apocrypha`. Type just enough of the name to be
  unique (`=n`, `=go`); if it could be more than one, EBaC says which.
  Each translation keeps its publisher's arrangement: the Old Testament
  of the Douay-Rheims Bible includes Tobit and the others.
- **Ranges of books**: `=rom..phile` is every book from Romans to
  Philemon.
- An `@` book name that could be more than one book now says which:
  "@1t matches 1Thessalonians and 1Timothy".
- **Change translation**: with a blank line between the translations,
  as on the main menu, when they fit on the screen that way, so each is
  easier to tap (a tap on the blank line next to one chooses it); one
  to a line when they don't. It adapts when the phone is turned.
- Built from EBaC commit `2dde7c9`.

## 2.2.3

- **Numbers for Roman numerals in book names.** Most translations write
  numbered books in Roman numerals (IThessalonians, IIIJohn); you can now
  type the number instead, as in the King James Version: `2th` finds
  IIThessalonians, `3` IIIJohn, and `1m` IMaccabees. The names are shown
  as the translation writes them. This works at the book prompt and in
  `@` searches (`faith @1co 0`), so a search works the same in every
  translation.
- **Shorter swipes turn a page.** In a passage, a swipe up or down of
  about a fifth of the screen now turns a whole screen (it took nearly a
  third before); a shorter one still moves one verse.
- Built from EBaC commit `0fe4aef`.

## 2.2.2

- With keyboards that hold back letters as a word being typed (such as
  the Amazon keyboard on a Fire tablet), each letter now reaches EBaC at
  once on every screen, so a book's name is completed as you type it,
  as on other phones. (2.2.1 did this only where one key does
  something, so completion worked only some of the time.)

## 2.2.1

- A key pressed at the main menu (or in a list, a passage, or at "Press
  any key") now works at once with phone keyboards that hold back
  letters as a word being typed, such as the Amazon keyboard on a Fire
  tablet. Before, the key did nothing until space was pressed, and then
  turned up at the start of the next search.

## 2.2.0

EBaC 2.1, with a new concordance index:

- **Phrase search.** Type words alone, such as `in the beginning`, to
  find them next to each other, in order. Phrases run on from one verse
  into the next, and the King James translators' [bracketed] words may be
  typed or left out. With other operators, `.` makes a phrase:
  `in the . beginning . @gen 0`.
- **New distance operators**: `+2`, `-2` and `~2` find verses exactly
  two verses after, before, or apart (a number alone still means
  "within").
- **Translations with the Apocrypha** can be added: the King James
  Version with the Apocrypha, the Douay-Rheims Bible and the Catholic
  Public Domain Version (34 translations in all).
- Every word is indexed, and counted right: "the" occurs 64,040 times in
  the King James Version (shown as 31,487 before).
- The translations you have added are indexed again, once, when the app
  starts after this update (a few seconds each).
- Built from EBaC commit `b50fb87`.

## 2.1.25

- After adding or removing translations, EBaC waits for a key (or a tap)
  before going back to the main menu, so you can read what happened.
- Built from EBaC commit `ba1ad1c`.

## 2.1.24

- Fix: tapping **A** with the keyboard hidden could leave the top of the
  list of translations off the screen, as the keyboard came up just
  after the list was drawn. The list is now drawn again whenever the
  window changes size.
- Built from EBaC commit `2d79e17`.

## 2.1.23

- Remove translations you added: under **A** (now "Add or remove a
  translation"), type **r** and the number, such as `r6`. Adding and
  removing can be mixed in one line, such as `r10 11 13`.
- Choosing a translation you've already added downloads a fresh copy
  and makes it the one EBaC starts with.
- Built from EBaC commit `50bdb5a`.

## 2.1.22

- In the list of translations to add, those already added are marked
  with a `*` before the number, instead of "(added)" after the title,
  so more of each title fits.
- A translation you add now becomes the one EBaC starts with every
  time, not only the first time after adding it. The app keeps the order
  of the translation list across restarts and updates.
- Built from EBaC commit `5ea60c1`.

## 2.1.21

- Fix: the **Tap here to type** bar didn't appear when the phone was
  turned, because the keyboard was judged at the new width, as if it
  weren't up. Whether the keyboard is up is now kept through a turn.

## 2.1.20

- In the Home Assistant Companion app, turning the phone takes the
  keyboard focus away from the page altogether (a problem in the app,
  which no web page can undo), so what is typed goes nowhere until the
  screen is tapped. EBaC now shows a **Tap here to type** bar when that
  happens with the keyboard up; it goes as soon as the focus is back.

## 2.1.19

- When the phone is turned and EBaC's page loses the keyboard focus to
  the Home Assistant page around it, it is also taken back through that
  page (by focusing the frame EBaC's page is in).
- The troubleshooting box shows more lines, and where the Home Assistant
  page around EBaC has the focus.

## 2.1.18

- New option for troubleshooting, **Troubleshooting box**
  (`debug_overlay`, off by default): a box in the corner of EBaC's page
  lists what it sees of the keyboard focus and the window's size, to
  help find problems on a particular phone.
- When the phone is turned, taking the keyboard focus back is tried a
  few times over a second, not once.

## 2.1.17

- Fix: turning the phone could take the keyboard away from EBaC: the
  keyboard stayed up, but nothing typed reached EBaC (the cursor showed
  as an outline) until the screen was tapped. If the terminal loses the
  keyboard as the phone is turned, it now takes it back at once.
- The main menu is drawn again when the window changes size, such as when
  the phone is turned, as passages and lists already were.
- Built from EBaC commit `a94dbf4`.

## 2.1.16

- Fix: after restarting EBaC, choosing an added translation under
  **C** failed ("Can't chdir to ../RNKJV") and closed EBaC. Added
  translations are found again, and a translation whose folder is
  missing is now reported without closing EBaC.
- Built from EBaC commit `8d7b42f`.

## 2.1.15

- Add translations from EBaC's main menu: press **A** to choose from 31
  English translations (such as the American Standard Version, the
  Berean Standard Bible, the Lexham English Bible and Young's Literal
  Translation), which are downloaded and indexed in a few seconds each.
  They are kept in the app's own storage, so updates keep them, and
  backups include them. Tapping **A** brings up the keyboard.
- EBaC now runs from /data/ebac, which the app sets up at each start.
- Built from EBaC commit `a800b41`.

## 2.1.14

- EBaC can read translations from other sources (verse numbers like
  [1:1], longer verses, a few more verses than the King James), and its
  Change translation screen pages through a long list of translations.
  The touch gestures support that screen: tap a translation, swipe up or
  down for the next or previous page, sideways to go back.
- Built from EBaC commit `ce8e59b`.

## 2.1.13

- The Information screen has a third page of diagnostic information:
  EBaC's version (the commit it was built from and its date, and this
  app's version), where it runs from, your search history file, the
  terminal type (TERM) and window size, the terminal library, and the
  system it runs on. The first page shows the commit too.
- Built from EBaC commit `1cb910e`.

## 2.1.12

- The Information screen's list of computers now says that EBaC ran on
  Windows with Cygwin, and that Windows 10 and 11 run it in WSL.
- Built from EBaC commit `49cfdc0`.

## 2.1.11

- Going back a book (**b**, or a two-finger swipe down) from Exodus, or
  from anywhere in Genesis, now goes to Genesis 1:1, instead of a screen
  of "This verse doesn't exist...". The same was fixed at the other end,
  for the next book (**f**) and the next screen in Revelation.
- At Genesis 1:1, going back a book or a verse beeps and stays; at the
  end of Revelation, going on a book or a screen does the same. A passage
  now stops after Revelation 22:21.
- Built from EBaC commit `f0df8fd`.

## 2.1.10

- While reading, swipe up with two fingers to jump to the next book, or
  down to go back to the previous one (like the **f** and **b** keys).
  Any length works. So one finger moves a verse (or a screen, with a long
  swipe), and two fingers a whole book.

## 2.1.9

- Editing by swiping sideways:
  - At the search prompt, a short swipe left or right moves the cursor
    one character; a long one goes to the start or the end of the line
    (like Home and End).
  - At the book name, chapter and verse prompts, a short swipe left
    erases the last character (like Backspace); a long one erases the
    whole entry.
  A long swipe is one across at least a third of the screen.

## 2.1.8

- At the search prompt, swipe down to bring back your previous search,
  and up for the next one, like the Up and Down arrow keys. Each swipe
  is one step, whatever its length, and keeps the keyboard hidden if it
  was. Tap the screen to bring the keyboard back to edit or run it.
- Built from EBaC commit `0624ec5`.

## 2.1.7

- The top of the list of search results can use the full width of the
  screen, so a word one letter longer still gets its count on a phone.
- Built from EBaC commit `33c482d`.

## 2.1.6

- At the top of the list of search results, the counted word is
  highlighted, as it is in the verses, instead of being in quotation
  marks. This saves two columns, so on a phone a longer word still gets
  its count.
- Built from EBaC commit `2a2e12d`.

## 2.1.5

- The top of the list of search results now says what its numbers are:
  **--Beginning of list-- 56 verses, "grass" 62 times**. The number of
  times is shown only for a search of one word alone; with several words
  or a book it would have counted the whole Bible, not this list, so
  only the number of verses is shown. On a narrow screen the number of
  times is left out rather than let the line wrap.
- "Begining" is now spelled correctly.
- Built from EBaC commit `61794e5`.

## 2.1.4

- In the list of search results, the prompt at the bottom no longer
  wraps onto a second line on a narrow screen such as a phone: it
  becomes **--More-- (Press ? for menu.)**. Wider windows show the whole
  line as before.
- Built from EBaC commit `2c22597`.

## 2.1.3

- The main menu choices are easier to tap: there's a blank line between
  them, and a tap goes to the nearest choice, so each one can be tapped
  anywhere over two rows. Exit still can't be tapped.
- Built from EBaC commit `50eb3b1`.

## 2.1.2

- A hidden phone keyboard now stays hidden when you swipe or tap a
  result, so you can read a full-height screen at a time. Before, the
  keyboard came back as the new screen was drawn, shrinking the window
  part way through: a page back then skipped the lines in between. While
  the keyboard is showing, swipes leave it showing; tapping anywhere else
  still brings it up.

## 2.1.1

- Swiping down now always goes back a verse or a page. Before, the
  terminal could also scroll back through old screens at the same time,
  showing the wrong text. The terminal no longer keeps lines that have
  scrolled off the top (EBaC redraws every screen itself, so nothing is
  lost), and it no longer scrolls on its own under a swipe.

## 2.1.0

- Touch gestures, so on a phone the keyboard is only needed for typing:
  - Main menu: tap **Change**, **View**, **Search** or **Information**.
    (Exit is not tappable, so a slightly missed tap can't close EBaC.)
  - Choosing a translation: tap one; swipe left or right to go back.
  - Search results: tap a result to read it; swipe up for the next page,
    down for the previous one; swipe left or right to go back.
  - Reading: swipe up or down to move one verse, or a long swipe for a
    whole screen; swipe left or right to go back to the results.
  - "Press any key" screens: tap anywhere.
  Taps on View and Search bring up the keyboard, since typing comes
  next; other gestures don't. Tapping anywhere else brings up the
  keyboard, as before.
- Built from EBaC commit `8cc97e6`.

## 2.0.8

- At the chapter and verse prompts, **m** types a minus sign (shown as
  "-"), so negative numbers need no keyboard switching on a phone.
- Built from EBaC commit `ff5e31c`.

## 2.0.7

- A chapter or verse of **0**, or a negative number, counts back from the
  start of the book: John 3:0 is John 2:25, Exodus chapter 0 is
  Genesis 50, John 3:-3 is John 2:22. Pressing Enter alone still means 1.
- Built from EBaC commit `72c9e62`.

## 2.0.6

- In the list of search results, a label can be typed even when its
  entry isn't on the screen any more: if hiding the phone's keyboard
  showed entries 3, 4 and 5, typing **3** still opens that entry once
  the keyboard is back. Past the end of the list, the help screen still
  appears.
- Built from EBaC commit `f44c797`.

## 2.0.5

- When the window changes size, such as when a phone's on-screen
  keyboard appears or goes away, a passage or a list of search results
  is redrawn at once to fill the new size, from the same first verse.
  **CTRL-L** redraws it too.
- Built from EBaC commit `6d0d039`.

## 2.0.4

- The concordance index is now built while installing, instead of
  being downloaded with EBaC; searching works exactly as before.
- Built from EBaC commit `75af1f9`.

## 2.0.3

- When viewing a passage, the chapter and verse can be typed with the
  letters **q w e r t y u i o p** for **1 2 3 4 5 6 7 8 9 0**, so a
  phone's on-screen keyboard can stay on letters.
- Built from EBaC commit `d5591ff`.

## 2.0.2

- In the list of search results, the letters **q w e r t y u i o** pick
  entries 1 to 9, like the digits above them, so on a phone you don't
  have to switch the on-screen keyboard to numbers.
- Entries 10 and up are now labelled **a b c d f g h j k l m s v z**,
  skipping letters that have another job on that screen.
- Built from EBaC commit `9215c24`.

## 2.0.1

- Each Home Assistant user now has their own search history, instead of
  one history shared by everyone. It is kept in the app's storage under
  that user's name, the way the Linux version keeps it in each user's
  home folder.
- History saved by 2.0.0, which was shared, is not carried over.

## 2.0.0

- First release of EBaC as a Home Assistant app.
- Opens from the **EBaC** button in the sidebar, for all users.
- Built from EBaC commit `74d9495` ([neilbrookins/ebac](https://github.com/neilbrookins/ebac)).

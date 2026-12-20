# EBaC (Electronic Bible and Concordance)

## Getting started

Select **EBaC** in the sidebar. (If it isn't there, open this app's page under **Settings → Apps** and turn on **Show in sidebar**.)

Click inside the terminal window so it has the keyboard, then press a letter at the main menu:

- **V** to view a passage: type the start of a book name, then the chapter and verse. Where a translation writes a book's number in Roman numerals (IThessalonians, IIIJohn), you can type the number instead: `2th` finds IIThessalonians, as it finds 2Thessalonians in the King James Version; this works in `@` searches too. For the numbers you can type the letters under the digits instead, **q w e r t y u i o p** for **1 2 3 4 5 6 7 8 9 0**, and **m** for a minus sign, so a phone's keyboard can stay on letters. Chapter and verse count from the start of the book, so **0** or a negative number counts back: John 3:0 is John 2:25, and Exodus chapter 0 is Genesis 50. Enter alone means 1.
- **S** to search for words.
- **C** to change translation: its number chooses it for now; **d** and its number (such as **d** then **3**) chooses it and makes it the default, the one EBaC starts with from then on, for every Home Assistant user.
- **A** to add or remove a translation, from one of four places: **T** (or **1**) for [thiagobodruk/bible](#from-thiagobodrukbible-t) on GitHub, **S** (or **2**) for [scrollmapper/bible_databases](#from-scrollmapperbible_databases-s) on GitHub, **P** (or **3**) for [Project Gutenberg](#from-project-gutenberg-p), such as the Book of Mormon, or **W** (or **4**) for [the Wayback Machine](#from-the-wayback-machine-w), such as the LOLCat Bible (see [Adding translations](#adding-translations)); **X** goes back. Tap a line to choose it.
- **I** for information about EBaC.
- **F** to make the text larger, **f** smaller, by the smallest step (a pixel) each time. The window then holds fewer, or more, rows and columns, and the screen is redrawn to fit. Your browser keeps the size for next time.
- **E** to exit.

In any list or passage, press **?** to see the keys you can use there. If the window changes size, for example when a phone's on-screen keyboard appears or goes away, the passage or list is redrawn at once to fit.

## Reading

| Key | Does |
|---|---|
| Space, **n** or Page Down | next screen |
| **p** or Page Up | previous screen |
| **.**, **>** or Down arrow | next verse |
| **,**, **<** or Up arrow | previous verse |
| **f** / **b** | forward / back one book |
| **x** or Esc | back to the main menu |

## Searching

Type the words to search for, then Enter. Searches use postfix (reverse Polish) notation, so the operator comes after the two things it combines:

| Search | Finds |
|---|---|
| `amen` | every verse containing "amen" |
| `in the beginning` | the phrase "in the beginning" (words alone are a phrase) |
| `love hate 0` | verses with both "love" and "hate" |
| `love hate 2` | "love" and "hate" within 2 verses of each other |
| `cain abel +1` | "abel" in the verse after one with "cain" (both verses are listed) |
| `amen @rev 0` | "amen" in the book of Revelation |
| `food @gen -` | "food" anywhere except Genesis |
| `blessed =gospels 0` | "blessed" in the four Gospels (a group of books) |
| `faith =nt 0` | "faith" in the New Testament |
| `grace =rom..phile 0` | "grace" from Romans to Philemon |

A number means AND (`0` = in the same verse, `2` = within two verses), `+2`, `-2` and `~2` mean exactly two verses after, before, or apart, `,` means OR, `-` means AND NOT, `.` makes a phrase (with other operators, put it after each word but the first: `in the . beginning . @gen 0`), and `@` plus the start of a book's name means that book.

`=` plus the start of a group's name means a group of books: `=ot` and `=nt` (the Old and New Testaments); `=law`, `=history`, `=poetry`, `=majorprophets`, `=minorprophets`; `=gospels`, `=synoptics`, `=paul`, `=pastoral`, `=general` (James to Jude) and `=john` (John's gospel, letters and Revelation). As with books, type just enough to be unique: `=n`, `=go`, `=ma`. If it could be more than one, EBaC says which: "=p matches =poetry, =paul and =pastoral". `=` and two books is every book from one to the other: `=rom..phile`. Each translation keeps its publisher's arrangement: the Old Testament of the Douay-Rheims Bible includes Tobit and the others, and the King James Version with the Apocrypha has `=apocrypha` too.

Phrases find words next to each other, whatever the punctuation, and run on from one verse into the next (and across chapters and books). Words in [brackets], the King James translators' added words, may be typed or left out: `darkness upon the face` and `darkness was upon` both find Genesis 1:2.

The top of the list says how many verses were found. For a search of one word alone it also says how many times the word occurs, which can be more, since a verse may have it twice: "56 verses, grass 62 times", with the word highlighted as it is in the verses.

In the list of results, press the label beside a verse (**1** to **9**, then **a**, **b**, ...) to read it in context, and **x** to come back to the list. The letters under the digits, **q w e r t y u i o**, also pick entries 1 to 9, so on a phone you never have to switch the on-screen keyboard to numbers. A label works even when its entry is below the bottom of the screen, so entries you saw while the keyboard was hidden can still be opened after it reappears.

While typing a search, **Up** and **Down** bring back earlier searches. **Left**, **Right**, **Home**, **End** and **Delete** edit the line.

## Touch gestures

On a phone or tablet, you only need the keyboard to type a search or a book, chapter and verse. Everything else works by tapping and swiping:

| Where | Tap | Swipe |
|---|---|---|
| Main menu | any item, or the blank line next to it | — |
| Choosing a translation | a translation, or the blank line next to it | left or right: back, unchanged |
| Search results | a result, anywhere on it: read it in context | up: next page · down: previous page · left or right: back |
| Reading a passage | — | up or down: one verse · a long swipe: a whole screen · with two fingers: the next or previous book · left or right: back to the results |
| Typing a search | with the keyboard up: Enter (search) · with it hidden: brings it up | down: your previous search · up: the next one (any length: one step) · left or right: the cursor one character · a long swipe left or right: to the start or end of the line |
| Typing a book, chapter or verse | with the keyboard up: Enter · with it hidden: brings it up | left: erase the last character · a long swipe left: erase it all · right: Enter |
| Adding translations (**A**, then **T** or **S**): the lists of languages and of translations | brings up the keyboard, to type a number | up: next page · down: previous page · left or right: Enter (type a number, such as 1 for English, then swipe to choose it; or swipe alone to go back) |
| "Press any key" | anywhere | anywhere |

When the list of translations fits on the screen with a blank line between them, it is shown that way, as the main menu is, so each is easier to tap; otherwise one to a line. Swiping up moves on to what comes next, as when scrolling. Tapping **View**, **Search** or **Add or remove a translation** brings up the keyboard, since you type next; the other gestures don't. Tapping anywhere else brings up the keyboard, as before, so you can still use every key; while you are typing a line (a search, or a book, chapter or verse) and the keyboard is up, a tap is Enter instead. Enter with nothing typed goes back to the main menu, as the Enter key does. If you hide the keyboard to see more of the screen, swiping and tapping keep it hidden; while it's showing, they leave it showing.

To make the text larger or smaller, pinch: spread two fingers apart for larger, bring them together for smaller, on any screen. The change is gentle on purpose: a moderate pinch is one step, and even a large one only a few, so a big change takes several pinches. With a mouse, turn the wheel on the main menu: up for larger, down for smaller, one step for each notch, however fast you turn it. (Elsewhere the wheel moves through the passage or list, as before.)

Some phone keyboards, such as the Amazon keyboard on a Fire tablet, hold back what you type until a word is finished. EBaC takes each letter from them at once, so a single key at the main menu works without pressing space after it, and a book's name is completed as you type it.

### The beep

Where EBaC beeps (at Genesis 1:1 with nowhere to go back to, or with no room for another key), the page plays a short beep, turns the screen white for a moment, and on an Android phone, buzzes briefly. The beep is heard only after you've pressed a key or tapped the page once, as browsers require. Each of the three can be turned off in the app's **Configuration** tab: **Beep**, **Flash the screen** and **Vibrate**.

### If you use the Home Assistant Companion app

The Companion app has its own gestures, under **Settings → Companion app → Gestures**, and it acts on them as well as passing them to EBaC. If a two-finger swipe there is set to do something, such as refreshing the page, a two-finger swipe in EBaC does both: the Companion app's action first (a refresh asks whether to leave the page), and then EBaC's jump to the next or previous book.

So that EBaC's two-finger swipes work properly, set the Companion app's **two-finger swipe up** and **two-finger swipe down** to **None**. (Two-finger swipes left and right, and three-finger gestures, aren't used by EBaC, so they can stay as they are.)

Turning the phone in the Companion app takes the keyboard away from the page altogether: the keyboard stays up for a moment, but what you type goes nowhere. This happens in the Companion app itself, and no web page can undo it, so EBaC shows a **Tap here to type** bar instead: tap anywhere on EBaC and typing works again.

## Adding translations

The app comes with the King James Version. To add others, press **A** at the main menu. EBaC then asks **where to add from: one of four places**, each with its own collection and its own steps. Choose one (type its letter or number, or tap its line):

1. **T** (or **1**): [**thiagobodruk/bible**](#from-thiagobodrukbible-t), on GitHub. Some 140 Bibles in 85 languages, among them the NIV and the NLT. Their short names end in `-TB`.
2. **S** (or **2**): [**scrollmapper/bible_databases**](#from-scrollmapperbible_databases-s), on GitHub. 140 translations in 56 languages, such as the American Standard Version, the Berean Standard Bible and the Douay-Rheims. Their short names end in `-SM`.
3. **P** (or **3**): [**Project Gutenberg**](#from-project-gutenberg-p). Particular texts, by ebook number: the Book of Mormon, the World English Bible, the Qur'an in three translations, Bibles in Swedish, Danish and Low German, and others; and books such as Pride and Prejudice and Dracula, each paragraph a verse. Their short names end in `-PG`.
4. **W** (or **4**): [**the Wayback Machine**](#from-the-wayback-machine-w). Texts from web sites now gone, as the Internet Archive keeps them, a part at a time: the LOLCat Bible, for now. Their short names end in `-WB`.

**X** goes back to the main menu.

**Short names.** Every translation added has two letters at the end of its short name, after a dash, saying where it came from: `-TB` thiagobodruk/bible, `-SM` scrollmapper/bible_databases, `-PG` Project Gutenberg, `-WB` the Wayback Machine. The part before the dash is the translation's own short name (`KJVA` in `KJVA-SM`); the ending only keeps the same translation from two places apart, as folders and under **C**, and tells you which of the four to go back to, to remove or update it. EBaC's own (`AV`) has none. A translation added from scrollmapper/bible_databases before its names ended in `-SM` (app 2.16.0) keeps its old name (`WLC`): **S** lists it again under that name with "(old name)", where **r** removes it, and it can be added again as `WLC-SM`.

A translation is removed from the same place it was added from. What works the same way in all four (licenses, removing, where added translations are kept, and which one EBaC starts with) is under [For all four places](#for-all-four-places). To download, Home Assistant needs to be connected to the Internet.

### From thiagobodruk/bible (T)

[thiagobodruk/bible](https://github.com/thiagobodruk/bible) has some 140 Bibles in 85 languages, among them the NIV and the NLT. Their short names end in `-TB` (`NIV-TB`), so that the same Bible from both places on GitHub can be kept side by side. Some, such as the NIV and the NLT, are still under copyright: what you may do with them is for their owners to say. EBaC asks whether you agree, as for every translation.

To add one:

1. At the main menu, press **A**, then **T**.
2. EBaC lists the languages there are translations in, each by its own name and its name in English, with how many translations it has. A `*` marks a language you have added translations in. Type a language's number and press Enter (**n** and **p**, then Enter, turn the page; Enter alone goes back to EBaC).
3. EBaC lists that language's translations. Those already added are marked with a `*`. Type the numbers of the ones you want, such as `6` or `6 14`, and press Enter (Enter alone goes back to the languages).
4. For each one, EBaC shows its license and asks whether you agree to it: **y** adds it, **n** skips it.
5. Each one agreed to is downloaded and indexed in a few seconds. When it's done, press any key (or tap): you are back at the main menu, reading from the new translation.

To remove one: **A**, **T**, then **r** and its number (see [Removing a translation](#removing-a-translation)).

### From scrollmapper/bible_databases (S)

[scrollmapper/bible_databases](https://github.com/scrollmapper/bible_databases) has 140 translations in 56 languages, made from CrossWire's, including Hebrew and Greek texts. The English ones include the American Standard Version, the Berean Standard Bible, the Lexham English Bible, Young's Literal Translation, Darby, Webster, the Geneva Bible, Tyndale, and three with the Apocrypha (the King James Version with the Apocrypha, the Douay-Rheims Bible and the Catholic Public Domain Version).

To add one:

1. At the main menu, press **A**, then **S**.
2. EBaC lists the languages there are translations in, each by its own name and its name in English, with how many translations it has: `1) English (34)`, then, in order of their English names, such as `Español, Spanish (4)` or `Deutsch, German (12)`. A `*` marks a language you have added translations in. Type a language's number and press Enter (**n** and **p**, then Enter, turn the page; Enter alone goes back to EBaC).
3. EBaC lists that language's translations. Those already added are marked with a `*`. Type the numbers of the ones you want, such as `6` or `6 14`, and press Enter (Enter alone goes back to the languages).
4. For each one, EBaC shows its license (most are public domain; some are free only for non-commercial use) and the address of its page at CrossWire, and asks whether you agree to it: **y** adds it, **n** skips it.
5. Each one agreed to is downloaded and indexed in a few seconds. When it's done, press any key (or tap): you are back at the main menu, reading from the new translation.

To remove one: **A**, **S**, then **r** and its number (see [Removing a translation](#removing-a-translation)).

### From Project Gutenberg (P)

Some texts, such as the Book of Mormon, aren't in either collection on GitHub, but are on [Project Gutenberg](https://www.gutenberg.org). EBaC knows particular ones (below) by their ebook numbers. To add one:

1. Find the text on gutenberg.org with its search, and check it is the one you want.
2. Note its ebook number: the **EBook-No.** on its page (17 for the Book of Mormon).
3. At the main menu, press **A**, then **P**, type the number, and press Enter.
4. EBaC first reads the ebook's page on Gutenberg and shows its title, when it was last updated and its license, and asks whether you agree (**y**). Only then does it download the text and add it, so nothing is downloaded that you don't want. If you already have the same version, it says so without downloading anything.

To remove one: **A**, **P**, then **r** and its number. A text from Project Gutenberg has **-PG** at the end of its short name, so the same Bible from both places, such as the Douay-Rheims (**DRC-SM** from scrollmapper/bible_databases, **DRC-PG** from Project Gutenberg), can be kept side by side; a text added before without it is renamed the next time you press **A**, **P**.

EBaC is taught Gutenberg's texts one at a time, as their layouts differ; for now it knows the Book of Mormon (ebook 17, as **BOM-PG**), the World English Bible (ebook 8294, as **WEB-PG**, its notes in {braces} as printed, which voice doesn't read), the Qur'an in three translations (ebook 16955, added as three: **YUSUFALI-PG**, **PICKTHALL-PG** and **SHAKIR-PG**; open EBaC in three windows, one in each, to compare them side by side; references are as the Qur'an is cited, Qur'an 2:255) the Douay-Rheims Bible (ebook 1581, as **DRC-PG**, with Challoner's notes under the verses they explain, and the edition's appendices), the Bible in Swedish (ebook 2100, as **SVB-PG**), the New Testament in Danish (ebook 2143, as **DNT-PG**) and the New Testament and Psalms in Low German, in Johann Bugenhagen's translation (ebook 64440, as **PLATTNT-PG**). It also knows five of Project Gutenberg's most read books, which have chapters but no verses: Alice's Adventures in Wonderland (ebook 11, as **ALICE-PG**), A Christmas Carol (ebook 46, as **CAROL-PG**), Dracula (ebook 345, as **DRACULA-PG**), Pride and Prejudice (ebook 1342, as **PRIDE-PG**) and Moby-Dick (ebook 2701, as **MOBYDICK-PG**). In these each paragraph is a verse, so Dracula 3:12 is the twelfth paragraph of chapter 3; each chapter's heading and title come before its verse 1, marked **===**; a poem or letter keeps its lines; and an illustration's caption is a note on the paragraph before it. Verses keep the numbers they are printed with: a verse a translation leaves out (Matthew 17:21 in the Swedish) stays as an empty verse, so the verses after it are found by their own numbers, and a number misprinted in the text stays as printed, in its place. Each note's first line has **---** in the margin, where a verse's number goes, so when reading aloud you can see where the verse ends and the note begins; voice (Assist) reads only the verse, not its notes. If you added the Douay-Rheims before version 2.12.2, press **A**, **P** and type **1581** again to get the marks: it replaces the copy you have. Nothing in the text is left out, and it is laid out as Gutenberg has it: the front matter (title page, the testimonies with the witnesses' names, the contents) and each book's heading and summary come before its chapter 1, each line, name and blank line on its own row as in the original, and each paragraph wrapped to your screen, shown as plain text without numbers. Comma or a swipe down from 1:1 reaches them, and searches find them. A verse taller than the screen is shown a screenful at a time: swipe up (or press space) for the rest; its last part has the verses after it below it. In search results, such a verse is shown cut to fit; choose it by its number to read all of it.

### From the Wayback Machine (W)

**W** adds a text from a web site that is gone, as the Internet Archive's [Wayback Machine](https://web.archive.org/) keeps it. For now, one: the LOLCat Bible Translation Project (**LOLCAT-WB**), the whole Bible in lolcat, written by its readers on lolcatbible.com from 2007 to 2010 (Martin Grondin's project), under the GNU Free Documentation License 1.2; never finished, so some chapters were never translated.

The archive is slow, and asks to be asked slowly, and each chapter is a page of its own: EBaC asks for one every 4 seconds or so, so the whole Bible, about 1,200 chapters, takes an hour and a half or more. So a text is added **a part at a time**, as you choose, each part added to what you have: **S** a sample, four chapters (Genesis 1, Psalm 23, John 3, 1 Corinthians 13), in under a minute; **C** the books or chapters you type, as `genesis, psalms 23, john 1-3`; or **A** all the rest. EBaC says how long each will take, and asks first if it is more than a minute or so.

From the first part on, the translation has every book and chapter, so every reference has its place: a chapter not downloaded yet, or never translated on the site, is there with its verses empty. The screen says how much is downloaded. A download stopped part way keeps what it had, and goes on from there the next time. Everything that is text is kept: each verse by the site's own number, headings (shown with **===**), and a picture's caption or other words as notes (**---**, which voice leaves out); not the pictures, nor the site's menus. The archive keeps many copies of each page, not all of them the site's (by 2019 the site was broken), so EBaC takes only a copy that is the site's own page. Its license is shown, and agreed to, once, with the first part. To remove it: **A**, **W**, then **r** and its number.

### For all four places

#### Licenses

For each translation, EBaC shows its license and asks whether you agree to it. It asks every time, even for a fresh copy, since a license can change.

#### Adding one you already have

Choosing one you've already added downloads a fresh copy and makes it the one EBaC starts with, but only if its text has changed since you downloaded it; if not, EBaC says you already have that version and changes nothing. To download the same version again, remove it first (**r** and its number), then add it.

#### Removing a translation

On the list of translations, type **r** and its number, such as `r6`. Adding and removing can be mixed, done in the order typed: `r10 11 13` removes 10 and adds 11 and 13. If anything in the line is wrong, nothing is done and the list says what was wrong. Each place removes only its own translations: **T** those from thiagobodruk/bible, **S** those from scrollmapper/bible_databases, **P** those from Project Gutenberg, **W** those from the Wayback Machine. The King James Version that comes with the app can't be removed.

Translations are added and removed for everyone using the app: another user, or voice (the EBaC integration), may add or remove one while you are reading. EBaC reads the list again each time you press **C**, so it always shows them as they are now. If the translation you are reading is removed, EBaC says so and carries on with the first translation still listed.

#### Which translation EBaC uses

A translation just added is the one EBaC reads from, and starts with from then on. **C** switches between them (**d** and a number there makes another the one to start with).

#### Where added translations are kept

Added translations are kept in this app's own storage, so they are kept when the app is updated, and they are included in Home Assistant's backups (about 6 MB for each whole Bible, 2 MB for a New Testament). They are available to every Home Assistant user.

#### The lists of languages and translations

The languages and translations are read from where EBaC downloads them each time, so new ones appear on their own. The names of the languages come from Unicode's language database; the first time you press **A**, and once a month after, EBaC fetches them, which takes a few seconds. Some languages, such as Chinese, Japanese and Thai, are often written without spaces between words; EBaC searches word by word, so it notes that searching such a translation works poorly.

#### Headings a translation adds

Some translations run a heading of their own into the verses as plain words: Psalm 119's letters (`...with all their hearts. Beth`, before the stanza that starts with that letter) and the Song of Songs' speakers (`...more wonderful than any other. Young Woman`, before the words she speaks). EBaC finds them as a translation is added, in any language, and shows each on its own line with **===** in the margin, so they don't read as part of the verse; voice (Assist) doesn't say them. Where a translation's source leaves one out (thiagobodruk/bible's New Living Translation has none before a chapter's first verse), EBaC doesn't add it. A translation you added before this shows them as it did (Psalm 119's letters with **---**) until you remove it and add it again.

#### Right-to-left text

Hebrew, Arabic and other right-to-left text is shown right to left, each line that is mostly right to left aligned on the right. With such a translation chosen, the search line is right to left too, and text you highlight on the screen is copied in reading order, so you can paste it into a search.

## Exiting

Pressing or tapping **E** at the main menu exits EBaC. As with the Terminal app, the window greys out and offers **Press ⏎ to Reconnect**; press Enter to start EBaC again at the main menu.

## Your search history

Earlier searches are saved in this app's own storage, so they are kept when Home Assistant restarts, when the app is updated, and in backups. Each Home Assistant user has their own history: what one person searches for is not shown to anyone else. It keeps the newest few thousand searches; past that, the oldest are dropped, so it can't grow without end.

## Voice (with the EBaC integration)

This app also answers Home Assistant's voice assistant, Assist, through the **EBaC integration** ([github.com/neilbrookins/ebac-ha-integration](https://github.com/neilbrookins/ebac-ha-integration), from HACS): say "Genesis one colon one" and hear the verse, then "next verse". When the app starts, it tells Home Assistant it is there, so the integration is offered under **Settings → Devices & services** without an address to type. The app answers on port 8080 of Home Assistant's own internal network only: nothing outside Home Assistant can reach it.

Unless you allow more, voice can only read, never change anything. Two options, under this app's **Configuration** tab, let the integration add and remove translations by voice ("add translation LITV", "remove translation LITV"). Both are off unless you check them:

- **Allow voice to add translations.** Adding stops while less than 1 GB of Home Assistant's disk is free ("not enough disk space"), by voice or in the app, so it can't fill the disk.
- **Allow voice to remove translations** (needs adding allowed too: this page can't stop you checking it alone, but on its own it does nothing, and the app's log says so). Risk: they could delete a translation you paid for, such as the NIV. EBaC's own translations can't be removed.

The integration has its own checkboxes for these as well, and both the app's option and the integration's must be on. After changing an option here, restart the app. A translation added by voice goes at the end of EBaC's list, so EBaC still starts with the same one here.

## Removing EBaC

Uninstalling this app permanently deletes its storage, and Home Assistant has no option to keep it:

- every translation you added, from GitHub or Project Gutenberg (such as **BOM-PG** or **DRC-PG**); EBaC's own come back with a reinstall, the added ones don't;
- every user's search history;
- this app's options.

If you might want them back, make a backup first: **Settings → System → Backups**, a backup that includes EBaC. Restoring that backup later brings the app back with all of it.

If you use voice, remove the **EBaC integration** too (**Settings → Devices & services → EBaC → Delete**), and remove it from HACS if you like. Left behind, it can only say "EBaC can't be reached"; after 15 minutes of that, it raises a repair under **Settings → Repairs** saying so (integration 0.6.3 or later).

## Troubleshooting

The **Troubleshooting box** option, under this app's **Configuration** tab, shows a small box in the top right corner of EBaC's page listing what the page sees of the keyboard focus and the window's size (for example, when the phone is turned). A screenshot of it helps track down a problem that happens on one phone but not another. After changing the option, restart the app; leave it off normally.

## About

EBaC was written by Neil G. Brookins. The source code, and a standalone version for Linux, are at [github.com/neilbrookins/ebac](https://github.com/neilbrookins/ebac).

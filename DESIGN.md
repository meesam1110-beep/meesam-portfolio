# meesam.ca design rules

Read this before changing anything on the site. These rules came from an audit on Dec 23, 2026 against Meesam's anti-slop research notes. A change that breaks one of them needs a reason Meesam agrees with.

## Concept

A photographer's contact sheet that opens into layers. Real photos only, marked up in red grease pencil. Dark sections for the work, warm paper for the opening and the close.

Approved by Meesam, keep as they are: the contact-sheet landing, the 3D photo ring with tap-in chapters, "Any given day" chart, one skill per receipt, "Meesam, over the years" (face pinned to one center point, shrinking each frame, ending on Union Station), his closing quote, the v1 switch.

## Colour: two quiet, one loud

| Token | Value | Use |
|---|---|---|
| `--bg` | `#08090b` | dark sections |
| paper | `#ebe6dc` / `#efe9df` | landing, closing quote, contact |
| `--ink` | `#f1ede6` | text on dark |
| `--mut` / `--dim` | `#9d988f` / `#6d6962` | secondary and tertiary text |
| `--white` | `#f7f3ec` | the few places that need white |
| `--red` | `#e5262b` | the one accent: pencil marks, the main button, the live point |

No pure `#000` or `#fff`. No second accent colour. Red appears once or twice per screen, never as a fill behind body text.

## Type

Three families, each with one job:

- **Inter Tight** (400, 600, 800): everything you read, names and headings.
- **Instrument Serif italic** (400): the human voice, second lines of headings, quotes, subtitles.
- **JetBrains Mono** (400, 600): film and data metadata only: frame codes, axis labels, ledger labels, dates.

Weights step 400 / 600 / 800. Nothing at 500.

Scale (use the tokens, never a new size):

| Token | Size | Use |
|---|---|---|
| `--t1` | 11px | mono metadata |
| `--t2` | 14px | small UI, captions, ledger values |
| `--t3` | 16 to 18px | body, buttons, nav |
| `--t4` | 22 to 30px | ledes, card titles, subtitles |
| `--t5` | 32 to 56px | stats, small display |
| `--t6` | 52 to 140px | section and chapter headings, quotes |
| `--t7` | 80 to 250px (74 to 190px from 1000px wide) | the name, "Let's talk" |

The two giant day numerals (`min(34vw,340px)`, `min(60vw,520px)`) are the one exception, on purpose.

Big headings: line-height 0.84 to 0.95, tight tracking. Body: line-height 1.5 or more, left-aligned, 45 to 75 characters a line.

## Spacing

Every padding, margin and gap is a multiple of 4px. Quote bands and major sections: 64px on phones to 120px on desktop. Tight inside a group, loose between groups.

## Motion

- Ease-out entering, never linear for UI. The small bounce on chart points, hover lifts and the years fan is part of the character: keep it, add no new bounces.
- Hover and UI transitions 150 to 300ms. Longer only for the signature moments (loader, chapter open, over-the-years pull-back).
- Animate transform and opacity. No looping pulses, rings or glows. Allowed loops: the film strips, the film grain, the typing cursor.
- Everything respects `prefers-reduced-motion`.

## Banned

- Purple or blue gradients, glow orbs, neon, glass cards, dot-grid backgrounds.
- Pill badges, pulsing dots, sparkle or emoji icons, icons in rounded squares.
- Numbered "01 / 02" section or chapter labels. Frame counters inside the photo viewers are fine.
- Identical card grids, bento layouts, borders on every card.
- A highlighted word in every headline. The red pencil underline is kept to two words: "genius" (inside the Competitions chapter) and "dream" (the only quote band on the home page).
- Captions naming the photos in "over the years".
- Hype words (supercharge, unlock, seamless, elevate, passionate), exclamation marks, em dashes, invented numbers. Every number on the site traces to his resume, LinkedIn or mail.
- Stock or AI-generated images of people.

## Finish

Favicon, description and share preview (`img/og.jpg`) are in the head. Before going live, change `og:image` to the full `https://meesam.ca/img/og.jpg` address. Check phone, iPad and desktop in Safari and Chrome, with no sideways scroll and tap targets of at least 40px.

## Character pieces Meesam asked to keep (Dec 23)
- Pulsing dot by his name, looping rings on the chart's last point, tap pulse, red glow behind the loader.
- Mono "Chapter 01 · Work" labels in the ring, "Then to now", "In my words", "The line I live by".
- Orange film frame codes on the contact sheet.

## Phone rules learned the hard way
- The surname line never wraps (white-space:nowrap, clamp floor 40px). Check at 320, 390 and 440 wide.
- The menu bar turns solid as soon as the page scrolls, so it never sits see-through on the film strip.
- The room dimming starts only after the name has left the screen.
- Test in an in-app browser size (440x700) as well as Safari sizes.

## The one story: a roll of film (Dec 24)
- The page is a roll of film being developed. Hero = Roll 01 contact sheet. Chapters = Roll 02, days = Roll 03, receipts = Roll 04 (Proof), over the years = Roll 05.
- Each roll opens with a cream-holed sprocket edge (.sprk) and an orange mono roll number (.rollno), the same orange as the contact-sheet frame codes.
- Every 3D chapter photo carries sprocket edges and an orange frame code, so the ring reads as frames from the same roll.
- New sections must join the roll: give them the next roll number and a sprocket edge, or they don't go on the page.
- The ring scroll is 300vh (about 2 screens per 3 chapters). The loader keeps its length on purpose (his words: "the loader is like anticipation").

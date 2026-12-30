# Guildwork: design system

The reference for every surface that carries the Guildwork name: the site,
the two READMEs, the board and desk demonstrations, the board reader shipped in
`templates/board/`, the images rendered from them, and the Studio. Anything that
disagrees with this file is wrong, and this file is what gets corrected
first when the system changes.

## Ground and ink

Every Guildwork surface is dark only. There is no light theme on the site,
and the demonstrations open dark whatever the visitor's system says
(`<html data-theme="dark">`).

| Token | Value | Role |
|---|---|---|
| `--ground` | `#0B1526` | the page |
| `--surface` | `#0A1322` | the plain level of the elevation ladder below: tiles, panels, rows |
| `--surface-2` / `--strip` | `#14223A` | a header strip, a hover, a selected control |
| `--line` | `#1D2B44` | quiet rules between siblings |
| `--line-strong` | `#2B3B57` | a border that frames |
| `--ink` | `#F3EDE2` | text, ivory |
| `--ink-2` | `#9FAAC0` | secondary text: captions, eyebrows (sentence case, untracked: see *Type*), counts, times, notes |
| `--muted` / `--ink-3` | `#6B7791` | non-text only: rules, disabled marks. Never text: 4.1 : 1 on the ground, under AA. A mark that carries meaning (a status dot) reaches 3 : 1 against what it sits on, so it is never `--muted` on a state tint |
| `--amber` | `#E9A23B` | the site's own accent: buttons, punch rules, the mark |
| `--brand` / `--accent` | `#5CB9C4` | links and notes inside a board: teal, so it never reads as a state |

The one exception is the shipped reader's light theme, kept for teams who
install the template outside the site: ivory ground `#F3EDE2`, navy ink
`#0B1526`, rules `#D9D2C4` / `#E8E2D6`, teal accent `#0D5C66`.

## Elevation: one ladder for every surface

The ground is navy and it stays navy, but nothing that sits on it may be
flat navy on navy: that is the mistake the site made until 7 September,
when the figure tiles, the offers and the chart panel all read as one
sheet. Every surface that carries the mark is placed on this ladder, and
the ladder is what a new widget reads before it draws anything.

| Level | Token | Value | Frame | Shadow | Use |
|---|---|---|---|---|---|
| ground | `--ground` | `#0B1526` | · | · | the page, and nothing else |
| surface | `--surface` | `#0A1322`, flat | `--line` `#1D2B44` | `--shadow` | a tile in a grid, a board panel, a row standing alone, a menu. The plain level |
| card | `--card` | gradient 168°: `#1B2434` → `#0F1929` at 55 % → `#0A1322` | `--line` | `--shadow` | anything the eye should land on as an object: a figure, an offer, a door, a question, the chart |
| card-lead | `--card-lead` | gradient 168°: `#232C3B` → `#121C2D` at 52 % → `#0A1322` | `--line-amber` `#6E5330` | `--shadow-lift` | the one object of a section that is chosen or featured, at most one per section |
| strip | `--strip` | `#14223A`, flat | · | · | a header band inside a card, a hover, a selected control, a tooltip |
| well | `--well` | `#070D18`, flat | `--line-strong` `#2B3B57` | inset | an inset that reads as a hole: a terminal, a code block, an input |

The gradient starts less blue than the ground and ends at the surface
value, so a card lifts at its top-left and sits down at its bottom-right
without ever leaving the navy family. Two shadows only: `--shadow`
(`0 1px 2px rgba(0,0,0,.35), 0 16px 34px -22px rgba(0,0,0,.8)`) and
`--shadow-lift` (`0 2px 12px rgba(0,0,0,.5), 0 26px 64px -34px rgba(0,0,0,.9)`).

**A row inside a panel is a line, not a level.** The panel is already the
surface. Its rows take no fill and no frame of their own. A `--line`
hairline parts them, a row carries its state's 3 px edge, and `--strip`
marks the hover. A row is framed only while it is selected, so the one
framed thing on a screen is the one chosen. (In the Studio the hover is a
veil, and some rows say the choice by a thread: *How a thing answers* and
*What is chosen*, below.) A row that stands alone,
outside any panel, stays *surface*. Boxes inside a box say nothing the
panel does not already say.

The board sits on the same ladder: its panels are *surface* with a
workstream frame, its header bands are *strip*, its decision card is
*surface* with a state rule and `--shadow-lift`. A board never uses
*card-lead*: on a board the thing that must stand out is a state, and a
state is a hue, not an elevation.

### The Studio: frost and edge light (direction C, November 2026)

The Studio does not take the site's gradients or its resting shadows. *Card*
and *card-lead* draw no 168° gradient there, and `--shadow` is `none`. Since
5 November 2026 its relief is its own, the direction the Product Owner chose
as « Givre et lumière de bord ». It has four parts: a grain over the ground, a
white glaze over each surface's own fill, a one-pixel light along a surface's
top edge, and a blurred ground under what floats and nothing else: glass for a
menu, a denser one for a window. Every value
below reads the place's own tokens, so Code and Work differ only by their
inks.

| Layer | Token | Value | On |
|---|---|---|---|
| grain | `--grain`, `--grain-opacity` | a grey fractal-noise SVG (`feTurbulence`, base frequency 0.85, 3 octaves, desaturated), at opacity 0.07 | one layer fixed over the ground and under all content, `pointer-events: none`; never one per panel |
| ground shade | `--ground-shade` | 180°: the ground mixed 3 % toward white at the top, the ground itself at 40 %, mixed 15 % toward black at the foot (oklab) | the page, fixed to the window. It has no hue of its own and no centre: it is not a glow |
| glaze | `--glaze` | 180°: white 4.5 % → 1.2 % | a panel, a card, the bar: laid over the surface's own fill, `background: var(--glaze), var(--surface)` |
| glaze, selected | `--glaze-selected` | 180°: white 8 % → 3 % | a chosen card, the phone's chosen tab |
| edge light | `--edge-light` | `inset 0 1px 0`, white 8 % | the top edge of a panel or a card |
| edge light, selected | `--edge-light-selected` | `inset 0 1px 0`, white 12 % | a chosen card, the phone's chosen tab |
| lead | `--glaze-lead`, `--edge-light-lead` | the place's « for you » ink at 13 % → 4 % over the top 60 %; its top edge in that ink at 55 % | the one featured object of a screen, at most one |
| filled | `--glaze-filled`, `--edge-light-filled` | white 14 % → 0 over the button's own ink; a top edge of white 45 % | a filled button |
| well | `--well-inset` | `inset 0 1px 2px`, black 40 % | a field, the search: a hole under the glaze |
| glass | `--glass`, `--glass-blur`, `--edge-light-glass` | `--strip` at 78 % → 72 %; `backdrop-filter: blur(16px) saturate(140%)`; a top edge of white 14 %; with `--shadow-lift` | a menu, a panel hung from its button, a sheet of the phone |
| window | `--window` | `--strip` at 94 % over the same blur, with no glaze; the same top edge and shadow | every window that opens over a page (*One material for every window*, below) |

- **What floats is blurred; nothing else is.** Floating means a window, a
  menu, a popover, a sheet, a widget while it is dragged, and a footer pinned
  over scrolling content. A window has the window's material, the others have
  glass. These are also the only places `--shadow-lift` appears. Nothing at
  rest in the page lifts, and the one featured object of a screen is lit by
  the lead glaze, framed in `--line-strong`, and does not lift.
- **No glow.** The ground shade is the page's only gradient, and it has no
  hue. A place never glows in its own colour.
- **Text keeps its tokens.** On a glazed surface, contrast is measured
  against the glaze's lightest colour under the text, as for any gradient.
  The glaze never earns a text a lighter token.
- **Selection** is a thread under the words, or, on a card or a tile, the
  frame's colour, its ground, or both (*What is chosen: « Le fil »*, below). It never
  changes a frame's thickness and never adds a ring. Focus keeps the one ring
  (*Focus and selection*, below).
- **Where transparency is refused, C steps back.** Under
  `prefers-reduced-transparency: reduce` or `prefers-contrast: more`, and in a
  browser that cannot blur, glass becomes opaque `--strip` under the glaze, a
  window opaque `--strip`, with no blur. The first two also take the grain to
  0. Under `forced-colors: active`, grain, glaze, edge light and glass all drop
  away, and a window is `Canvas`.
- **On the phone**, the grain and the glaze are the same. Sheets and menus keep
  their blur. A window covers the page there, so it is opaque `--strip`: the
  page would show through as a smudge.

A state is said by its 3 px edge, `box-shadow: inset 3px 0 0` in the
state's hue, on a row and on a card alike. It is not a shadow, and it sits on
top of the glaze. It is a scanning aid: the row's title stays the strongest
thing in it, and the row also says its state in words, or by a shape. Under a
forced-colours theme it falls back to a 3 px `border-left` in `CanvasText`.
`--line-amber` stays the site's, because in the Studio amber means a running
agent and nothing else. For the same reason, in the Studio, Code and Work
alike, the brand amber `--amber` appears only in the logo and the logotype.

The Studio has two places, Code and Work. Both sit on the same `--ground`,
shaded and grained as above, and neither glows. They are told apart by what
they hold, terminals in Code and documents in Work, and by each place's
ink. The Studio's titles are IBM Plex Sans. Newsreader sets
one title only: a decision's title in the console. `--well` stays the well (a
terminal, code, an input), never the ground of a place.

**One ground, two inks** (the Product Owner's « Deux encres », 16 and 17
October 2026; one ground for both places since 22 December 2026). Code and
Work share the navy ladder of *Ground and ink*: every ground, surface, line
and card is the same in both. Each place has one ink, its *for you* colour
(see *The six states*). In Work that ink is also the accent: links, the
keyboard ring and the lead glaze.

| Token | Code | Work |
|---|---|---|
| `--accent` | `#5CB9C4` | the Work ink |
| the place's ink: `--ink-code`, `--ink-work` | `#6CD0DA` | `#C2D75C` (anis) |
| its tint: `--ink-code-tint`, `--ink-work-tint` | `#173B45` | `#303804` |

`--ink`, `--ink-2`, `--muted`, the amber and every machine state's hue are
the same in both places. Each ink passes one guard: at least 0.08 OKLab from every state
colour and from the other ink, and AA on its ground, on its tint, and as a
fill under `--ground` text. The Code ink reads 10.15 : 1 on the ground and
6.68 : 1 on its tint.

The Work ink is the Product Owner's to pick, in the Studio's settings
(« Réglages › Encre »). Anis is the default and the one this file names. No
ink changes the ground:

| Work ink | Value | Tint | On the ground | On its tint |
|---|---|---|---|---|
| anis, the default | `#C2D75C` | `#303804` | 11.46 : 1 | 7.78 : 1 |
| framboise | `#FB9DC2` | `#4E2235` | 9.31 : 1 | 6.67 : 1 |
| fuchsia | `#F176DA` | `#492441` | 7.26 : 1 | 5.18 : 1 |
| ivoire (stored as `bureau-chaud`) | `#EDE6DA` | `#45423C` | 14.73 : 1 | 8.07 : 1 |

Beyond those layers, a gradient appears in the Studio only as a pattern that
carries information. The patterns are the hatching of an unproved step, La
trame's track and segments, an owed piece, and a legend's swatch. A pattern
is never elevation, and the glaze is never a pattern: it says nothing.

The exact wording a decision would publish is a *well*: `--well` with an
ivory frame and inset shadow. It is a preview, not an outcome, so it never
uses the green *landed* tint. Green appears only where the confirmed action
leads: in the frozen demonstration, the ring at the pointer's tip.

### One material for every window (December 2026)

The Product Owner asked on 26 December 2026 whether it was normal that
windows still had different colours. They no longer do. Every window that
opens over a page (a decision, a dialog, the palette, Settings, a tool's
window) has one ground, one edge, one shadow and one veil. On the phone,
Settings is a sheet, and keeps the sheets' glass.

| Part | Value |
|---|---|
| ground | `--window`: `--strip` at 94 %, over `--glass-blur`, with no glaze |
| edge | 1 px of `--line-strong`, `--radius-panel`; none for a window that takes the phone's whole screen |
| shadow | `--edge-light-glass` over `--shadow-lift` |
| veil | `--veil`: `--ground` at 70 %, over the page and under the window. On a computer it starts under the top bar, which stays lit |
| head | the title at 16 px and 600, in a head of 48 px on a computer and a little taller on the phone, with a cross at its end. A window that only asks a question has a title of 20 px and no head |

- **It stands in the middle, across and down. Only its size changes.** A window
  that holds a page has one height, whatever is in it: 47rem (Settings has
  51.25), less when the screen is lower, never into the bar. A window that asks
  one thing has the height of its content. The palette's top never moves while
  its results change. The notebook stands at the right, beside the page it notes,
  and the new request can be moved: both are written in while the page is read.
- **No veil where the page behind is still used.** Three windows of the Studio
  have none (a new request, the notebook, the tests): the page is read, scrolled
  and pressed while they stand. The new request, which can lie over rows of its
  own colour, adds a 3 px line of the ground and a wider shadow.
- **A window is not a menu.** A menu, and a panel hung from its button, stay
  glass and open at that button. The phone's sheets rise from the foot over
  `--scrim`, `--ground` at 45 %.

## The six states: the reference board's hues, never the site's

A state colours exactly three things: the counter of that state, the badge
that names it, and the left rule of a row or card in that state. Nothing
else on a board carries a state hue. These are the hues the reference
board established; they are not the site's semantic colours and must not
be swapped for them.

| State | Reader token | Hue (dark) | Row tint on navy | Hue (light, template only) | Tint (light) |
|---|---|---|---|---|---|
| running: the mission is executing | `--flight` / `--s-run` | `#E8AE57` | `#36322D` | `#8F5C10` | `#F9EDD8` |
| holds the screen / the bench: running *and* holding the one exclusive resource | `--s-bridge` | `#BDA2E4` | `#2E3049` | `#6B4795` | `#ECE4F6` |
| next: queued, with its rank | `--idle` / `--s-next` | `#99941F` (olive) | `#222925` | `#1A5384` | `#DDE9F3` |
| for you: nothing moves without your decision | `--owed` / `--s-you` | `#F3EDE2` (the ink) | `#393E48` | `#0B1526` (the ink) | `#E4DFD3` |
| landed: merged, or ruled | `--landed` / `--s-done` | `#78C48C` | `#203637` | `#1C6640` | `#DCEBE1` |
| broken: something must be repaired before anything moves again | `--broken` / `--s-broken` | `#EC8A79` | `#372B33` | `#9C3223` | `#F8E1DC` |
| reading expired (not a seventh state: the absence of one) | `--s-off` | `#93A3A1` | `#212B2A` | `#5C6A68` | `#E4E9E8` |

A row tint is the state hue mixed twenty percent into `--surface`, so a
tinted row still sits on navy rather than on the reference board's own
ground. On the light theme the ink is mixed at ten percent instead, since
twenty reads as grey on ivory.

**For you is the ink, not a hue.** Every other state is a machine state:
something a seat, a queue or a merge did. The human is the one object on
the board without a colour, so a *for you* counter, badge or rule is set
in the ink itself: the brightest thing on a dark page, without a hue to
read. A decision card is a *for you* object: its rule, its number, its
labels and its confirm button are all `--s-you`, which is why the card is
the one place where a button is ivory on navy.

**In the Studio, *for you* is the place's ink.** Code sets it in `#6CD0DA`
on the tint `#173B45`, Work in its own ink, `#C2D75C` on `#303804` by
default (*One ground, two inks*, above), so the decider's colour also says which place is
owed. The ink is still no machine state's hue: the guard keeps it at least
0.08 OKLab from each of them. The boards and the shipped reader keep the
ivory.

***Next* is olive, in the Studio and in the kit** (the Product Owner,
27 November 2026 for the Studio, 30 December 2026 for the kit).
*Next* is `#99941F` on the tint `#222925`, the Studio's `--s-queued`: in the
board's template and in the board and desk images. It was the reference
board's blue `#79B4E0` on `#203348`, which the demonstration pages of the
public site still show. Beside the Code ink and the teal accent, a light-blue
*next* read as « waiting for your answer »: « Bleu clair n'est pas la couleur
de "attend une réponse" ? ». The olive reads 5.75 : 1 on the ground,
5.85 : 1 on `--surface`, 5.01 : 1 on `--surface-2` and `--strip`, and
4.68 : 1 on its own tint; a filled *next* badge or button sets the ground on
the olive at 5.75 : 1.

**The olive tint is an exception to the twenty-percent rule.** The rule
would give `#272D21`; *next* keeps the Studio's `#222925`, so the Studio
and the kit show one *next*. The rule stays for every other state.

**The template's light theme keeps its blue** `#1A5384` on `#DDE9F3` for
now: the dark olive reads 2.73 : 1 on the ivory ground and 3.18 : 1 on
white, so a light olive is a colour of its own, still to be ruled.

**Red means broken, and nothing else.** Red is what a reader feels as
"something went wrong", so no state that means "your turn" may use it.
*Broken* is a delivery whose checks are red, a seat that exited on an
error, a bridge that was lost while a claim stood, a reading that failed
or came back short: anything that has to be repaired before the thing it
sits on can move again. It is the loudest hue on the board, and the only
one that is allowed to be loud. A board with nothing broken shows no red
at all; that is the point.

The names adapt to a project (the reference board says *running* where a
reader may say *in flight*, and a French board says *cassé*), but the
seven positions, their hues and what each may colour do not. That is what
makes the states one system across every board that carries the mark,
whatever project it follows.

## The counter bar shows every state, green included

The row of counters at the top of a board carries one tile per state, in
the ladder's order (running, holds the screen, next, for you, broken,
landed), and then the plain counts. A state that is absent that day shows
its zero in its own hue rather than disappearing: a board with `0 broken`
in red and `9 landed` in green says more than a board with neither. Green
is the state that resolves the tension red creates, and a bar that shows
red without green leaves the reader holding it.

Where a sentence already says the day (the Studio's *En bref*), the bar
may be written as one line of counts instead of tiles. Each count is in
its state's hue, in the same order, zeros included, parted by a middle
dot in `--ink-2`. The rule is the same; only the tiles' boxes go. Each
count starts its thread as a tile does.

A demonstration also shows the hand. The frozen board cannot click, so it
draws the pointer on the confirm, the button pressed, and a green ring at
the tip: what the reader would do, and what colour it leads to. The image
of the board that the site and the READMEs carry is cut just below that
card, so it ends on the action rather than on a list.

## What is not a state, and must never look like one

- **A workstream** lives in a panel's frame (its heading and its 3 px top
  rule) and nowhere else. Its hues are muted against the states on
  purpose: `#88A88F #80B8B6 #79A7BD #B2AF8C #B797B2 #A6ACCF`.
- **A pointer** (`issue of #N`, `delivers PR #N`, `waits for #N`) is
  neutral monospace in `--ink-2`. Where something comes from is a different
  question from what is happening to it.
- **A note or banner** (the frozen-demonstration flag, the reader's demo
  note) carries the teal accent, never a state hue. A red rule on a note
  would claim the reader owes something.
- **Why a row is blocked** is a word under its title, never a hue.

## An image of a surface is a door to it

Every image that shows a surface which exists interactively (the board,
the canvas, a reader) is wrapped in a link to that surface and carries the
same button, bottom right, on a strip of `--surface` under the image, never
over it: *Explore the interactive canvas ↗*, *Explore the interactive
board ↗*. The `alt` says the image can be clicked. A bare image of an
interactive surface is a mistake: the reader must never have to guess that
the real thing is one click away. The READMEs, which cannot draw a button,
make the image itself the link and say so in the caption.

## Focus lights the thread, and dims the rest

Every surface that shows more than one object (the canvas, a board, a
reader) answers the pointer the same way. Hover or keyboard-focus one
object and its **thread** stays lit while everything else on the surface
steps back to 18 % opacity, in 160 ms. Nothing is brightened, recoloured
or moved except the object under the pointer, which may lift by 2 px.
Leaving it, pressing Escape, or tapping elsewhere restores the surface.

What a thread is depends on where you start:

- from a **counter**, a tile or a count in a line of counts: every
  object in that state (hover *for you* and only what is owed to you
  stays readable);
- from a **row, card or process**: every object that shares one of its
  numbers (`#131` lights `PR #133` because the row says *delivers PR
  #133*), plus the counter tile of its state;
- on the **canvas**, from a block: its wires, the blocks at their other
  ends, and the refusal note that hangs from it.

A tile with no state (`open issues`) starts no thread. A panel's frame and
heading are never dimmed: the workstream stays as context around its one
lit row. Text is never covered by the effect, and the effect never lies:
an object is lit because it is related, not because it is important.

Every object that can start a thread is reachable by keyboard (`tabindex`),
and focus behaves as hover, plus its outline. `prefers-reduced-motion` removes the
transition, not the dimming.

## A running system shows the work moving

A canvas that draws a production line has to read like one: every wire
carries a train of parcels at one constant speed, and a pipe with nothing
in it is a pipe that has stopped. The parcel takes the colour of its wire
and nothing else enters the palette: a **filled** parcel where something
really runs today, an **outline** on a path that is drawn but not yet
active, the same distinction the teal *next* thread already makes, said
twice so it cannot be missed.

Three rules hold it in place. A parcel passes *behind* a label, never
across the word, so the labels are painted last. Nothing moves under
`prefers-reduced-motion: reduce`: the parcels are not drawn at all,
rather than drawn and frozen. And nothing is drawn in `?export`: the
rendered image has to stay a still picture, identical from one render to
the next.

Speed is a constant of the surface, not of the wire: 24 pixels a second,
one parcel every 22 pixels, capped at sixteen per wire so a long return
loop does not become a bead curtain. One speed for every pipe is what
makes the drawing read as one system, so the number is chosen for the
*shortest* wire, not the longest: the gap between two neighbouring cards
is nineteen pixels, and below roughly a second the crossing stops being a
flow and becomes a flash. The long return loop is slower to complete as a
result, which is correct: it is a margin, not the line. The motion is `calcMode="paced"`,
never `linear`: linear gives every path segment the same slice of time, so
a parcel crawls through a fourteen-pixel corner arc and races down a
three-hundred-pixel straight, and they pile up in the bends, which reads
as a jam, the opposite of what the drawing says.

A parcel fades in as it leaves a card and fades out as it reaches the next,
over a fixed distance (seven pixels) and not a fixed share of the trip, so
the fade is the same everywhere whatever the wire's length. Without it, a
parcel on the nineteen-pixel gap between two neighbouring cards vanishes at
one end and snaps back to the other, and the eye reads a rewind rather than
a flow. It also says the true thing: the work is not gone, it is inside the
card being worked on.

The shape says which family it belongs to, and the fill says whether it
runs: a **rounded square** for the mission itself, a **circle** for the
finding on its way back to the contract, and a **hollow square** on the
path that is drawn but not yet active.

An arrowhead and a moving parcel say the same thing twice, and on a
nineteen-pixel gap between two cards the arrowhead leaves the parcel no
room at all. So the arrowheads belong to the still: they are hidden while
the parcels run, and they come back wherever the parcels do not: the
exported image, and any viewer who asked for reduced motion. For the same
reason the dashes hold still. One motion per line, and it is the work.

## Rhythm: four gaps, and no other vertical number

Airy, not empty. The site keeps four named distances and every margin on
the page is one of them:

| Token | Value | Between |
|---|---|---|
| `--gap-section` | 72 px (48 on mobile) | one section and the next (each side, so 144 px of ground between two titles) |
| `--gap-object` | 32 px (24 on mobile) | a section's intro and its first object: a frame, a grid, a terminal, a card row |
| `--gap-caption` | 16 px | an object and the caption or note that reads it |
| `--gap-para` | 12 px | two paragraphs |

The hero breathes more (88 px above, 64 below) because nothing precedes it.
A grid never ends on an empty cell: the documents grid has sixteen cells
because the sixteenth is the drop-in files, not a hole. When a screen shows
more ground than content between two sections, the fix is the token, not
the section.

### Inside an object: the Studio's scale (December 2026)

The four gaps are the site's, and separate objects. Inside an object, and
between the parts of an application's screen, the Studio has a scale of its own:

**2, 4, 6, 8, 10, 12, 16, 24, 32, 48 and 72 px.** Every padding, margin and gap
is one of them; 0 and 1 px are free. Four have a name:

| Token | Value | For |
|---|---|---|
| `--space-1` | 4 px | an icon and its word in a small mark; a chip's top and bottom |
| `--space-2` | 8 px | controls in one row; the rows of a list |
| `--space-3` | 12 px | the sides of a button, a row or a card; the items of a group |
| `--space-4` | 16 px | a panel's sides; two groups of one panel |

- **A length that lines two things up is written by its parts**, as
  `calc(16px + var(--space-3))`, so the reader sees what it follows.
- **One edge for every view.** Above 640 px, a view's title, its controls and
  its frames end `--page-edge`, 16 px, from the window, whether the view scrolls
  or not. What scrolls keeps its bar inside that edge. On the phone the edge is
  12 px.

### Thresholds: a page changes three times

| Width | What changes |
|---|---|
| 640 px | the phone: one column, 44 px targets, menus that rise from the foot. From 641 px, the computer |
| 900 px | a narrow window: side by side becomes one under the other |
| 1280 px | the whole width: every column has its place |

A new page takes no other width for itself; a few older ones still do,
until they are redrawn. A part that needs one of its own asks
its container (`@container`), in rem or em, with a comment above it that names
the content that stops fitting. The screen it is drawn for first is
1707 × 930, then a tall half screen, 1097 × 1186, then 390 × 844. A page
never scrolls sideways.

## Corners: one radius per role (October 2026)

A corner says what kind of object it is, so every radius is a role, never a
taste. The board demonstrations and the board reader keep their square-ish
2 px; the Studio, an application someone works in all day, takes softer
corners, chosen by the Product Owner on 13 October 2026 after comparing the
same screen at 2 px and at 8–12 px.

| Token | Value | Where |
|---|---|---|
| `--radius-board` | 2 px | the board demonstrations, the shipped board reader, the 3 px state rule's ends |
| `--radius-site` | 10 px | the site's cards, frames and buttons |
| `--radius-panel` | 12 px | the Studio's panels, its windows and the one raised surface of a screen |
| `--radius-control` | 8 px | the Studio's rows, cards, buttons, fields, search and menus; 10 px for a primary button 46 px or taller |
| `--radius-key` | 5 px | a keyboard key shown beside an action |
| `--radius-pill` | 999 px | a state pill and a count |
| `--radius-paper` | 3 px | a document shown as itself (a letter, a quote) on the no-code desk |

A circle stays a circle (an avatar, a dot, a knot on the day's thread).

**What carries a state's 3 px edge has its left corners square** (13
November 2026, the Product Owner's choice after comparing three shapes,
each magnified six times beside today's). A state row, a state card and a
terminal's tab in the Studio's rail have their two left corners square, and
their right corners keep their role's radius (8 px for a row, a tab or a
card). The edge does not move: it stays `inset 3px 0 0` inside
the 1 px border, so it runs straight over the whole height instead of
thinning into the corner's arc. An object without an edge keeps four equal
corners. A row inside a panel is a line and has no radius at all.

## Size, contrast and reach: one floor for every surface (October 2026)

The site, the demonstrations and the Studio read with the same eyes, so they
share one floor. Settled between the Studio's design seats and the site
in October 2026, after a measure of every surface at 1707 × 930, the
Product Owner's screen, and at 390 × 844.

**One type ramp.** Every text size is a step of this ramp, in rem, so a
surface with a text-size setting scales every step at once. Only display
type above 32 px (the site's hero and section titles) sizes itself freely,
and a fluid heading clamps between two steps of the ramp.

| Token | Value | For |
|---|---|---|
| `--fs-xs` | 13 px | tags, eyebrows, counts, a diagram's labels; never in capitals, never tracked (see *Type*) |
| `--fs-sm` | 14 px | secondary text: ages, numbers, notes |
| `--fs-prose-2` | 15 px | secondary prose |
| `--fs-md` | 16 px | body text |
| `--fs-lg` | 20 px | a bar's title |
| `--fs-xl` | 24 px | a step's heading |
| `--fs-figure` | 28 px | a counter's figure |
| `--fs-2xl` | 32 px | a screen's own title |

- **Nothing under 13 px**, mono labels included. A diagram's labels count as
  text at the size they render, at every size the surface supports. Where a
  diagram cannot hold 13 px at phone width, the phone gets the same content
  as a stacked list, not a smaller drawing. An exported image follows the
  rule at the size it is displayed, and carries a text alternative.
- **Every text reaches AA** against what it sits on: 4.5 : 1, or 3 : 1 from
  24 px. On a gradient, contrast is measured against its lightest colour
  under the text. Secondary text is `--ink-2`; `--muted` is never text.
- **A standalone control is at least 28 × 28 px on a computer and 44 × 44 px
  on a phone**, in both directions, width and height, its hit area padding
  included. A link inside a sentence is exempt; a link alone on its line is
  not. An icon button carries its name (`aria-label` and a tooltip) and
  never shrinks.
- **Selection is a thread, or a border's colour with its background where
  needed:** never a border's thickness, never an outer ring, and the content
  does not move by a pixel. A keyboard focus is always visible and never looks like
  selection: it adds a 2 px ring (see « Focus and selection » below).
- **Weights 400, 500 and 600, upright only.** No 700, no italics: emphasis
  is colour or weight 600, never a slant.
- **No em dash** in visible text, nor in a `title`, `aria-label`,
  `placeholder` or `alt`, nor in a document's title. A pause takes a colon, a
  comma or a full stop.

## Focus and selection: one ring, drawn one way (October 2026)

Chosen by the Product Owner on 29 October 2026, after the same defects came
back on every product: rings cut by a scroller, seams in the corners, boxes
moved by a ring. Drafted by the Studio's design seat (round 196).

Every product draws a ring the same way, whatever it means: keyboard focus,
the screen that takes the keys, or the current, chosen, pressed or checked
item. A ring built differently in each view is the source of the cut edges,
the seams in the corners and the boxes that move.

**The rules.**

1. **The ring sits on the edge and goes inward.** It starts at the element's
   border box and goes in. It never sits outside, so no scroller or clip at
   the element's edge cuts it, it never overlaps a neighbour, and it needs no
   room.
2. **It is one stroke.** Its outer curve is the element's own radius, and its
   inner curve is that radius less its width. Never two strokes laid on one
   edge (a border plus a pseudo-element, an outline plus a shadow): they
   antialias separately and leave a seam in the corners.
3. **Nothing moves.** The ring is an outline, a border's colour, or an
   absolutely placed layer. It is never a border width, a padding or a margin.
4. **The border under it takes its colour.** Otherwise the two curves'
   antialiasing shows a lighter or darker arc.
5. **It lies above everything the element holds.** Where the element's
   children are positioned layers that reach its edge (a terminal, a canvas, a
   video), the ring is the element's own top layer: an `::after` laid on the
   border box, with `pointer-events: none`. If the element clips, it clips at
   its border box (`overflow: clip; overflow-clip-margin: border-box`).
6. **The meaning is the width and the colour.**
   - The keyboard: 2 px in the space's accent.
   - On a filled control whose fill is near the accent: the ground's colour, 2
     px inside the edge, so that the fill keeps a rim outside it.
   - The selection, on a card or a mission's row: the element's own 1 px border, in the
     secondary ink. A choice among words or icons, or in a list of names, has
     no border: its thread says it (*What is chosen: « Le fil »*, below).
   - The keyboard on a selected element: one ring, the keyboard's.
7. **Forced colours.** The keyboard is `Highlight` at 2 px and the selection
   `Highlight` at 1 px. A state's own edge keeps `CanvasText`.
8. **One named exception.** A link inside a sentence has no box, so its ring
   sits 2 px outside it, and its line leaves it the room.

The constructions, in CSS:
- **A control:** `outline: 2px solid var(--ring-key); outline-offset: -2px;`
  with the border in the same colour.
- **A filled control:** the same, with `outline-offset: -4px` and the ring in
  the ground's colour.
- **A host whose layers reach its edge:** `::after { content: ""; position:
  absolute; inset: -1px; border: 2px solid var(--ring-key); border-radius:
  inherit; pointer-events: none; z-index: <above its layers>; }`
- **The selection of a card or a mission's row:** `border-color: var(--ring-pick);`

**The checks.**

One test covers every view. It finds the elements by Tab order, by
`aria-current`, `aria-pressed`, `aria-selected` and `aria-checked`, and by a
`data-ring-host` attribute, never by a list of selectors, so a new view cannot
escape it. It checks each ring by its pixels, at device pixel ratios 1, 1.5
and 2, at every text size the product offers:

1. **On the edge:** the ring's outermost device pixel is the border box's.
2. **Never cut:** with the element wholly inside its scroller, the middle of
   each side and the 45° point of each corner are painted.
3. **One stroke:** along each corner's 45° line, no pixel inside the stroke is
   darker than both its neighbours by more than 12 % of the ring's luminance.
4. **Nothing moves:** every box on the page is identical, to 0.01 px, with and
   without the ring.
5. **Above its content:** with a child layer flush to the edge, the ring is
   still painted.
6. **The radius:** the outer curve passes through the 45° point at R(1 − 1/√2)
   from the corner.
7. **Contrast:** at least 3:1 between the ring's pixels and the same pixels
   without the ring.
8. **Forced colours:** the ring is `Highlight`, and a state's edge stays
   `CanvasText`.

## What is chosen: « Le fil » (December 2026)

The Product Owner's choice of 24 December 2026: in the Studio, what is chosen
is said by a thread. The words light up in `--ink`, their icon takes the
place's ink, and a line of that ink runs under them. No frame, no track, no
fill, no heavier weight, and nothing moves.

This thread is a line under a word. It is not the thread of *Focus lights the
thread*, which is the set of objects that share a number.

| Token | Value | For |
|---|---|---|
| `--pick` | the place's ink, `--ink-code` or `--ink-work` | the thread, and the chosen icon |
| `--pick-w` | 2 px, 3 px under forced colours | its thickness |
| `--pick-gap` | 6 px under the letters' baseline; 8 px in a selector | its distance from the words |

- **It is as wide as what it underlines**: from the first letter to the last,
  the icon included where there is one. Under an icon or a figure that stands
  alone it is centred, with a fixed length for the whole group.
- **At rest, the other choices have no thread.** Under the pointer, one comes,
  in `--ink-2`; dashed in `--ink-3` under a choice that cannot be made now. On a
  touch screen there is none. (The Product Owner, 30 December 2026, after
  four days with a pale thread under every choice.)
- **A selector is one box, the same everywhere**: each cell is 32 px high, 44 on
  the phone, with 12 px on each side of what it shows, at 14 px and 500. A page
  places it and never redraws it.
- **Where the thing chosen is a block, there is no word to underline.** A card
  takes a 1 px border in `--ink-2` and a ground one step up; a mission's row the
  border alone; a tile of Settings the ground alone. In a menu, a tick says it;
  a checkbox and a radio are filled.
- **The left edge never says a choice.** It says a state.
- **With the keyboard**, the ring is drawn on the cell's edge and the thread
  rises to stay 2 px clear of it.
- **It is drawn by a border**, which forced colours keep; there it is
  `Highlight`.

## Buttons and menus (December 2026)

**One button.** A page takes the component and writes neither its height, its
padding nor its colours.

| Kind | Look | Where |
|---|---|---|
| button | 32 px high, 44 on the phone; 12 px on each side, 8 px from its icon to its word; 14 px at 500; `--surface-2` under the glaze, 1 px of `--line-strong`, the edge light | every action |
| primary | 40 px high, 44 on the phone; 16 px on each side; weight 600; filled with the place's ink, its words in `--ground` | the one action a place exists for: at most one in a view, and one in a window over it |
| quiet | no ground, no border, its words in `--ink-2` | beside the primary, or in a bar |
| danger | filled with the *broken* hue, its words in `--ground` | only in a confirmation that destroys something. This is the one exception to *Red means broken* |
| icon alone | a 32 px square, 44 on the phone, with no ground; it carries its name (`aria-label`) | a bar, a head |

- **A button acts, a well receives.** A field is a well, 40 px high at least,
  44 on the phone, its text at 16 px. A button is never drawn as one.
- **A button that opens a list ends with a chevron**, 8 px from its edge.
- **A button that cannot be used** loses its fill and takes a dashed border; its
  words stay in `--ink-2`, never an opacity, and the reason stands beside it.
- **A button at work** keeps its box and its width: an arc turns in the icon's
  place.

**A menu never touches its button.** It starts 8 px under it, right edges
aligned, or left edges where the button starts its line; with no room below, it
ends 8 px above. It is a list of rows to pick. A list that is its own bar
unfolded is not a menu: it lies on the bar's line, with no gap.

| Measure | Token | Value |
|---|---|---|
| from its button | `--menu-under` | 8 px |
| its own margin, four sides | `--menu-pad` | 6 px |
| a row | `--menu-item-pad` | 6 px, 8 at the sides; at least 36 px high, 48 on the phone; 2 px from the next |
| an icon and its word | `--menu-item-gap` | 10 px |
| a group's title | `--menu-group-pad` | 6 px above, 8 at the sides, 2 below; 13 px at 600 |
| a foot or a note | `--menu-foot-margin` | 4 px above, 8 at the sides, 2 below |
| the phone's sheet | `--menu-sheet-pad` | 6 px above, 12 at the sides, 14 below and the safe area |

- It is as wide as its words, between 14 and 24rem, and a menu taller than its
  room scrolls: a row never shrinks.
- The tick or the icon has its column only where one row at least has one.
- On the phone it is a sheet that rises from the foot: a grip, then its title.
- ↓ on its button opens it on the first row, ↑ on the last. The arrows move,
  Escape closes it and gives the focus back to the button.
- Over a terminal's live text, it is opaque `--strip` under the glaze.

## How a thing answers: one table (December 2026)

A page writes none of this for itself. Each sign has its own shape, so that two
of them can stand on one thing: **the pointer is a ground, the choice is a
line, the keyboard is an outline.**

One question decides whether a thing answers at all: does a plain click here do
something? If it does, the hand and the effect come on the whole surface that
takes the click. If not, neither comes.

| State | On a row, a card, a tile | On a button | On a selector's cell |
|---|---|---|---|
| at rest | nothing added | nothing added | nothing added |
| under the pointer | a veil, `--over-veil`: `--ink` at 8 % over its own ground. No border changes and nothing moves | its border in `--ink-2`; a quiet one or an icon alone takes `--strip` | its words in `--ink`, a thread in `--ink-2` |
| pressed | the veil at 17 %, `--over-veil-pressed` | it shrinks to 97 %, but for an icon alone | nothing more |
| chosen | a card: the border in `--ink-2` and the ground one step up; a mission's row: the border; a tile of Settings: the ground; in a list of names: the thread | · | the thread, in the place's ink |
| open (its menu is on screen) | · | in a head, or an icon alone: the pointer's look stays | · |
| the keyboard is on it | the ring | the ring | the ring, the thread 2 px clear of it |
| not now | no veil and no hand | a dashed border, the reason beside it | its words in `--ink-2`, a dashed thread under the pointer |
| at work | · | the box stays, an arc turns | · |

- **One thing answers at a time.** Over a button that does something else inside
  a row, the button answers and the row's veil leaves.
- **Under the veil a state's word keeps its contrast**: it is mixed with the ink,
  a quarter of ink under the pointer, 38 % while it is pressed. The row's edge
  keeps the pure hue.
- **A touch leaves nothing lit.** A pointer's look stands only where a pointer
  can hover.
- **An approval, a command or a request is held five seconds**, with its way
  back in the same place. Nothing leaves before, and nothing moves meanwhile.
- **A success leaves by itself after 8 seconds. A refusal stays until it is
  closed**, and what was typed is kept.
- **Time**: 120 ms for the pointer and the press (`--dur-quick`), 160 ms for a
  change in place (`--dur-base`), 500 ms for a notice that leaves
  (`--dur-fade`), all on `cubic-bezier(0.2, 0, 0, 1)`. Nothing bounces. Under
  reduced motion they are 0.
- **Under forced colours** the veil goes and a line says it, 3 px inside the
  edge: 1 px of `CanvasText` under the pointer, 2 px pressed, `Highlight` when
  it is chosen.

## Section heads and bands, the editorial rhythm (October 2026)

The home page reads as a sequence of distinct sections, not one long sheet:

- **The hero headline runs the full width**, up to 118 px, and its amber line
  sits on lines of its own, full stop included (the stop itself stays ivory).
  The introduction and the mark share the row beneath it.
- **Four measured figures close the hero**, on the code track only: they are
  the same figures as *What it runs on*, with the same labels, and the last
  one is a door to the incidents. A reader of the no-code track never meets
  `pull requests`.
- **Every section opens on a head** (`.sec-head`): a 9 px amber square, the
  title on the left, its introduction beside it on the right from 900 px up,
  stacked below that. The head carries the introduction and nothing else; the
  section's object follows at `--gap-object`.
- **Every other section sits on a band** of `--surface` running the full
  width of the window, framed by `--line` above and below. The bands replace
  the rules between sections, so no section carries both.
- **The four failures** show their number large, in Fraunces and the refusal
  red, above their name; their grid has four columns, then two, then one,
  never three and an orphan.
- Heads and grids **rise into place** as they enter the screen (opacity and
  18 px, scroll-driven); they are complete at rest wherever the browser does
  not drive the animation, and `prefers-reduced-motion` removes it.
- **No public surface gives a number of agents.** The team is described as
  one that scales with the work, never by its headcount.
- **A scrollbar never shifts the page**: `scrollbar-gutter: stable` on the
  page and on every area that scrolls.

## Type

Site: Fraunces for display, IBM Plex Sans for text, IBM Plex Mono for
figures, labels and anything a machine wrote. Boards: Newsreader for
display (the reference board's face), IBM Plex Sans and Mono as on the
site. The Studio: IBM Plex Sans for its titles and its text, Newsreader for
one title only (a decision's title in the console), Fraunces for the
wordmark only, IBM Plex Mono as on the site. Counters are always tabular
monospace.

In the Studio, the machine face is for what one copies (a command, a path, an
identifier) and for a number that stands alone, as a counter
does. Words glued to a number take the text face, with tabular figures: « 1 sur 4 », « 24 sept. », « 12 min ».

**No capitals and no tracking on a label, on any surface** (the Product
Owner, 6 November 2026). No label, tag, chip, eyebrow, badge or navigation
link is set in capitals, whether by `text-transform: uppercase`, by
`font-variant-caps` or by capitals typed as such, and none is tracked past
`letter-spacing: 0.03em`. An eyebrow stays a role (`--ink-2` at `--fs-xs`),
in sentence case and untracked. An acronym or a name keeps its own capitals
(`PR`, `MIT`, `GitHub`).

## Where each surface reads its tokens

| Surface | File | Theme |
|---|---|---|
| the site, both languages | `index.html`, `fr/index.html` | dark only |
| the board as it runs (demonstration) | `demo/board/index.html`, `fr/demo/board/index.html` | dark only, forced |
| the shipped reader | `templates/board/board.html` | follows the viewer; light theme kept |
| the reader's demonstrations | `demo/board/reader/`, `fr/demo/board/reader/` | dark, forced |
| the images | `brand/board-demo-dark.png`, `brand/board-demo.fr.png` | rendered from the board demonstration in each language (recipe below) |
| the operating canvas | `demo/canvas/`, `fr/demo/canvas/` | dark only |
| the desk as it runs (no-code demonstration) | `demo/desk/index.html`, `fr/demo/desk/index.html` | dark only, forced |
| the desk images | `brand/desk-demo.png`, `brand/desk-demo.fr.png` | rendered from the desk demonstration in each language |
| the Studio | its `studio/static/tokens.css`, a copy that names the kit commit it was taken from | dark only |

A change to a token is made here first, then applied to every file in the
table in the same commit. An image is never edited; it is re-rendered. The
focus behaviour above is carried by the same short script on every surface
in the table; a new surface inherits it before it inherits anything else.

The Studio lives in another repository. Its copy names the kit commit it
was taken from. Any difference between that commit and this file's `main`
is drift until the Studio's next lot closes it.

On 21 December 2026 this file was aligned on the Studio's own
`studio/static/tokens.css`, at the Product Owner's word: the Code
and Work inks, *for you* in the place's ink, and the olive *next*.
Those values shipped in the Studio before they were written here; from this
date they change here first, like every other token. On 22 December 2026 the
Product Owner took Work off its plum ground and made anis its default ink.
The Studio shipped it on 23 December, and this file follows.

On 30 December 2026 this file took in what the Studio had settled since 25
December: « Le fil », the buttons and the menus, the scale of spaces and the
thresholds, the table of states, and one material for every window.

## Two languages, one skeleton

Rules live in one language: a rule that exists twice is a rule that will
diverge. Narratives live in both, and the board demonstration is a
narrative: `demo/board/index.html` and `fr/demo/board/index.html` are two
files on purpose, and so are `demo/desk/index.html` and `fr/demo/desk/index.html`.

What keeps them from drifting is not one file, it is one skeleton. **The
two pages carry the same tags, in the same order, with the same
attributes; only the text nodes differ.** The French page is not written,
it is generated from the English one by substituting text nodes, so a
structural change made on one side and not the other is a defect that
shows up as a different tag count. The check is mechanical: strip every
text node from both files and the two tag sequences must be identical.
When one page gains a card, the other gains the same card in the same
place, in the same commit.

The URLs mirror the same way. `/demo/board/` and `/fr/demo/board/` are the
demonstration; `/demo/board/reader/` and `/fr/demo/board/reader/` are the
shipped reader. A reader who arrives in one language never lands in the
other, and the language switch at the foot of each page is the only place
that crosses.

## Rendering the board images

Both images come from the same recipe, and both are re-rendered together:
viewport **1020 CSS px wide**, device scale **2.4** (so the file is 2448 px
across), viewport tall enough that the clip is not silently trimmed to it,
the page fully loaded, then a clip from the top down to **62 px below the
bottom of `.decision`**, which lands just under the next section's
heading, with air below it and nothing cut. Saved in **true colour**: a
256-colour palette softens the small state glyphs and reads as blur at
any size.

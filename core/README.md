# The deck contract, new engine

What a deck author writes, and what the reader's browser keeps. This is the contract the
screens are built against; it replaces the old `README.md` for decks that run on `core/`.
The old engine (`app/`) and every deck already running on it are frozen and unaffected.

## What the author writes

```js
window.DECK = {
  key: "my-first-deck",      // written once, NEVER changed: a new key is an empty bucket
  round: 3,                  // this round's number; his answers are kept per round
  title: "…",
  copyPrefix: "…",           // the short human name of the deck: it heads the sent form
                             // AND the page header. Defaults to title; the key is never shown.
  gate: true,                // deck-wide default: is a prepared answer hidden until he answers
  purpose: "…",              // optional: what the deck is for, one line. Goes into a request
                             // for a simpler answer, which has to know what it may drop.

  from: [{ round: 3, t: "…" }],   // LEAVE ABSENT. It is drawn above EVERY card, so he reads the
                                  // same paragraph once per card; he asked for it gone twice.
                                  // A word about the round goes in the chat, not in the deck.

  scales: {                  // declared once, referred to by name
    epworth: { labels: ["never", "slight", "moderate", "high"], note: "…" }
  },

  marks: [                   // the deck declares its own; the engine hard-codes none
    { id: "back",  label: "back",   side: "mine", key: "1" },
    { id: "done",  label: "closed", side: "done", key: "3" }
  ],

  blocks: [
    { n: 1, t: "…", min: "10 minutes", note: "…",
      q: [
        { id: "s1",          // short, stable, unique across the deck
          q: "the question",
          tag: "eyebrow above the answer",
          w: 90,                           // 1-100, how much of the time he has this card is
                                           // worth. ABSENT = always shown, at every level.
          a: "the prepared answer",        // absent = there is no right answer
          n: "notes: his own questions answered, terms explained",       // absent = no such block
          gate: false,                     // per-card override of DECK.gate
          d: "material",                   // an extra plain block under the answer
          reply: { mode: "scale", scale: "epworth" },   // or "text" | "choice" | "none"
          from: [{ round: 2, t: "the assistant's reply to his answer of that round" }],
          simple: { text: "…", removed: ["…"], base: "a1b2c3d4",   // written back by a skill,
                    deep: [{ w: "word", t: "…" }] },               // never by hand: see below
          ref: ["author's notes"]          // never rendered, never sent
        }
      ] }
  ]
};
```

**A card the reader cannot use is dropped, not shown broken.** No `id` means his answer has
nowhere to go; no `q` means there is nothing to answer; a repeated `id` means the second card
would silently share the first one's record. All three are skipped, counted in `model.skipped`,
and named in `errors`. The band on screen says how many were lost and how many loaded. A deck
where nothing at all loads gets the whole card area instead of an empty one.

**`w`, and the three stops it feeds.** An integer 1-100 the author hangs on a card: how likely
it is to be needed in the time the reader actually has. A card with no `w` is **always** shown,
at every stop, so a deck that never opted in behaves exactly as it did before this field
existed; anything outside 1-100 reads as no `w` at all. One weighted card anywhere in the deck
is what puts the control on screen (`model.weighted`), and `DeckModel.shows(card, level)` is the
whole of the filter, so it is checked without a browser.

The control has three positions and no fourth: the whole deck, what matters, only what matters
most. The weight each one cuts at is `W_STOPS` at the head of the slider code in `core/shell.js`
and nowhere else, so the deck is retuned by editing two numbers. It carries no text of any kind
beside it: a word next to a control changes width, and a control whose neighbour changes width
slides sideways under the finger holding it. It is also built once and handed back as the same
node on every render, because `render()` empties the body and was destroying the very control
that had asked for the redraw. A move re-cuts the card list and nothing else. His position, `0`,
`1` or `2`, lives in `<key>:w` in `localStorage`, beside the deck's bucket and never inside it;
a value above the last position was written by the build that had a 0-100 slider and is read as
the nearest stop and put back as that stop on the first load.

**`w` is not in the stamp,** and that is the point of it. The stamp is what the author *wrote*
on the card; a weight is his judgement about the card, and a re-weighted deck coming up «new in
this round» from end to end is the one failure the stamp exists to avoid. Weighting a deck that
had none moves no card's stamp and no card's position: the filter is a view, and the number on a
card in the sent form is still its place in the whole deck.

**Marks.** `side: "mine"` is his side of the line, `side: "done"` is closed. A deck with no
right answer simply never declares a mark meaning «I know it», so the label cannot lie. The
universal «touched / not touched» is computed, never stored and never declared.

**Dead fields.** `code`, `dia` and `dia2` are read and hashed but nothing renders them: they
were the old engine's code sample and its two diagram slots. A diagram now lives inside `a`
(see the markup below), which is the only place it can be aligned. `rev`, `nu`, `seed` and `job`
never existed here at all. Nothing new should be written into any of them.

**«Discuss» is not a mark, and no longer a button either.** Something written in the one field
is the whole of «there is something to discuss»: there is no flag to raise and none over an
empty box. The `discuss` field still exists in the record so buckets written before this, and
buckets brought across by `adopt()`, keep reading.

**The thread has two halves.** His messages live in the record (`msgs`), the assistant's in
`from` on the card. A reply in `from` for the current round is what folds his own answer away
(`M1`): he does not want to re-read himself every time, but the fold opens.

**No `rev`, no `nu`, no `seed`.** His half never enters `data.js` again. The author rewrites
his own half whole each round and bumps `round`.

## The two blocks of a card, and which one is on top

The body of a card is `a` and, above it, `n`.

| written | is | where |
|---|---|---|
| `a` | the direct answer to the question on the card | the lower block, always |
| `n` | the notes: the answers to his questions about that answer, and the terms in it | the upper block, only when it is written |

They are two boxes and not one column, because one column is what this replaced: the answer to
the card mixed in with the side answers until neither could be found. The notes stand above
because they are what he asked about last and what he is coming back to read; the answer stands
under them because it is the thing the card is, and the thing that is still there when he
scrolls. 16 px between them, the same 18 px above the first of them as any block of the card.

The upper block is drawn in a tint of its own (the answer is warm neutral, «from Claude» is warm
accent, the notes are the cool one) and is the only box on the card that wears a name, a small
muted «Notes». It carries one because it is the exception: the answer needs no label, since
the card is the answer, while a block of side answers standing over the answer does have to say
what it is.

`n` takes exactly the markup `a` takes: paragraphs, `Diagram:`, `Flow:`, `Tree:`, pills,
`_asides_`, and a pointer at another card. Both are rewritten whole by the author every round
and never appended to; neither one ever travels in the sent form.

**The gate covers both.** Behind a shut gate the notes are not drawn at all: they are written
about an answer he has not been shown yet, and half of them give it away.

**`n` is in the stamp,** so a rewritten note is «new in this round» exactly like a rewritten
answer. It joins the stamp only when it is actually written, so every card that carries no `n`
hashes to the number it hashed to before the field existed; a stamp that shifted by one
separator would have turned every card of every deck new on the next load. `core/selftest.js`
pins that number.

**`n` has no say in the form.** The four forms are derived from the answer, the gate and the way
he answers; a card is `recall` or `read` because of `a`, never because something was
explained above it.

## The four forms, derived and never declared

| prepared answer | gate | reply | form |
|---|---|---|---|
| yes | on | not `none` | **`recall`** |
| yes | off | any | **`read`** |
| yes | on | `none` | **`read`** (a gate with nothing to pass is a bug, not a form) |
| no | n/a | not `none` | **`self`** |
| no | n/a | `none` | **`talk`** |

## The markup of a prepared answer

`a` is written in seven rules and nothing else is markup. The model returns a tree of runs, never
a string of HTML, and the shell turns it into text nodes, so an author's text has no path to
`innerHTML`.

| written | means |
|---|---|
| a blank line | a paragraph break |
| `**phrase**` | the one or two phrases that carry the card |
| `_phrase_` | the aside, the part he may skip |
| `http://…` or `https://…` | a link, and the only rule with no marker around it |
| a line that is exactly `Diagram:` | opens a monospace block, closed by the next blank line |
| a line that is exactly `Flow:` | opens a drawn flow, closed by the next blank line |
| a line that is exactly `Tree:` | opens a drawn decision tree, closed by the next blank line |

The tokens in the active strings table also work: a table may name its own spelling of the three
under `blockTokens`, and a deck written in those parses exactly as it always did.

Everything inside a `Diagram:` block is kept character for character, so columns line up: that is
the only place alignment is preserved. The heading line must be exactly `Diagram:`, nothing else
on it, or it is ordinary prose. The same is true of the two headings below: a line that only
*begins* with `Flow:` is a sentence.

### Tags, and the colour they carry

Four tags, and nothing else is a tag: `[iOS]` blue, the server tag orange, the network tag
green, the database tag purple. The last three are spelled in the language the decks are written
in; their literals live in `TAGS` in `core/model.js`, written as `\uXXXX` escapes for the same
reason every other such literal there is. Anything else in brackets reads as untagged and draws
neutral grey, because one mistyped tag must not stop a diagram from drawing.
`DeckModel.tagKey(raw)` gives `"ios"`, `"srv"`, `"net"` or `"db"`, and `""` for a word that is
not one of the four.

A tag works in two places. In a diagram it prefixes a node and paints its box: the tag's own
word is never printed, the colour is what it says, and it is on `title` so hovering recovers it.
In a sentence, `**[iOS]**`, a tag alone inside bold, draws as a coloured pill instead of a
bold phrase, brackets and all. Plain `**bold**` is still plain bold.

### `Flow:`, boxes and arrows

Each line after the heading is one row. Nodes are separated by ` -> ` (space, arrow, space); a
node is plain text with an optional `[tag]` in front of it; a label on an arrow is written in
braces right after it. A line starting with two spaces is a branch and draws indented, hanging
from an elbow.

```
Flow:
[iOS] phone -> {60 ms} CDN -> balancer -> Postgres
  balancer -> {miss} replica
```

(`CDN`, `balancer` and `Postgres` stand untagged here only so the example carries no literal
from the decks' own language; in a real answer each of them wears one of the three tags above.)

**A branch says where it comes from by repeating that node,** and the repeat is drawn as a
ghost: dashed, pale, unfilled, «the same node as the line above» on hover. The node is looked for
anywhere in the row above, not only at its end, and it has to match in both word and tag: the
same word under another tag is another box. Drawn like an ordinary node the repeat reads as a
new box, and the whole branch then reads as an arrow out of whatever stood first in the row
above; `ghost: true` on that node in the parsed row is what the screen draws from, so the check
is a check on the model and needs no browser. A branch whose first node repeats nothing, or that
is one node long, marks nothing.

Rows wrap rather than scroll sideways: each arrow is glued to the node it points at, so a row
too wide for the card breaks between pairs and no arrow is ever left pointing at a line end.

### `Tree:`, a decision tree

Two spaces of indent per level. A line ending in `?` is a question and draws bold with a «?»
chip. A line of the shape `<condition> -> X` is a branch: the condition is the quiet word, `X` is
a box and takes a tag like any other node. Any other line is plain text at its level.

```
Tree:
Are the data needed offline?
  yes -> a local database
    Are there many of them?
      yes -> SQLite
      no -> [iOS] UserDefaults
  no -> go to the server every time
```

A level is a real nesting, not an indent: the guide line down the side of a branch is that
branch's own left border, so it starts and stops exactly where the branch does.

### A pointer at another card

Nothing is written for this: the author points at a card the way he always did (the word for a
card, in one of three endings, then NN) and the shell turns that inside a prepared answer into a
control that opens card NN. NN is the number on the cell in the rail, the only number of a card
the reader has ever been shown. The pattern is `CARD_REF` in `core/model.js`, written in `\uXXXX`
escapes like every other literal there. `DeckModel.refSplit(run)` is the whole of the decision
and it is checked without a browser: three endings and no others, so the genitive and the counted
form stay prose, a bare number stays a number, a word that merely ends in the pointer word points
at nothing, and a number no
card carries is left as the text it is: a broken link is worse than a sentence. A pointer written
inside `_…_` stays an aside; one written inside `**…**` is left alone, because a bold run is
already a marker and may be a tag.

Following one **marks nothing at all**, on either card: it is not an answer, not a mark, and not a
leave, so the set of blocks he has read is untouched by it. For the length of that visit a small
`← back to NN` stands on the card's header line; the next move he makes by any other means ends
the visit and takes it away.

### A link

The only rule that reads the thing itself instead of a marker around it, because nobody wraps an
address in anything: the author pastes the URL and expects to press it. `http://` or `https://`
and then anything that is not a space, and nothing else. A bare `www.`, a host with a port and no
scheme, an `@` address and any other scheme all stay prose, deliberately: a rule that misses a
link costs one copy-paste, a rule that swallows a sentence rewrites an answer already written.

What a sentence puts after a link is not part of it. `. , ; : ! ? ) » ] } " '` come off the end of
the match and stay in the paragraph as themselves, so «…see https://host/a.» links to `https://host/a`
and keeps its full stop. `https://` with nothing left behind it after that trim is a word, not an
address. Nothing else is done to it: the `href` is the characters the author typed, with no scheme
added, nothing normalised and nothing encoded.

The nesting is the decision the card pointer already made, for the same reason. A link written
inside `_…_` stays an aside and is drawn as one; a link written inside `**…**` is left alone as
bold text, because a bold run is already a marker and may be a tag. Inside a `Diagram:`, a `Flow:`
or a `Tree:` nothing inline is read at all, so an address there is the characters it is.

A link run is the one run that carries a third field, `u`, the address, and it is never merged
into the run beside it. On screen it is an `<a>` with `target="_blank"` and `rel="noopener"`: a
card may hold an answer he is in the middle of typing, and a click that navigated this tab away
would take the unsent draft with it. It wears the page's own accent colour, the one every `a`
already has, and the same thin rule under it as the card pointer, since the two are the same
gesture standing in the same prose.

### Air

A paragraph is 14 px under the one above it, a block of the card 18 px, and every diagram takes
16 px above and below, never doubled at the ends, where the box around the answer already pads.

An unmatched `**` or `_` stays the literal character it is: a half-typed marker must look like a
typo, not eat the rest of the card. The `_` rule is narrow at the opening end so Swift survives it
and wide at the closing end so prose does. An **opener** stands at the head of a line, after
whitespace, or just inside `«`, `(` or `"`, and has a non-space behind it. A **closer** has
anything solid in front of it (a letter, a digit, `%`, `»`, a full stop) except those same three
brackets, and behind it nothing but the end of the line, whitespace, or one of
`.` `,` `;` `:` `!` `?` `)` `»`. So `os_signpost`, `user_id`, `func set(_ k:` and `report(_:)` all
pass through untouched, `report(_:)` beside `setOverlay(_:)` does not pair the two brackets up,
and `_You said: 2%_.` is the aside it was written as instead of a literal underscore at the head
of a sentence.

Answers written before this renders the same as it always did: plain lines, blank lines between
paragraphs, diagram headings. Nothing has to be migrated.

```js
DeckModel.markup(text)
// [ { kind: "p",   lines: [ [ { t: "text", b: false, i: false } ] ], src: "text" },
//   { kind: "dia", head: "Diagram:", lines: [ "1M DAU -> 115 rps" ],
//     src: "Diagram:\n1M DAU -> 115 rps" } ]
```

`src` is the block's own source, trimmed, and it is what a per-block hash is taken of; see
«the blocks he has read» below.

## Simpler, and never longer

Once an answer is shown, he can tap a word he does not understand (a dotted underline), or
select a phrase and pick «not clear» or «simplify this piece» from the small toolbar over it. A
bar at the foot of the card counts what is marked and how many words the answer has now; its
button builds a request for a simpler answer. The marks are kept per card, against the stamp
of the text they were made on, so a rewritten answer strands them instead of laying them over
other words. Nothing of this exists behind a shut gate: the answer comes first.

**The page never runs a model.** The request is a filled form he copies, built in `send.js`
beside the round's form and copied the same way. Its first line is a fixed token, so a receiver
can tell it from a round's answers without reading the rest:

```
[own-words simplify]      a simpler answer: carries `budget: N`, the marked words and pieces
[own-words deeper]        a note on one word: carries `word: …`, at most 40 words
```

The field lines under the token (`deck:`, `card:`, `base:`, `budget:` or `word:`), the token and
the reply block are a protocol and read the same in every language; everything around them goes
through `S()`. The request carries the deck's title and `purpose`, the question, the text it is
made from, what is marked, and the eight rules the receiver must follow:

1. At most `budget` words, hard; about two thirds is the aim.
2. Every marked word is replaced with plain words, or kept with a gloss in brackets of at most 6 words.
3. No new unexplained terms.
4. Every marked piece is rewritten in plain words, same facts.
5. Details the deck's purpose does not need are dropped and listed in `removed`.
6. No fact that is not in the original; the core claim and any one-line rule stay.
7. «Simpler still» is the same request made from the simpler text, with its own count as budget.
8. «Deeper on a word» is a note of at most 40 words, shown under the answer, never merged into it.

**`budget` is the word count of the text the request is made from**, and `DeckModel.words()` is
the only counter, so the request and the check can never count two ways: a token with at least
one letter or digit in it is a word, a lone dash or an arrow is not. `base` is always
`DeckModel.stamp(card.answer)`, the stamp of the answer, also when the request is made from a
simpler version.

**The reply comes back one of two ways.**

- *Into the deck file.* A skill that has the deck on disk writes `simple` on the card and never
  touches `a`. A note on a word goes into `simple.deep`; with no `simple` on the card yet there is
  nowhere to hang it, and the skill hands the block back to be pasted instead.
- *Pasted into the page.* The request ends by asking for one fenced block, which the page reads
  with `parseReply()`:

  ````
  ```own-words
  kind: simple
  card: s1
  base: a1b2c3d4
  text:
  the simpler answer, as many lines as it needs
  removed:
  - a short phrase per dropped detail
  ```
  ````

  A note has `kind: deeper`, a `word:` line and no `removed:`. The last block in the paste wins,
  since a pasted request carries a blank one of its own, and the block's body without its fence
  is enough. What is read is kept in this browser (below).

**The page keeps the budget, whatever the receiver did.** `check()` refuses a reply for another
card, one made from an answer that has since changed, one with no text, and one with more words
than its budget, and says which; a refused reply is never shown. The same count is applied again
when a version is drawn: `DeckModel.simpleNow(card, local)` shows a version only while its `base`
is the stamp of the answer as it is now, and one over the answer's count is not shown but
explained. Between a version in the file and one pasted here, the paste stands until the file
brings a version it had not seen when the paste was made.

**`simple` is not in the stamp.** It is made from the answer; it is not something the author
wrote on the card, so a card that got a simpler version is not «new in this round». When one
stands it is drawn in the answer's place with its glosses muted, a line «was X, now Y words», a
fixed-label toggle for the original, the dropped details folded to one line, the notes on words,
and a primary button that takes him to his own answer box: the point of a simpler answer is to
answer the card in his own words.

## The four ways to answer

`text` (default) · `scale` (a deck-declared scale, stored as the index of a label) ·
`choice` (`options`, plus `many: true` for several) · `none`.

**The line under the answer box** on a first open («nothing leaves here until you copy the
form» on the left, «next up, question N» on the right) stands at opacity .25 in both themes, one
inline style on the row: he dictates into the box, and full-ink text under it pulled his eye.

**`none` still takes a comment.** A card with nothing to answer (an instruction, a plan, a
topic to talk about) carries a small always-visible box labelled «Comment» at the foot of the
card, in the quiet frame of the form's «anything else» box. The reader goes through the whole
deck in one pass, writes a correction or a remark under any card, and the form carries them all
back so the deck can be rewritten in bulk. What he types goes into the record's own `note` field
(`store.setNote(id, text)`), never into `draft`: a comment is not an answer, so it passes no gate
and does not count as «written» for the queue. It does make the card touched, draws the dot on
its cell, and is printed in the form under its card as `Comment: …`. The box is deliberately not
a `.field`: that is the class the page puts the cursor into on every card, and a cursor parked in
a comment box would swallow the single-letter keys.

## What the browser keeps

One `localStorage` key, one JSON object:

```js
{ v: 2,                         // schema; a bucket below it is migrated once, on load
  cards: { "s1|3": { … } },     // key = question id + "|" + round number
  extra: { "3": "free-form box for that round" },
  prefs: { theme: "…", review: false },   // review = «repeat everything», per deck
  flags: { "s1": { prio: false, diff: true } },     // per card, NOT per round
  read: { "s1": ["a1b2c3d4", "…"] },               // per card, NOT per round
  simple: { "s1": { marks, ask, got, deep } } }     // per card, NOT per round
```

Beside it, and never inside it, one more key: `<key>:w`, his position on the three stops as a
bare number, `0`, `1` or `2`. It is out of the object on purpose. The store performs exactly one
migration and that migration throws `read` away; a number about what is on screen has no
business in the object his answers live in, and nothing in the export, the import or the wipe
has to learn about it. A missing or unreadable value is 0, which shows the whole deck.

Per record:

| Field | Meaning |
|---|---|
| `my` | his final wording for this round |
| `draft` | what he is still typing |
| `val` | the value for a scale or a choice |
| `mark` | one deck-declared mark id, or `null` |
| `discuss` | dead: the old «discuss» flag, still read, never raised again |
| `msgs[]` | his own messages, `{t, at}`; the assistant's half never travels here |
| `told` | how he passed the gate: `"my"` or `"skip"` |
| `note` | the comment on a card with reply `none`; absent on every record written before it, which reads as no comment |

The sent form prints an unsent `draft` too, prefixed «(draft, not sent)»: a card he typed on and never passed through the gate is otherwise a «1 answer» line over nothing.
| `sent` | the round in which this record was last included in a send |
| `seen` | the stamp of the authored half of the card as he last saw it |
| `qs` | the question as it was worded when he answered it |
| `at` | last write, milliseconds |

**Two flags per card, and they outlive the round.** `flags[id]` holds `prio` and `diff`, and
`store.flag(id, name, value)` is the whole api: `undefined` reads, `null` clears, a boolean
sets. Both are three-valued on purpose (unset, `true`, `false`) because «not decided» and
«decided to put it off» are different things and only the second one may put a card aside.

| flag | `true` | `false` | unset |
|---|---|---|---|
| `prio` | priority | set aside | not decided |
| `diff` | hard | not hard | not decided |

**The screen offers two of those five cells and no more.** There are two pills under the card,
«set aside» and «hard», each on or off, and neither ever renames itself: a control whose label
changes is two controls wearing one button. «set aside» on writes `prio === false` and off clears
the flag back to unset, so «not decided» survives; `prio === true` has no button any more and is
never written from the screen. «hard» on writes `diff === true` and off clears it the same way.
A bucket written earlier that holds `prio === true` still reads, and still means «not set aside»,
which is what it always meant.

**The blocks he has read, and the indent they earn.** He rereads whole cards because nothing on
one says which part of it he has seen before. The rule is the one code uses: a block of the answer
he has already been shown is indented 20 px and dropped to .6 opacity (`.seen`), and a block that
is new or rewritten stays flush left at full contrast. The unit is a block of `markup()` (a
paragraph, a `Diagram:`, a `Flow:`, a `Tree:`) and never a line or a card.

```js
DeckModel.blockHashes(card.answer)   // one hash per block of one field, in the order they render
DeckModel.cardHashes(card)           // both blocks of the card: `n` first, then `a`
store.readBlocks(id)                 // the set recorded at the last arrow
store.markRead(id, hashes)           // write it whole
store.marksRead(route)               // does this way out of a card record it: "arrow" and no other
store.leaveRead(id, hashes, route)   // the leave: markRead, but only on a route that records
store.wasRead(id, hash)              // the whole of what `seen` means on screen
store.forgetRead()                   // «reset what you have read» in the settings panel
```

A block's hash is `DeckModel.stamp` of that block's own trimmed source, the same hash the card's
stamp is made with, because «this piece changed» and «this card changed» are one question
asked of two sizes of text. `markup()` puts that source on every block as `src`, and the hashes
are taken from there rather than from a second split on blank lines: a `Diagram:` heading opens a
block with no blank line in front of it, so a naive split would hash text the screen never drew
as one thing.

**One set per card, not one per field.** `cardHashes` is what the leave records, and it puts the
notes first because that is the order they are drawn in; the order lives in the model so
«above the answer» is checked without a browser. A block the author moves out of `a` and up into `n`
word for word keeps its hash and goes on reading as seen, which is the whole reason the set is
not split by field. The same indent-and-dim applies inside both boxes.

**The set is written once, when he presses the arrow,** and it is written whole: the hashes of the
text as it stood at that moment, nothing older. That is the bound: it can never be longer than
the number of blocks on the card. A rewritten block falls out of it by itself, because the old
hash is no longer in the text and the new one was never recorded, which is exactly what makes the
rewrite read as new.

**Only one gesture records, and it is his.** A card counts as read when he goes on to the next one
through the `›` on the card, which is the same press that writes his answer; `store.marksRead`
holds that closed list of routes and `"arrow"` is the only name in it. Opening a card, a cell in
the rail, the search, a pointer in the prose, `×`, «reread», `J` and `K`, and closing the page
record nothing at all. Two guards sit on top of that: the card the page merely **opened on** is
not a card he arrived at, and a card left with the **gate still shut** showed no answer, so
nothing is recorded and, just as important, nothing is cleared. The rule was twice a side effect
of navigation instead, first any card walked past and then any card he had typed in, and both
times he came back to a deck where every card was dimmed and nothing said what he still had to
read.

It is per card and never per round, beside `cards` for the same reason `flags` is. It rides in
the export file, which is his only backup of this browser, and it is nowhere in the sent form: a
list of hashes is a note about what he looked at, not a word he wrote. A merge fills in only the
cards this browser has never recorded; merging two sets would be the one way this can grow
without bound. An older bucket with no `read` key reads as nothing-read.

**`simple` is per card for the same reason:** the marks on a text, the last request built from
it, the version pasted here (`got`, with the `base` it was made from) and the notes on words. The
shell owns the shape and `store.simple(id, value)` keeps it: `undefined` reads a copy, `null`
clears, an object is written whole. It rides in the export, a merge fills in only the cards this
browser has none for, and an older bucket with no `simple` key reads as nothing marked. It is
not a schema change: nothing in it is migrated and `SCHEMA` stays at 2.

**The wipe at `v: 2`.** A bucket written under an older schema carries read sets made by the old
rule, and fixing the rule cannot undim them: it stops new marks and leaves the wrong old ones
standing, which is a deck that still comes up read from end to end. So the first load under
`SCHEMA = 2` drops `read` whole and writes the new number back in the same breath, once per
browser. Read sets and nothing else: answers, drafts, marks, messages, toggles, prefs and the
free-form box all come across untouched. This is the only migration the store performs, and the
next one has to be a decision of the same size.

`store.setAside(id)` is `diff === true || prio === false`, and that is exactly what the
«set aside» filter shows. The normal queue ignores both flags: a card he called hard still
comes round, it is simply findable as a group. They sit outside `cards` because a decision about
a card is about the card, not about the round it was made in, and a new round must not silently
forget it. An older bucket with no `flags` reads as all-unset, and an older engine ignores the
key it does not know, so nothing is lost in either direction.

## The queue, and what «reread» does to it

The queue is derived in `store.js` and nowhere else, so it can be checked without a browser. It
is given the *side* of the mark the card carries and never a mark id, because the deck declares
its own marks and the engine must not know one by name.

```js
store.wrote(id)            // his own words this round: `my` or `draft`, trimmed
store.reread(id, side)     // side === "mine" && !wrote(id)
store.hidden(id, side)     // reread(id, side) && !review()
store.review(on)           // read, or turn «repeat everything» on; kept in this deck's prefs
store.inQueue(id, side)    // the whole of what «in the queue» means
```

| the card carries | in the queue |
|---|---|
| a `side: "done"` mark | no, for good: the cell greys and strikes through (`.shut`) |
| a `side: "mine"` mark, nothing written | **no**, and hidden: the cell greys and strikes through |
| a `side: "mine"` mark, something written | yes, and the sent form does not call it a reread |
| `told === "skip"` with no answer | yes |
| anything else | only if he has not touched it |

**Every handled state has a cell state.** A card closed with × used to wear only the «touched»
look, which on the light theme is a white cell beside a transparent one and read as no change
at all. It now carries `.shut`, the same strike and fade as a hidden card, whatever «repeat
everything» says, because closed stays closed. The two struck looks are told apart on hover: a
cell with a mark carries the mark's own label as its `title`.

**Hidden is derived, never stored.** `hidden = reread && !text.trim()`. Pressing ↻ always records
the mark, so nothing he did is lost; what the empty field decides is only whether the card is
being offered to him right now. The moment he types into it the card is back, with the mark still
on the record, and «reread» over an answer he has already written is not printed in the sent
form at all: he pressed it to read the reply first, not to say he failed the card.

**The sent form says what the rail says.** Each touched card's line carries its mark and, when the
card is hidden (a `side: "mine"` mark over nothing written, review off), the word for hidden
beside it: `02 · … [reread · hidden]`. A comment follows on its own indented line.

**«Repeat everything»** is one fixed-label toggle in the rail's footer, with the number of hidden
cards beside it. On, every hidden card is back in the queue and every cell is normal again;
closed cards stay closed, because review is about what he put off, not about what he finished.
It is a `prefs` entry, so it is per deck and survives the reload, and it is off screen entirely
when nothing is hidden and the mode is off.

Both the number in the rail's header and the per-stack counts read `inQueue`, so they exclude
hidden cards unless review is on. `J` and `K` walk past a hidden card the same way «Next»
skips it. Clicking its cell still opens it: hiding a card from the queue is not hiding it.

**Rounds.** A previous round is simply an older key. Nothing is overwritten and nothing is
hand-copied into `data.js`, which is what `norm()` and `msgsOf()` used to exist to hide.

**«New in this round»** is `seen !== card.stamp`, where the stamp is a hash of everything the
author wrote on that card. No `rev` bookkeeping, and no mark is ever destroyed to raise the
badge: the mechanism that cost 34 «reread» marks on a live deck is gone rather than fixed.

**«was · round N».** When the author rewrites a question, the deck file carries the new wording
only. The old one survives because `see(id, stamp, question)` photographs the question at the
moment he answers it, into `qs` on that round's record. `asked(id, nowText)` hands back the
newest earlier round whose photograph differs. Nothing is asked of the author, and the round
summary counts «rewritten» from the same source. «New» is deliberately not counted: a card he
never opened is indistinguishable from a card that did not exist, and a number nothing on disk
supports does not go on screen.

**Undo is one step and lives in memory.** `put(id, record)` writes a record back verbatim,
timestamp included, and `put(id, null)` removes one that did not exist before the action. He
undoes a misclick, not a session, so nothing about it is persisted.

**Two tabs, one bucket.** Every tab of a deck holds the whole bucket in memory. It used to write
all of it back on every save, so a tab opened earlier and left standing drew a form of untouched
cards and, on its first write, put that old picture over everything another tab had done since.
Two things now stop that, both without reshaping anything on disk:

- *Read, merge, write.* `save()` reads the bucket fresh and lays onto it only what this tab
  changed since it last read or wrote: the difference between a private copy of that moment
  (`base`) and memory, key by key in `cards`, `extra`, `prefs`, `flags`, `read` and `simple`, and
  field by field inside a record. A record this tab created is compared with `blank()`, so its
  untouched defaults never clear a mark another tab set. Something removed here (an undo, the
  wipe) is removed only if the other tabs left it as it was. Two tabs editing the very same field
  is the one case that is still last-writer-wins. A bucket that cannot be read is written over,
  exactly as before.
- *Listen.* The shell listens for the `storage` event on the deck's key and reads the disk again
  when a tab becomes visible; `store.reload()` takes the bucket from disk (any unwritten change of
  its own still laid on top) and says whether anything changed, and only then is the page redrawn.

**Failed writes are reported.** A full quota used to be swallowed; `onError("write", e)` now
fires, because that is the one condition under which his answers silently stop being saved.

## Moving an old deck across

`store.adopt(oldBucket, round, mapMark)` reads a bucket written by the old engine and lays it
down as round-keyed records: `status` maps onto a declared mark through `mapMark`, `talk`
becomes the `discuss` flag, and only his own messages travel. It never writes to the old key.

## Checking it

```bash
node core/selftest.js
```

524 checks, no browser and no dependencies. Real decks are never opened for testing, because every
load writes into his real storage. `decks/_lab/` exists for that, and its two deliberate
errors are what the deck-error screen is built against.

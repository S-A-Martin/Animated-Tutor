---
name: animated-tutor
description: Turn a subject supplied by the user into a researched, evidence-based, narrated, self-running animated explainer in one offline HTML file, in the spirit of 3Blue1Brown or Branch Education. Use when asked for an animated tutor, an animated or cinematic explainer, or a visual journey through a real system, algorithm or process.
---

# Animated tutor

Make a film that teaches. The user names a subject; you research it until you understand the mechanism, find a picture for every idea and deliver **one self-contained `.html` file**: a narrated, self-running documentary that a viewer can copy to any machine, open offline in a modern desktop browser and watch from beginning to end without clicking.

**The brief** is the subject plus any constraints the user gives (the text after the skill command, such as `/skill:animated-tutor` in pi or `/animated-tutor` in Claude Code). Take the subject, audience, implementation, worked example, length and output path from it when supplied. There is no default subject: if neither the request nor the conversation names one, ask. Otherwise default to 8–12 minutes and a descriptive `<subject>-tutor.html` in the requested workspace, and never overwrite unrelated work. Example brief: *How SQLite finds one row by rowid in this checkout. Follow a read from the root page to the returned row; aim for nine minutes.*

Deliver the film itself. It is not a source-code walkthrough, documentation site, interactive debugger, collection of diagrams, slide deck, report or software project. Research notes stay internal; deliver no companion files.

## What a good film does

- **It teaches the way the best animated explainers do.** Think of 3Blue1Brown building intuition one picture at a time, or Branch Education opening up a real machine. The picture carries the idea, and the narration says where to look and why.
- **It is maximally truth-seeking and evidence-based.** Every claim, label and arrow rests on evidence you checked (the source, the artifact, a measurement or a primary document), not on memory or a summary. Treat your own model as a hypothesis, look for what would prove it wrong, and say plainly what is illustrative, uncertain or unverified. When a picture and the truth disagree, change the picture.
- **It reasons and explains from first principles.** Work out why the mechanism must behave as it does from its fundamentals (the governing rules, the real data and the constraints), not from analogy, jargon or received wisdom. Then explain it the same way: start from those fundamentals and let each step follow from the last, so the viewer could re-derive the result and the answer feels obvious in hindsight.
- **It is concrete.** It follows one real item through the whole system and shows the actual data: bytes, names, sizes, timings.
- **Every idea gets a picture shaped like its mechanism.** If every chapter is a few boxes with an envelope moving between them, the film has failed, however accurate its captions. Give the pictures as much care as the research.
- **It feels like its own subject.** This skill will make many films. They share a house style, the player, but not a shape: invent the pictures this subject needs.
- **It stays flat unless depth is the point.** Most mechanisms read best as 2-D pictures (section 2).
- **It is one file.** Player, pictures, data, narration and music all live in the HTML; nothing is fetched from anywhere else.

## Workflow

1. **Read the brief** and settle the subject, audience, length and output path.
2. **Research the subject and build your internal model** (section 1). Search the codebase and local artifacts first; go online for primary sources when they are not enough.
3. **Find a picture for every idea** (section 2): design from the mechanism, then search the gallery for forms, techniques and examples to reuse or adapt.
4. **Storyboard and budget** the film (section 3), and **direct** it as one continuous story (section 4).
5. **Build it from the player** (section 5): copy `assets/gallery.html`, keep the player, and replace its examples with your chapters.
6. **Check it and hand it over** (section 6). If you can drive a browser, check the film in one.

Nothing outside this skill's folder is required: making a film needs only reading and writing files, and watching it needs only a browser. Use whatever else your environment offers (a shell, a scripting language, web search, browser automation) where it helps, and say what you could not do without it, but never make the film or its checks depend on it.

## 1. Understand it before drawing it

Research like a careful scientist: every step of the mechanism should make sense from the rules that govern it (the code, the format, the protocol, the arithmetic, the physics). If you can explain a step only by quoting a name or a document, keep digging until you can say why it must happen.

1. **Establish which system you are explaining.** Identify the actual version, variant, configuration and entry point. Search the codebase and local artifacts before anything else. For software, read the real source, including relevant local changes, build selections, callers and downstream consumers. A compiled-in capability, an API name or a README example does not prove that the selected path uses it. If the requested and investigated variants differ, say so early; don't splice two implementations into one story.
2. **Choose one thing to follow.** Use a real, non-sensitive record, request, sample, signal or other identifiable unit. Inspect the input itself where possible. Record a small piece the viewer can follow by eye: a key, offset, timestamp, field or value with units. Follow it all the way to an observable outcome, not just the last function call. For a conceptual subject without a codebase, use a worked example grounded in the governing rules or primary literature; label synthetic inputs.
3. **Build a private map of the data *and* the system.** For each step record `actor | input and location | action | output and location | evidence`. How does each actor reach the next: function call, system call, message, interrupt, shared memory? On each boundary, name what actually crosses: payload, reference, command, reply or nothing. Who creates, owns, reads, changes and releases the state? What orders the next step: a clock, queue, acknowledgement, lock or physical event? Separate setup from steady state and logical order from execution order where they differ. For non-software topics, map the corresponding agents, quantities, transformations and dependencies instead of inventing software machinery.
4. **Validate the arrows and the explanation.** Trace both ends of each important handoff. Cross-check a worked transition against actual bytes, arithmetic, existing observations or an independent source. Research the underlying format, algorithm or physical principle as well as this implementation. When local evidence is insufficient and you can reach the web (switch on your harness's web tools if they are off), consult primary sources: versioned upstream source, a standard and its section, a vendor manual or an original study. If you cannot reach them, leave the claim out or label it not verified. Never put private project details in search queries. A standard says what is allowed, not what this implementation did; a counter measures only the event it counts.
5. **Collect the real values you will show.** Bytes, field values, names, paths, revisions, sizes, counts, timings, addresses: each chapter needs at least three, with their sources. The film draws its strength from these. Read them from the artifacts themselves, with whatever tools you have, rather than from memory. Where the subject has a whole real dataset, such as every frame of a clip, every task of a build or every packet of an exchange, keep all of it: drawn to scale, it is often the most memorable picture in the film.
6. **Account for uncertainty.** Keep a short internal claim → evidence list (path and symbol or revision, artifact location or offset, measurement conditions, document and section). Investigate conflicting evidence. If a component is opaque, animate its verified inputs and outputs, mark the inside unknown, and label any teaching model separately. Never invent calls, hardware routes, transfers, timings or measurements to complete a diagram.
7. **Pass the gate.** Storyboard only when you can narrate the whole journey from the map without gaps, and every claim you plan to show has evidence or will be labelled illustrative or not verified.

## 2. Find the picture for every idea

The pictures decide whether the film works, so think hardest here. Start from the mechanism, not from the toolbox.

**Think abstractly first.** For each idea in your map:

1. Say the mechanism in one plain sentence without jargon.
2. Name the stuff and what happens to it. Is it bytes, requests, pages, ownership, time, authority, energy? Does it move, split, merge, wait, get copied, get referenced, get transformed, get checked or get thrown away? What stays the same throughout?
3. Choose a visual encoding: position for where, order for sequence, length or area for amount, colour for role or state, shape for kind, lines for references and dependencies, containment for ownership or scope, motion for change, opacity for relevance or certainty.
4. Look past the first metaphor that comes to mind; it is usually the one every film would use. Keep the one whose behaviour matches the mechanism: a shelf, a conveyor, a pipe, a lock and key, a funnel, a tide, rooms and doors, stacked sheets, a map, a clock, a scale, or something only this subject suggests.
5. Decide how the picture develops while the chapter plays: what arrives, what changes, what it leads to. Let the mechanism set that shape (a search narrows, a race pulls apart, a handover passes something on, a build accumulates, a failure breaks and recovers) rather than giving every chapter the same arc.
6. Check the metaphor's honesty. List what it implies (a conveyor implies order and constant speed) and remove or label anything that is not true.

**The swap test.** If a picture, a caption, an opening or an ending could move unchanged into a film about another subject, it is generic. Replace it with the version only this subject could have: its real values, its own objects, its particular way of going wrong. This is what keeps the fiftieth film from looking like the first.

**Give the film its own objects.** Build a few drawings from what the subject really is (the followed item drawn as itself: a tiny frame, a page with its real header, a packet with its real fields; the real dataset; a map of this system) and reuse them from chapter to chapter, so the film has a look of its own. The generic tokens look the same in every film; keep them for generic roles.

**Stay flat unless depth is the point.** A face-on picture keeps values legible and comparisons honest. Use depth only when arrangement in space is itself the idea (planes composed in z-order, the layers of a board, a lens, a physical mechanism), and even then draw it with Canvas 2D: map a plane's corners into an oblique view, as the gallery's `display-planes` scene does, and return to the flat view to read values. No WebGL and no 3-D libraries.

**The gallery is a vocabulary, not a menu.** `assets/gallery.html` is the player followed by 58 example scenes: every ready-made form, pictures invented from primitives, thirty demonstrations from everyday engineering, six diagram styles, and three complete chapters that unfold in deliberately different ways (a mystery solved in the last bit of a float, an assembly that pours a code point into UTF-8, and a race in which water finds the quickest route). Reuse whatever helps: a form as it is or bent, a helper, a technique, a way of moving the camera. Never reuse an example's data, and never let an example decide a chapter's shape: the examples show range, not a recipe. Pictures invented for the subject are welcome and often the best part of a film.

**Search the gallery; don't read it top to bottom.** Its GALLERY INDEX (search the file for `GALLERY INDEX`) gives every example one line: chapter, key, what it shows, the forms it uses and more words to search for. Search the index, or the whole file, for the shape you need, then read each matching scene in full by its key:

```sh
grep -n -i 'waveform\|ring buffer\|flowchart' assets/gallery.html
grep -n "key: 'ring-buffer'" assets/gallery.html
```

Without a shell, read the index, then the scene. Scene titles name the shape first and the form after the `·`.

| When the idea is about… | Shape | Ready-made form | Motion that means something |
|---|---|---|---|
| what a record, header, packet, file name or version string is made of | fields in a row | `fieldStrip`, `hexBytes`, `bracket` | the fields split apart, one lights, its value is decoded |
| flags, registers, masks, addresses as bits | bits with names | `bitRow` | fields decode; a mask passes through; the bit that matters lights |
| sizes, offsets, addresses, partitions, budgets | space to scale | `memoryBar` | regions fill in; a cursor lands on one offset |
| pixels, matrices, blocks, sectors, heat | 2-D grid | `grid` | cells fill in visiting order; a block is outlined and computed on |
| what contains what: directories, nesting, formats | hierarchy | `tree` | rows unfold depth-first; a path lights |
| what overrides what, what sits on what | layers | `stack` | layers drop into place; the winner glows |
| finding one entry among many | table | `table` | a cursor scans; the match lights |
| what must finish before what | dependency graph | `dag` | completion sweeps in waves; the critical path turns gold |
| who works when, in parallel, against a clock | time lanes | `lanes` | spans grow behind a playhead; gaps show waiting |
| clocks, buses, waveforms, levels over time | signal | `trace` | the trace draws itself; samples drop as dots; edges are decoded |
| who asks whom, in what order | conversation | `sequence` | messages appear in order with a token on each arrow |
| queues and buffers that wrap, retries, cycles | ring | `ring` | head and tail advance; the backlog grows and drains |
| a lifecycle, modes, protocol states | state graph | `states` | a token walks the real transitions; the state reached lights |
| sorting, reordering, splitting, merging, packing | rearrangement | `tiles`, `layoutRow`, `layoutGrid`, `tween` | items glide from one layout to the other |
| how many, how long, how often | quantities | `bars`, `counter` | bars rise, the outlier is marked, a total counts up |
| the exact command, log line or setting | real text | `textPanel` | lines type out; the line that matters lights; the token is boxed |
| the whole system and its routes | map | `chip`, `tokData`, `tokMsg`, `tokRef`, `flow`, `camera` | the camera flies, actors light, tokens travel the real routes |
| a device or system as blocks, chips and boards, and the wires between them | block diagram | `diagramFrame`, `diagramBox`, `diagramLink` | blocks light in turn; the followed item rides the wires; only the result crosses the outer frame |
| decisions, branches, retries and loops | flowchart | `diagramBox` (`pill`, `box`, `diamond`, `io`), `diagramLink` | a token walks the path actually taken; links it travels turn gold, the branch never taken stays dim |
| classes, interfaces, ownership and calls | UML class diagram | `umlClass`, `diagramLink` markers, `textPanel` for Mermaid source | the source types out and each class drops in; one call travels to the class that implements it |
| causes, topics or options around one question | mind map | `mindMap` | branches grow; measurements appear on the leaves; evidence fades all but the lead |
| separate systems and what crosses between them | boundaries and data flow | `diagramFrame`, `diagramLink`, `hexBytes`, `table` | the item changes form inside each system; only bytes cross a boundary, drawn as themselves |
| moving from the big picture to a detail | scale | `zoomInset`, `spotlight`, `callout` | the rest dims and the region opens into an inset |

The strongest scenes link two pictures through the mechanism itself: a lit `textPanel` line that drops into a `stack` as a new layer; a `memoryBar` cursor that opens through `zoomInset` into the `fieldStrip` of the record at that offset; a `dag` node that expands into the `lanes` of its own work.

Seeds for pictures of your own, true to their mechanisms and meant to be adapted:

- compression: each repeated run becomes an arc pointing back to where it first appeared;
- garbage collection: a mark wave spreads from the roots, the unreached fade, the survivors slide together;
- hashing: keys fall through a funnel into buckets, and collisions stack up;
- locking: one key passes between threads while the others queue at the door;
- backpressure: a queue swells upstream of a narrowing pipe;
- replication: copies of a log grow side by side, and a commit line advances once a majority holds an entry;
- paging: frames shuttle between a memory shelf and a disk shelf while a table keeps pointing at each;
- scheduling: time slices dealt round a table like cards;
- parsing: a cursor walks the text while the tree grows beneath it;
- routing: a packet hops across a map, consulting a table at every stop;
- a change of state that matters: the same object drawn in both states, with only the difference lit.

How flat "box → envelope → box" beats become pictures:

- "manifest → setup tool → checked-out layers": type the manifest in a `textPanel`; as each pinned line lights, a layer drops into a `stack` with its revision as the value.
- "version 1.4.2 → 1.4.3": a `fieldStrip` of major · minor · patch in which only the patch field changes, then the tag name assembles from the fields.
- "one command builds two targets": a `dag` whose shared upstream nodes complete once and then fan out to both targets.
- "runs are serialised": `lanes` in which the second run waits in a queue lane until the first finishes.
- "the cache saves work": `bars` of task durations in which cache hits collapse to almost nothing, then a `counter` of the time saved.

## 3. Storyboard and budget

Before any code, write the scene list with durations, caption beats and a visual plan. Every film keeps one arc (an opening, a first pass over the whole journey, a second pass in depth, and a finale that shows the whole loop), but its subject decides how each part is told and how long it runs. Typical lengths for 8–12 minutes:

| Part | Typical length | What it must do |
|---|---|---|
| Opening | 15–40 s | Make the viewer want the answer: what goes in, what comes out, the question, and a few verified numbers with units. Open the way this subject asks to be opened: the input becoming the result, the symptom the film explains, the one number that matters. |
| Labels | 0–25 s | Explain the evidence labels and the glyphs this film uses, and any difference between the requested and the investigated variant: in a short scene of its own, or each where it first appears. |
| Part I card, overview | 4.5 s + 60–120 s | One pass over the whole journey. |
| Part II card, chapters | 4.5 s, then 4.2 s + 45–110 s each | A card and one scene per stage that needs it, in the order the item travels; usually four to six. Give each the time its idea needs; they need not match. |
| Epilogue card, finale | 4.2 s + 40–70 s | The whole loop, open questions, sources and a held end card. |

Add up the durations. If the total misses the requested length, merge or cut chapters; don't speed up the captions.

The visual plan has one row per scene. This example plans a film about how `git` stores a file; the values are real:

| Scene | Question | Real data on screen | Picture | Linked picture | The moment it clicks |
|---|---|---|---|---|---|
| II · 1 | What is a blob? | `68 65 6c 6c 6f 0a`, header `blob 6\0`, SHA-1 `ce013625…` | `fieldStrip` | `hexBytes` | the header joins the bytes and the name appears |
| II · 2 | How does a tree name files? | mode `100644`, name `hello.txt`, the blob's hash | `table` | `tree` | the row's hash is the name just computed |
| II · 3 | What is in a commit? | the commit object's text: tree, parent, author, message | `textPanel` | `tokRef` | the tree line holds the tree's hash |
| II · 4 | Where does an object live? | `.git/objects/ce/013625…` | `tree` | `fieldStrip` | two hex digits become a directory |
| II · 5 | What moves when you commit? | `refs/heads/main` → the new commit | invented: a chain of commit beads with a branch flag clipped to one | `states` | only the flag moves; no commit is copied |

**Variety rules.** Check them against the plan before writing code:

1. Part II uses at least four different primary pictures, and no two neighbouring scenes share one. A ready-made form used as it is counts as one picture; an adaptation or invention counts as its own.
2. Include at least one picture invented for this subject rather than taken as it is from the vocabulary. When the mechanism is unusual, invent more.
3. The chip-and-token map belongs to the overview and the finale. Inside a chapter, it may appear only as a small "you are here" inset, at most a third of the stage, for one beat. A block diagram of `diagramBox` and `diagramLink` with tokens running along it is the same map: use a diagram notation inside a chapter only when the notation is the idea (the decision a flowchart takes, a class structure, what crosses a boundary).
4. Every Part II scene shows at least three real values from your research on the canvas.
5. Every Part II scene changes its picture at each beat in a way that means something in the system; a picture that only fades in is a slide. No two chapters develop the same way or share a signature move unless one deliberately calls back to the other.
6. Write a separate `draw` for each chapter. Never route chapters through one shared template, such as a `detail(before, action, after)` function; share only data, the system map and helpers.
7. Time each beat to its caption and its picture, long enough to read the words and look, never with a formula such as `t: i * 12`.
8. Choose evidence tags for each caption; never default them.
9. Use a token only for what it means: `tokMsg` for commands and messages, `tokData` for data in transit, `tokRef` for handles and addresses.

**Captions are narration.** One idea per beat: say what to notice and why, rather than repeating a label already on screen. The player reads every caption aloud when the viewer turns the narrator on, so write for the ear as well as the eye: name a long hex value, path or identifier in words and leave its exact characters on the canvas or in `src`. Name the mechanism and what it does; skip formula titles such as "Two X, one Y", and contrasts with things the mechanism is not unless they resolve a real ambiguity. Never use more than 40 words, which keeps the box within three lines, and leave each caption up long enough to read and to look (about words ÷ 2.3 seconds, plus a moment). Within those limits, vary the voice and the rhythm as a good narrator does: a short line when something lands, a longer one when an idea needs room, a beat without text when the picture should speak alone. Avoid stock openers and a fixed length; over a whole film, about two words per second of runtime is a comfortable pace. Give every factual caption an evidence tag and a short locator. Split a beat rather than let an illustration look measured.

## 4. Direct one continuous film

- **Opening:** set the title in the house type (thin, letter-spaced capitals of about 62 px, weight 200, with a faint aqua glow, over a dim subtitle, and no chapter heading, as in the gallery's `gallery-title` scene), and open the way this subject asks (section 3).
- **Part I — the whole journey:** fly a camera over one spatially stable map. At each beat, light the active actors and paths, dim the rest to about a quarter opacity without rearranging them, and run tokens along the real routes. A newcomer should already know what went in, who did the work and what came out.
- **Part II — follow it again, in depth:** return to the starting point and zoom in where the overview skipped a mechanism. Each chapter answers one question with the picture its data needs: show the rule or constraint that decides the outcome, then let the outcome follow from it, with real, legible values changing as the mechanism works, and carry the result into the next shot. Introduce jargon only when the viewer can see what it names.
- **Epilogue:** let the viewer see the result happen. Return to the same map with every flow running and answer "what moved, who acted, and what decided when?" Show open questions in red, then compact source credits with revisions or sections. About 8 s before the end, add a beat without text so the composed end card holds without a caption. Never cut to black or loop.

Craft:

- One focal point per beat. Light it, dim the rest, and leave space around it.
- Real values are the stars: large monospaced numbers, real bytes, real names. Labels on the canvas are a few words; the caption does the talking.
- Every motion is an event in the system: movement is a transfer, growth is accumulation, a sweep is time passing, a split is decoding, a merge is assembly, a pulse is work, a colour change is a state change. If nothing moves in the system, nothing moves on screen.
- Keep the followed item recognisable as it changes form: same colour, same label, same family of glyph. Draw it as itself where you can.
- Climb the scale ladder (system, component, structure, bytes) and come back out, linking levels with `zoomInset` instead of cutting.
- End each chapter on the output that the next chapter starts from.
- Draw to scale whenever you have the numbers (`memoryBar`, `bars`, `lanes`); write "not to scale" only when you don't.
- Compose on the 48 px grid, use the full width, and keep at most three accents active at once.
- Give each chapter one moment that makes the idea obvious (the fields snap apart, the critical path lights, the cursor lands on the byte), and find a different kind of moment each time.

## 5. Build it from the player

`assets/gallery.html` is both the runnable examples and the only template. The file is the **player**, in numbered sections PLAYER 1 to PLAYER 8 (style, stage, drawing kit, narrator, engine, scene overview, forms, self-check), then a line that starts `<!-- PLAYER END`, then the **film**, which in the gallery is the block of examples. Its opening comment, HOW TO USE THIS FILE, is the short version of this section.

**The player contract.** Follow it exactly: a film that breaks it loses its narration, its controls or the house style.

1. **Copy the template; never retype it.** Copy `assets/gallery.html` byte for byte to the output path (`cp`, or your harness's copy). If you can only write files, read the template in full and write it back unchanged. Never shorten, reformat, restyle, translate or re-implement any part of the player, and never write a player of your own from memory or from this description.
2. **Set the `<title>`.** You may rename `TAGS` labels; change nothing else above `PLAYER END`. Change the engine only to fix a verified defect, and say so when you hand over.
3. **Replace the examples.** Replace everything from `<!-- BEGIN GALLERY EXAMPLES -->` through `<!-- END GALLERY EXAMPLES -->`, both markers included, with one `<script>` per chapter in playing order. Keep the closing tags below the block.
4. **Verify the copy.** With a shell, `diff <(sed '/^<!-- PLAYER END/q' assets/gallery.html) <(sed '/^<!-- PLAYER END/q' <film>.html)` must show only the `<title>` line and any `TAGS` labels you renamed. Without one, confirm that the film still has all eight PLAYER banners, `id="narrator"`, `const NARRATION`, `const Narrator` and the line `Narrator.say(b.text)`.

**The player already does the rest; never build your own version of any of it:** the 1920×1080 stage, letterboxed to any window, on a `#181818` grey background with a faint 48 px grid; the red AI caution line; chapter headings from each scene's `chapter` and `title`; title cards; the lower-third caption with its evidence badges and `src` locator; dips between scenes; the progress strip, which names chapters and seeks on click or drag; the keys (Space pauses, ←/→ seek 10 s, N toggles the narrator); the **Speed** slider (at the default 1×, playback advances two timeline seconds per real second); **Show Scenes**; **Try it yourself**; source links; isolation, so a chapter whose script fails is skipped and a scene that throws shows a message in its slot while the rest plays; and the `#check` and `#sheet` views (section 6).

**Narration and music are built in; hook nothing up.** A beat's `text` is its caption, and the caption is the narration. The engine shows the text in the caption box, hands the same text to the Narrator to read aloud and, while a line is still being read, eases the film to a stop before the next caption or the end of the scene until the voice has finished, which can extend real playback time. So:

- write the narration only as beat `text`: one beat, one spoken line; a beat without text is silence;
- never call `speechSynthesis`, `AudioContext`, `setTimeout`, `setInterval` or `requestAnimationFrame`, never touch the DOM or CSS, and never add buttons, captions, styles or sound of your own;
- keep the house sound as it is: `NARRATION` and the Narrator are part of the player, so every film has the same voice, music and levels. The house voice is Google UK English Male at rate 1.15 and pitch 0.66. Where a browser lacks it, the player steps through `NARRATION.voices`, the best British male voices on other browsers and systems, then takes the nearest English voice it has, preferring higher-quality variants and skipping online-only voices while offline. Quiet ambient music, synthesised in the page, plays at 0.05 of full volume and dips to 22 % of that while the voice speaks. Both stay muted until the viewer presses N or the Narrator button.

**Register scenes** like this; `t` is seconds since the scene started. This short chapter links three forms:

```js
D.card('Part II · 1', 'The blob', 'How a file becomes an object');  // 4.2 s unless a 4th argument gives seconds
D.add({
  key: 'blob', chapter: 'II · 1', title: 'The blob', dur: 46,  // key names the scene in console errors; omit chapter to hide the heading
  beats: [
    { t: 0.5, text: 'Git starts from the bytes of the file: six of them, the word hello and a newline.', tags: ['data'], src: 'hello.txt · 6 bytes' },
    { t: 10, text: 'It puts a header in front that names the type and the length, ending in a zero byte.', tags: ['doc'], src: 'Pro Git · Git Objects' },
    { t: 21, text: 'The SHA-1 of header plus content becomes the object name, so identical content always gets the same name.', tags: ['calc'], src: 'sha1("blob 6\\0hello\\n")' },
    { t: 34, text: 'The first two hex digits of the name become a directory; the other 38 name the file inside it.', tags: ['data'], src: '.git/objects/ce/013625…' },
    { t: 44 }  // no text: clear the caption and keep the picture
  ],
  draw(g, t, s) {
    const i = beatIndex(s, t);
    hexBytes(g, [0x68, 0x65, 0x6c, 0x6c, 0x6f, 0x0a], 790, 230, { size: 32, color: () => C.input, alpha: 1 - vis(s, t, 1) });
    const parts = fieldStrip(g, 460, 300, 1000, [
      { label: 'header', value: 'blob 6\\0', size: 7, color: C.msg },
      { label: 'content', value: 'hello\\n', size: 6, color: C.input }
    ], { p: since(s, t, 1, 2), split: 0.4 * since(s, t, 1, 3), alpha: vis(s, t, 1) });
    if (i >= 2) {
      bracket(g, parts[0].x, parts[1].x + parts[1].w, 400, 'SHA-1', C.msg, { alpha: since(s, t, 2, 1) });
      txt(g, 'ce013625030ba8dba906f756967f9e9ca394464a', 960, 480, { align: 'center', size: 30, mono: true, color: C.ref, glow: tint(C.ref, 0.4), alpha: since(s, t, 2, 2) });
    }
    tree(g, 700, 580, { label: '.git/objects/', children: [{ label: 'ce/', children: [{ label: '013625030ba8dba906f756967f9e9ca394464a', color: C.ref }] }] },
      { p: since(s, t, 3, 3), hi: ['ce/'] });
  }
});
```

**Rules for scene code.**

- A scene only draws on the canvas. Captions, narration, waiting for the voice, controls and sound belong to the player.
- `draw` must depend only on `t`, the scene and fixed data. Use `hash1`, never `Math.random`, timers, `Date` or frame counters, so pausing and seeking backwards redraw the same picture. Put expensive work in `init()`.
- Tie visuals to captions with `since`, `vis`, `beatIndex` and `beatT` rather than repeating seconds.
- Keep important drawing between y≈80 and y≈820; the heading sits at the top left and the caption at the bottom.
- Top-level names are shared by every script. Never redeclare an engine or form name (`D`, `C`, `TAGS`, `W`, `H`, `NARRATION`, `Narrator`, `SceneSheet`, `SelfCheck` or any function in the reference below). Put a map, data or helper that several chapters share in its own earlier script under a distinctive name such as `SystemMap` (not `Map`), and keep chapter-local helpers on the scene object.
- Keep all data inline; compact strings such as base-36 lists are fine. No external scripts, fonts, images, media, imports or automatic network requests. Register web citations as click-to-open references, not assets.
- Use procedural stand-ins when pictures, footage or data are confidential or not cleared for redistribution, and say what is real and what is drawn. Embed no secrets: the file is meant to be copied.

**Visual grammar.** `C` gives each Gruvbox accent one meaning; keep it across chapters.

- orange `C.input`: the followed data and its bytes, carried in `tokData` packets or drawn as itself;
- purple `C.msg`: commands and messages, carried in `tokMsg` envelopes on dashed paths;
- green `C.ref`: references, handles and addresses, carried in `tokRef` pills;
- aqua `C.output`: transformed results, shown as `flow` dots or tiles;
- blue `C.actor` for other actors and context, yellow `C.gold` for measured numbers and highlights, red `C.warn` for failures and open questions, `C.dim` and `C.faint` for inactive parts; `C.ink` and `C.dim` for primary and secondary text.

When a component receives a handle to existing data, move the green pill, leave the data where it is, then light the data when it is read. Draw a second copy only when a copy really happens.

**Evidence tags:** `src` verified in source · `data` verified in the real input or artifact · `lab` measured (say what, where and when) · `std` standard or specification · `doc` vendor or primary documentation · `calc` derived from verified numbers (show operands and units) · `illus` illustration or simulation · `gap` not verified. You may rename a label in `TAGS` for the subject, such as the standard's name, but keep the keys and the `#rrggbb` colours.

**Source links.** Where possible, register the sources each scene shows in its `files` map, keyed by the exact visible filename, path or short document ID:

```js
files: {
  'src/parser.c': '/verified/absolute/path/src/parser.c',
  'git-ls-tree': 'https://git-scm.com/docs/git-ls-tree'
}
```

The player underlines each registered key wherever it appears in a caption, a `src` locator or a `txt` drawing; inside longer text use single-token keys, such as `src/parser.c · git-ls-tree`. Hovering shows the destination; clicking copies a local path or opens a web source in a new tab. Use verified paths and primary-source URLs (the gallery's local paths are illustrative). Web references load only when clicked, but every path and URL travels with the HTML, so leave out sensitive destinations.

**Try it yourself (optional).** At a few high-value moments, give viewers an independent way to reproduce a scene's conclusion: add `tryIt` to the scene's `D.add` object, not to a caption.

```js
tryIt: {
  context: 'In a terminal with Python 3 installed (any directory):',
  command: 'python3 -c "print(0.1 + 0.2)"',
  expected: 'Look for 0.30000000000000004 rather than 0.3.'
},
```

Give the exact minimal command without a shell prompt, and state the tool, working directory, input or revision it needs. Say what output to look for and what it establishes, and distinguish a reproduction from an illustration. Prefer safe, read-only commands; omit the field when the check is unsafe, unavailable to the audience or teaches nothing new. The gallery's floating-point chapter shows the pattern. The button appears only on scenes that opt in; opening it pauses playback, and closing it restores the previous pause state. Commands are selectable text, never run by the player or read aloud.

**The overview pattern:** per-beat camera targets and focus sets over a shared map.

```js
const SystemMap = { /* in its own script before Part I, because the finale reuses it: actors and paths in world coordinates; draw(g, t, {focus}) dims actors outside focus */ };
D.card('Part I', 'The whole journey', 'One request from socket to disk', 4.5);
D.add({
  key: 'overview', chapter: 'Part I', title: 'The whole journey', dur: 105,
  beats: [ /* one per stop on the journey */ ],
  init() {
    this.cams = [[960, 440, 1], [330, 232, 1.8]];  // one [x, y, zoom] per beat
    this.focus = [null, ['socket', 'parser']];      // actors lit per beat
  },
  draw(g, t, s) {
    const i = Math.max(0, beatIndex(s, t)), a = this.cams[Math.max(0, i - 1)], b = this.cams[i];
    const k = ease(seg(t, beatT(s, i), beatT(s, i) + 2.2));
    camera(g, lerp(a[0], b[0], k), lerp(a[1], b[1], k), lerp(a[2], b[2], k));
    SystemMap.draw(g, t, { focus: this.focus[i] });
  }
});
```

## 6. Check it, then hand it over

**Audit the story and the pictures.**

- Trace the chosen item through the finished scenes. Can a viewer distinguish an actual transfer from a decision about it? Does every technical claim, including labels and arrows, match its evidence? Could a viewer re-derive each chapter's result from what the film showed before it? Are stand-ins and unknowns clear when they appear?
- For every Part II scene, write one sentence describing its most important moment on screen. If two sentences sound alike, redesign one. Check the variety rules in section 3 against the code, not the plan: primary pictures per scene, at least one invention, real values per scene, one `draw` per chapter, beat timing and tags.

**Inspect the HTML.** The player is unchanged apart from `<title>` and `TAGS` labels (the diff in section 5); each chapter is its own `<script>` registering through `D.card` or `D.add`; every scene has a positive `dur` and ascending beats inside it; every tag is a `TAGS` key; no caption exceeds 40 words; the summed runtime matches the request; the last scene ends with a beat without text; nothing loads an external resource automatically (`src=`, stylesheet `href=`, `url(`, `import`, `fetch`); registered source destinations are verified, and web links open only on click.

**Check it in a browser: if you can drive one, you should.** Reading the code cannot catch a script error, a scene that throws or text drawn over other text. If your environment's rules need permission to open pages or run checks, ask for it rather than skip the check.

1. Open `<film>.html#check` from `file://` and wait for the report. It flags scripts that failed to load, scenes that throw or draw differently at the same moment, caption length and timing, text that is cut off, overlapping or hidden under the caption or heading, pictures that barely change, look-alike scenes, chapters with few values on screen, and repetitive narration. An automated browser can read the same findings from `SelfCheck.report` once it is set (a global constant, not a `window` property), and should read the console for errors too. Some automation tools refuse `file:` URLs in their open command; navigate from a script instead, as Playwright's `page.goto('file:///absolute/path/film.html#check')` does.
2. Fix the causes and check again until every remaining finding is deliberate. The check measures symptoms, not quality: never add motion or numbers just to silence it.
3. Open `<film>.html#sheet` to see every scene at its last caption side by side, and redesign any two that look alike.
4. Watch stretches of real playback, pausing, seeking and resizing. Press N once: each caption should be read aloud as it appears, the film should wait at the next caption until the line ends, and the music should dip under the voice. Open Try it yourself on an opted-in scene, then confirm the button is gone after seeking to an ordinary scene.

If you can't open a browser, ask the user to open both views and tell you what they show; report the static checks separately and never claim the film was seen running.

**Hand over** the HTML path, runtime, controls, the two check views and any material evidence or verification limit.

## Reference: drawing with the player

Everything in the player is ordinary Canvas 2D, and every function below is a global with its full description in a comment above it in the player.

**Ready-made forms** (optional). Each takes real data, reveals with `p` (0..1, default 1), accepts `alpha`, and returns geometry so you can point at, link or animate its parts. Rects are `{x, y, w, h}`; colours passed to forms must be `#rrggbb`, as every `C` accent is.

- `fieldStrip(g,x,y,w,fields,{p,split,hi,offsets,start,unit,h,size})` with `fields = [{label,value,size,color}]` → field rects.
- `bitRow(g,x,y,value,{n,fields,hi(i),cw,h,numbers,p})` with `fields = [{from,to,label,color}]` → `X(bit)`.
- `memoryBar(g,x,y,w,h,regions,{p,hi,hex,unit,cursor:{at,label,alpha},minW,min,max})` with `regions = [{start,end,label,sub,color}]` → `{xOf(address), rects}`.
- `grid(g,x,y,cols,rows,cellSize,{p,fill(c,r),text(c,r),textColor,hi(c,r)})` → `cell(c,r)`.
- `tree(g,x,y,root,{p,hi,rh,indent})` with `root = {label,sub,color,children}` → rows `{node,depth,x,y}`.
- `stack(g,x,y,w,layers,{p,hi,gap,lh})` with `layers = [{label,sub,color,value}]` listed top first → layer rects.
- `table(g,x,y,cols,rows,{p,hi,scan,color(r,c),rh,mono})` with `cols = [{label,w,align}]` → row rects.
- `dag(g,x,y,w,h,nodes,edges,{p,done,active,path,nodeW,nodeH})` with `nodes = [{id,label,sub,color}]`, `edges = [[before,after]]` → `{id: rect}`.
- `lanes(g,x,y,w,laneNames,spans,{now,t0,t1,unit,ticks,marks,lh,labelW})` with `spans = [{lane,start,end,label,color}]` → `{X(time), Y(lane)}`.
- `trace(g,x,y,w,h,fn(u),{p,digital,signed,samples,color,steps})` → `{X(u), Y(level)}`.
- `sequence(g,x,y,w,h,actors,msgs,{p})` with `msgs = [{from,to,label,kind,token}]` and kind `msg`, `data`, `ref` or `reply` → `{X(actor), Y(message)}`.
- `ring(g,cx,cy,r,n,{fill(i),label(i),head,tail,headLabel,tailLabel,thick})` → `slot(i)`.
- `states(g,cx,cy,r,nodes,edges,{current,move:{from,to,k}})` with `edges = [[from,to,label]]` → `{id: [x,y]}`.
- `tiles(g,rects,items,{p,mono,size})` with `items = [{label,sub,color,on}]`; make rects with `layoutRow(n,x,y,w,h,gap)` or `layoutGrid(n,cols,x,y,cellW,cellH,gap)` and animate between two layouts with `tween(a,b,k)`.
- `bars(g,x,y,w,h,values,{p,hi,max,unit,marks,color(i)})` → `{X(i), Y(value)}`; `counter(g,x,y,from,to,k,{unit,label,decimals,size,color,align})`.
- `textPanel(g,x,y,w,lines,{p,title,hi,mark:{line,text,alpha},syntax,size})` → `{X(column), Y(line), h}`.
- `zoomInset(g,srcRect,dstRect,k,drawInside)` paints `drawInside(g)` in inset coordinates; `spotlight(g,rect,k)` dims everything else (screen coordinates); `callout(g,x,y,labelX,labelY,text,{color,mono,alpha})`.

**Diagram notations** (block diagrams, flowcharts, draw.io, Mermaid and UML figures, mind maps), in the same style:

- `diagramBox(g,x,y,w,h,label,{shape,sub,color,on,p})` with `shape` `box`, `round`, `pill`, `diamond`, `io` or `store` → `{x,y,w,h,cx,cy,top,bottom,left,right}`, the last four as `[x,y]` ports.
- `diagramLink(g,a,b,{route,via,start,end,label,labelAt,mono,color,w,dash,p})` from port `a` to port `b`, with `route` `hvh`, `vhv`, `hv`, `vh` or `line` and markers `arrow`, `triangle`, `diamond`, `odiamond` or `none` → the route as a polyline for `polyAt`.
- `diagramFrame(g,x,y,w,h,label,{sub,color,dash,p})` draws a boundary or container with a name tab (dashed unless `dash: null`) → rect.
- `umlClass(g,x,y,w,name,attrs,ops,{stereotype,hi,on,color,p})` → rect with ports, as `diagramBox`.
- `mindMap(g,cx,cy,root,{p,hi,dim,rx,ry})` with `root = {label,children:[{label,color,children:[{label,sub}]}]}` → `{label: [x,y]}`.

**Drawing kit:**

- **Timing:** `beatIndex(s,t)`, `beatT(s,i)`, `since(s,t,i,d)` (0..1 over the d seconds after beat i starts), `vis(s,t,a,b)` (fade in at beat a and out before beat b), `stagger(p,i,n,overlap)`, `seg`, `ease`, `easeOut`, `lerp`, `clamp`, `fract`, `pulse(t,hz)`, `hash1(n)` (repeatable random).
- **Text and colour:** `txt(g,text,x,y,{size,weight,mono,color,align,base,alpha,glow})`, `wrap(g,text,x,y,width,o)` (returns the next y), `fmt(n)`, `hex2(n)`, `clock(seconds)`, `tint(hex,alpha)`.
- **Map and basics:** `box(g,x,y,w,h,{fill,stroke,lw,dash,r,glow,alpha})`, `chip(g,x,y,w,h,title,sub,color,{on,alpha})`, `arrow(g,x1,y1,x2,y2,{color,w,dash,alpha})`, `strokePoly(g,points,o)`, `polyAt(points,u)`, `flow(g,points,t,{color,n,speed,r,alpha})`, `hexBytes(g,bytes,x,y,{color(i),bg(i),alpha})`, `bracket(g,x1,x2,y,label,color,o)`, `fieldCard(g,x,y,w,title,rows,color,o)`, `tokData(g,x,y,scale,{label})`, `tokMsg(g,x,y,scale)`, `tokRef(g,x,y,label)`, `camera(g,cx,cy,zoom)` (centres world point cx, cy at 960, 430, above the captions).

**Building your own picture.** Compose new pictures from the kit or straight from the Canvas API: paths and Bézier curves for references, arcs and routes; gradients for intensity or age; clipping for windows and insets; transforms for rotation and scale; particles for flows and heat; corner mapping for a plane seen at an angle. The same rules apply: deterministic in `t`, colours by meaning, geometry that is honest. The gallery's invented scenes (compression arcs, a collected heap, display planes, a scatter-gather view) show how far a few primitives go.

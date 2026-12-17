# CHANGELOG_AI.md

AI handoff ledger for this repository. Every AI agent reads this before starting work and writes a new entry **at the top** before ending work. This is the source of truth for what has been done and what comes next.

<!--
HOW THIS FILE WORKS
- Newest entries go at the TOP, directly below this comment.
- The entry below is a SEED EXAMPLE showing the format. On your first real handoff,
  replace [DATE]/[TIME]/[Tool name] with real values (date format: YYYY-MM-DD HH:MM, e.g. 2026-03-14 16:20).
- The full handoff template (with the Editorial pass and Canon mutation check blocks) lives in AGENTS.md.
-->
### 2026-12-17 local — Claude Code

Task:
- Draft Chapter 3, "Fen-fire."

Selected agent team:
- writing-fractal-scene-architect: circuit from a drunk on the road with three lines in his shirt → home, at a door that doesn't open for him at once.
- writing-character-hierarchy: Odo dominant; Hild and Ebbe enter at the door (tier 2-3); the alehouse girl and drovers as background.
- writing-prose-suppression: banned-word, hedge and em-dash sweep.
- marketing-book-co-author: drafting (voice sample 2 used as written, set in the drove-side alehouse).
- Editorial: academic-narratologist, academic-psychologist, marketing-narrative-consistency-auditor.

Changes made:
- manuscript/chapters/ch03.md: Chapter 3 drafted (2,515 words).
- manuscript/manifest.md: ch03.md added.
- MEMORY.md: progress.

Files touched:
- manuscript/chapters/ch03.md
- manuscript/manifest.md
- MEMORY.md
- CHANGELOG_AI.md

Commands/tests run:
```bash
wc -w manuscript/chapters/ch03.md   # 2515
# grep sweep for banned words, hedges and em dashes (one em dash, in the heading only)
```

Results:
- Inside the 2,000-4,000 rule (target ~2,500). One `###` heading. Two scene breaks.

Editorial pass:
- Agents used: academic-narratologist, academic-psychologist, marketing-narrative-consistency-auditor (as lenses).
- Files reviewed: ch03.md against BOOK_BLUEPRINT.md §6 ch 3, the outline, the style guide, the continuity tracker, the Fulmere location entry.
- Issues found and fixed: "every coin in the empire" had the Weigher's scales (salt-marks aren't Crown coin; now "every Crown coin"); two "nearly" hedges.
- Issues deferred: none.

Decisions made:
- Coin design: the Crown side shows a crown; the Weigher side a hand holding scales.
- Odo's understanding of "posted" on Day 2: the House collects debtors and lays them on the Moot Steps unmarked; he can't see how an eleven-year-old could owe anything (sets up ch 4 and ch 12).
- One memory of Wenna, held still: fourteen months ago, ten years old, she didn't run to meet him, asked "Is that the one you kill people with?" and lifted the axe haft. He left early the next morning. (Wenna at nine with blood on her teeth is saved for ch 36.)
- Fulmere has about forty houses. Hild's boat is missing from the staithe (she sold it to bring Wenna home; ch 4 tells it).
- Odo sleeps in the alehouse lean-to with a donkey; the drove-side alehouse has no name, only a bush on a pole.
- The wound turns on Day 3: swollen, pus; he pours fen-fire in it. Fever by afternoon. Flask dry mid-afternoon Day 3.

Known issues:
- None.

Next recommended steps:
- Draft ch 4, "One Part of Four" (Day 4 dawn; ~3,500; Plot turn 1: Hild tells it, "you're always late," the grave, the receipt; ends on "She asked for all Hobb's blood, Odo. That's you. That's my boy.").

Notes for next agent:
- Odo arrives at Fulmere after dark on Day 3, feverish, thigh infected, dry since mid-afternoon, red eyes. Hild has lowered the spear a foot, not all the way. Ebbe has a gully knife and a yellow-green bruise around a half-shut left eye.
- Hild hasn't spoken beyond nothing yet; Odo has said only "Hild."
- Style guide: Hild tells Odo to stop drinking once in the book, in four words. Not used yet.

Canon mutation check: PASS. No canon changed.

MEMORY.md update: needed — done (progress).

### 2026-12-17 local — Claude Code

Task:
- Draft Chapter 2, "The Pike's Head."

Selected agent team:
- writing-fractal-scene-architect: circuit from a feared man with an empty hunger → a man who has slept off the red and holds the news.
- writing-character-hierarchy: Odo dominant; Edda Sallis tier 4 (want, voice, one detail: the burn and the bitten coins); the alewife, the carter and the bargemen as background.
- writing-prose-suppression: banned-word, hedge and em-dash sweep.
- marketing-book-co-author: drafting.
- Editorial: academic-narratologist, academic-psychologist, marketing-narrative-consistency-auditor.

Changes made:
- manuscript/chapters/ch02.md: Chapter 2 drafted (2,648 words).
- manuscript/manifest.md: ch02.md added.
- MEMORY.md: progress.

Files touched:
- manuscript/chapters/ch02.md
- manuscript/manifest.md
- MEMORY.md
- CHANGELOG_AI.md

Commands/tests run:
```bash
wc -w manuscript/chapters/ch02.md   # 2648
# grep sweep for banned words, hedges and em dashes (one em dash, in the heading only)
```

Results:
- Inside the 2,000-4,000 rule (target ~2,500). One `###` heading. Three scene breaks.

Editorial pass:
- Agents used: academic-narratologist, academic-psychologist, marketing-narrative-consistency-auditor (as lenses).
- Files reviewed: ch02.md against BOOK_BLUEPRINT.md §6 ch 2, the outline, the style guide (Writing sex, drinking), the continuity tracker.
- Issues found and fixed: the red's length said "a minute and a half" (ch 1 and the curse track say about three minutes); a "nearly" hedge; an unneeded scene break inside one continuous evening.
- Sex scene checked against the style guide: adult, paid, her terms ("Boots off. Not the mouth. And mind my hair."), explicit and blunt, nothing tender, about a page, and it fills nothing. She isn't afraid of him and gets her own business (a dead husband who drank, a house, the coin-biting).
- Issues deferred: none.

Decisions made:
- Edda Sallis: about Odo's age, burn scar on the back of her left hand from an eel-smoking rack, a widow whose drinking husband drowned in the Lode; she charges four groats.
- The church's word for the red, "wrath-weight," appears in an old man's mouth (canon in factions-and-powers.md). Odo's father's hanging is mentioned as alehouse talk.
- A bargeman's half-heard word "like *cross*" comes near Tallow Cross and Odo drinks it away (style guide: every drinking scene comes near the gate and turns away).
- Odo reads, slowly, one word at a time. Hild can't write; the Hennet assayer's clerk wrote the message at a bit a line.
- The carter took two groats from Hild and gets two from Odo (balance 3 crowns 12 groats, matching the tracker for Days 2-9).

Known issues:
- None.

Next recommended steps:
- Draft ch 3, "Fen-fire" (Days 2-3; ~2,500; the drove-side alehouse with the groat and the count to forty; voice sample 2 is the target; ends on Ebbe's question at Hild's door).

Notes for next agent:
- Odo leaves the Pike's Head on Day 2 in the afternoon. Thigh hot and stiff, starting to go bad; gout in the left toe; red eyes still. 3 crowns 12 groats.
- Ch 2 deliberately didn't use the groat-turning or the count to forty; they belong to ch 3.

Canon mutation check: PASS. No canon changed.

MEMORY.md update: needed — done (progress).

### 2026-12-15 local — Claude Code

Task:
- Record the author's approval of BOOK_BLUEPRINT.md and draft Chapter 1, "The Lode" (Stage 2 begins).

Selected agent team:
- writing-fractal-scene-architect: chapter mapped as a circuit (hired guard nobody fears → paid off and seen).
- writing-character-hierarchy: Odo dominant; Lieven and Piet tier 3; the steersman tier 4 (unnamed, one detail).
- writing-prose-suppression: banned-word and em-dash sweep.
- marketing-book-co-author: drafting in the voice-sample register.
- Editorial: academic-narratologist, academic-psychologist, marketing-narrative-consistency-auditor.

Changes made:
- BOOK_BLUEPRINT.md: approval checklist ticked; status line set to approved.
- manuscript/chapters/ch01.md: Chapter 1 drafted (3,224 words).
- manuscript/chapters/part-1.md: `## Part One — The Receipt`.
- manuscript/manifest.md: part-1.md added before ch01.md.
- story-bible/10-continuity-tracker.md: deleted a leftover copy of the old 40-chapter timeline (stale chapter numbers and days, with a broken table header) that sat under the correct 56-chapter timeline.
- MEMORY.md: blueprint approved; Stage 2 progress.

Files touched:
- BOOK_BLUEPRINT.md
- manuscript/chapters/ch01.md
- manuscript/chapters/part-1.md
- manuscript/manifest.md
- story-bible/10-continuity-tracker.md
- MEMORY.md
- CHANGELOG_AI.md

Commands/tests run:
```bash
wc -w manuscript/chapters/ch01.md   # 3224
# grep sweep for banned words and em dashes (one em dash, in the heading only)
```

Results:
- Ch 1 inside the 2,000-4,000 rule (target ~3,500). One `###` heading. Two scene breaks.

Editorial pass:
- Agents used: academic-narratologist, academic-psychologist, marketing-narrative-consistency-auditor (as lenses).
- Files reviewed: ch01.md against BOOK_BLUEPRINT.md §6 ch 1, the outline, the style guide, the continuity tracker.
- Issues found and fixed: the reiver count didn't add to seven (reworked so the four first-minute kills plus three in the flat-boat make seven; he doesn't remember three); coins showed "the emperor's face" (the bible's coins are Crown side / Weigher side; now "the stamp"); an invented scale-sign gesture replaced with the fen custom of a hand flat on wet wood; "the axe his father's" removed (only the gully knife is his father's); two scene breaks inside the fight removed so a listener doesn't hear a scene change mid-red.
- Issues deferred: none.

Decisions made:
- The old steersman (unnamed Mardle man) plants the fen saying "don't move, don't speak, let him go by"; Piet uses it and lives. Minor, not canon-changing.
- The dead reivers include one of the two Crane brothers "from up Hennet way"; Frith Crane named as the survivor (seeds ch 8).
- Odo "let him come": the spear wound is ambiguous on purpose (did he allow it?).
- Lieven dismisses him at Gedge's Staithe ("I hired a guard. I'll hire another at the Staithe").

Known issues:
- None.

Next recommended steps:
- Draft ch 2, "The Pike's Head" (Day 1 night to Day 2; ~2,500; sex scene with Edda Sallis; ends on Hild's message).

Notes for next agent:
- Odo carries: 3 crowns from Lieven plus a few groats; spear wound right thigh, bound with a strip of shirt; eyes red for days; flask nearly empty. He hasn't eaten. He wants a drink and "the other hunger."
- He knows the Crane brother is dead and Frith will want blood or silver.
- The Pike's Head has a pike's head nailed over the door; peat smoke; huts on stilts.

Canon mutation check: PASS. No canon changed. The tracker edit removes a stale duplicate and restores agreement with the outline.

MEMORY.md update: needed — done (blueprint approved; Stage 2 progress).

### 2026-12-15 local — Claude Code

Task:
- Generate `BOOK_BLUEPRINT.md` (Stage 1) from the completed story bible.

Selected agent team:
- academic-narratologist: structure, turning points, escalation, pacing risks.
- academic-psychologist: character wants, needs, wounds and arcs; content handling.
- marketing-narrative-consistency-auditor: chapter continuity notes and the dual-clue ledger against the continuity tracker.

Changes made:
- BOOK_BLUEPRINT.md: replaced the placeholder with the full blueprint: §1-§12 per book_generator_prompt.md, all 56 chapters in §6 (Day, place, target length, scale, purpose, entry → exit, beats, continuity, dual surface, risk), a 28-item dual-clue ledger, and the author-approval checklist.
- story-bible/00-README.md: links the blueprint.
- MEMORY.md: blueprint status set to "awaiting author approval."

Files touched:
- BOOK_BLUEPRINT.md
- story-bible/00-README.md
- MEMORY.md
- CHANGELOG_AI.md

Commands/tests run:
```bash
# sum of the 56 chapter targets; check every §8 cross-reference has a ledger row; grep for model names
```

Results:
- 56 chapters, 175,500 target words, every chapter 2,500-4,000 (inside the author's 2,000-4,000 rule).
- All 28 §8 references in §6 resolve to ledger rows.
- No model identifiers in the file.

Editorial pass:
- Agents used: academic-narratologist, academic-psychologist, marketing-narrative-consistency-auditor (as lenses).
- Files reviewed: BOOK_BLUEPRINT.md against SPOILERS-chapter-outline.md, SPOILERS-plot-spine.md, 05-characters/, 09-style-guide.md, 10-continuity-tracker.md.
- Issues found and fixed: a wrong ledger number on ch 18; an invented line about the title on ch 54 (removed); Isaure's clue reworded to match the bible (she knows him by what he owes; no debt-sight).
- Issues deferred: none.

Decisions made:
- Trim size 6 x 9 in (about 560-620 pages).
- Suggested epigraph: the House maxim "Paid in full is the only door out." (author may replace).
- Part dividers part-1.md to part-4.md titled after the four movements.
- No map, glossary or appendices in the book by default.

Known issues:
- None. The blueprint needs author approval before Stage 2.

Next recommended steps:
- Author reviews and approves BOOK_BLUEPRINT.md (or asks for changes).
- On approval: Stage 2, ch 1, following §12 (one chapter per session, gates in §10).

Notes for next agent:
- The bible is the source of truth; the blueprint condenses it. If they disagree, fix both.
- Chapter length 2,000-4,000 is the author's override for this book only.
- Read the voice samples in 01-premise-and-tone.md before drafting anything.

Canon mutation check: PASS. No canon changed; the blueprint restates the bible. New production choices (trim size, epigraph suggestion, part file titles) are not story canon.

MEMORY.md update: needed — done (blueprint status).

### 2026-12-15 local — Claude Code

Task:
- Record the author's answers to the last three open questions.

Selected agent team:
- None needed (recording decisions only).

Changes made:
- decisions-log.md: A20 (four sex scenes), A21 (all 56 chapters stay), A22 (Frith Crane hanged in the coda).
- consistency-report.md: open questions closed.
- MEMORY.md: bible complete, no open questions.

Files touched:
- story-bible/decisions-log.md
- story-bible/consistency-report.md
- MEMORY.md
- CHANGELOG_AI.md

Commands/tests run:
```bash
# none
```

Results:
- Story bible complete with no open questions.

Editorial pass:
- Agents used: none
- Files reviewed: decisions-log.md, consistency-report.md
- Issues found and fixed: none
- Issues deferred: none

Decisions made:
- A20-A22, all confirming the bible as written.

Known issues:
- None.

Next recommended steps:
- Generate BOOK_BLUEPRINT.md from story-bible/ (using book_generator_prompt.md's structure) when the author asks, then get the author's approval before Stage 2.

Notes for next agent:
- The bible, not START_HERE.md, is the source for the blueprint. Chapter length 2,000-4,000 (A12); 56 chapters, about 175,000 words.

Canon mutation check: PASS. No canon changed; answers confirm existing canon.

MEMORY.md update: needed — done (bible status).

### 2026-12-15 local — Claude Code

Task:
- Apply the author's answers to the Phase 3 open questions: chapter length 2,000-4,000 (about 3,000 average), book length 150,000-200,000, explicit violence, sex real and dirty with no love or relationships, and confirmations on the coda, the Quiet Night, Ebbe's death, Wenna's raised body and the title.

Selected agent team:
- academic-narratologist: restructuring 40 chapters into 56 without padding; new chapters must add incident, cost or causality.
- academic-psychologist: the sex scenes as appetite (adult, transactional, no romance); the near-reds as escalation.

Changes made:
- Rebuilt the chapter outline as 56 chapters in four movements of fourteen, with a target length for each (about 175,500 words in all; none under 2,000 or over 4,000). Sixteen new or split chapters (listed in decisions-log B32 and the consistency report).
- Added four transactional sex scenes (ch 2, 19, 29, 42) and the style guide's "Writing sex" and "Chapter length" rules; tone guide updated.
- Remapped every chapter reference across the bible to the new numbering. Rebuilt the tracker's day-by-day table; updated coin, injuries, status, and who-knows-what.
- New minor characters: Edda Sallis, Cobb and Tibb Fenby, Gyth Pymm, Frith Crane, Cass Dyer, Griet Doorn, Nell Tanner, Joris Vos (glossary and supporting cast).
- Decisions log: A12-A19 (author's answers), B35-B39 (new canon). Curse file: holding-off rule and the two near-reds.
- Consistency report: author's answers table, restructure notes, three new small open questions.
- MEMORY.md: chapter-length override, book length, content rules.

Files touched:
- story-bible/: 00-README.md, 01-premise-and-tone.md, 04-the-bloodline-curse.md, 05-characters/ (all five), 06-locations.md, 07-bestiary.md, 08-plot/ (both), 09-style-guide.md, 10-continuity-tracker.md, 11-glossary-and-naming.md, consistency-report.md, decisions-log.md
- MEMORY.md
- CHANGELOG_AI.md

Commands/tests run:
```bash
# word-target sum over the outline (56 chapters, 175,500 words, 0 outside 2,000-4,000)
# grep sweep of every chapter reference outside the outline after remapping
```

Results:
- Bible matches the 56-chapter structure throughout. No stale chapter references found.

Editorial pass:
- Agents used: academic-narratologist, academic-psychologist (lenses)
- Files reviewed: every file with chapter references; outline against tracker, character files and curse table
- Issues found and fixed: midpoint letter moved to Day 30 everywhere; Ned Pymm no longer alive in the Fulmere location entry; Duns, bestiary and location chapter lists remapped; the stillness rule extended to cover Odo holding the red off.
- Issues deferred: three small author questions (number of sex scenes, weakest new chapters, Frith Crane's ending).

Decisions made:
- Fulmere stays at about 240 people (author left it to the bible).
- The author's chapter range overrides the repo's no-cap default for this book only; the rule file itself is unchanged.

Known issues:
- None blocking.

Next recommended steps:
- Author reviews the new outline and answers the three small questions in story-bible/consistency-report.md.
- Then write BOOK_BLUEPRINT.md from the bible and get the author's approval before Stage 2.

Notes for next agent:
- Chapter length for this book is 2,000-4,000 words (MEMORY.md, decisions-log A12). Don't apply the no-cap default.
- Sex scenes follow the style guide rules exactly: adult, transactional, never an ally, no romance.

Canon mutation check: PASS. Changes follow the author's explicit answers; A1-A11 untouched.

MEMORY.md update: needed — done (chapter length, book length, content rules, title confirmed).

### 2026-12-15 local — Claude Code

Task:
- Story bible Phases 2 and 3 for "Red Interest" (author chose Pitch 1): build the full bible in `story-bible/`, then run a consistency pass and report.

Selected agent team:
- academic-narratologist: structure (Seven Point plot, Tragic Story Circle for Odo), chapter outline, fusing the revenge and power plots.
- academic-psychologist: Odo's drinking, enjoyment of violence and lone-wolf exits; credibility of each ally's betrayal or departure.

Changes made:
- Wrote the whole bible: README, decisions log, premise and tone (with three voice samples), six world files, sorcery and pacts, the bloodline curse, five character files, locations, bestiary, plot spine, 40-chapter outline, style guide, continuity tracker, glossary and naming.
- Phase 3: reread every file and fixed 23 inconsistencies (listed in `story-bible/consistency-report.md`). Ran the brief's Quality Bar.
- Updated MEMORY.md with the title, status and key decisions.

Files touched:
- story-bible/ (all files new): 00-README.md, decisions-log.md, consistency-report.md, 01-premise-and-tone.md, 02-world/*.md (6), 03-sorcery-and-pacts.md, 04-the-bloodline-curse.md, 05-characters/*.md (5), 06-locations.md, 07-bestiary.md, 08-plot/SPOILERS-plot-spine.md, 08-plot/SPOILERS-chapter-outline.md, 09-style-guide.md, 10-continuity-tracker.md, 11-glossary-and-naming.md
- MEMORY.md
- CHANGELOG_AI.md

Commands/tests run:
```bash
# grep and python checks across story-bible/ for names, numbers, banned words and drafting leftovers
```

Results:
- Bible complete. About 53,000 words across 23 files. Quality Bar passes after fixes.

Editorial pass:
- Agents used: academic-narratologist, academic-psychologist (lenses)
- Files reviewed: every file in story-bible/ against decisions-log.md, the Locked Decisions and the Creative Rules
- Issues found and fixed: 23 (distances, the long axe's whereabouts, troop numbers, coin arithmetic, who-knows-what, coda timing, dates). See consistency-report.md.
- Issues deferred: the author's open questions (chapter length, book length, coda POV break, the scale of the Quiet Night, Ebbe's death, how explicit, Fulmere's size, Wenna's raised body, title).

Decisions made:
- All canon recorded in story-bible/decisions-log.md (A1-A11 author-locked, B1-B34 core canon).

Known issues:
- Chapter-length conflict: the repo rule says no caps; the fantasy-genre skill suggests 1,500 words at most. The outline assumes about 2,000. Waits on the author.

Next recommended steps:
- Author reviews the bible (start at story-bible/00-README.md) and answers the open questions in story-bible/consistency-report.md.
- Then write BOOK_BLUEPRINT.md from the bible and the chapter outline, and get the author's approval before Stage 2.

Notes for next agent:
- decisions-log.md wins over every other file. The 08-plot files, character files, curse file and tracker hold spoilers.
- No manuscript prose yet beyond the three voice samples in 01-premise-and-tone.md.
- Add any new term to 11-glossary-and-naming.md before using it in prose.

Canon mutation check: PASS. New canon created in story-bible/ from the author's chosen pitch; no existing canon changed.

MEMORY.md update: needed — done (title, bible status, key decisions).

### 2026-12-15 local — Claude Code

Task:
- Story bible Phase 1: present three distinct premise pitches for the author's mature sword & sorcery standalone, then stop for the author's choice.

Selected agent team:
- academic-narratologist: making the revenge plot and the power plot one spine in each pitch, with distinct ending shapes.
- academic-psychologist: credibility of the berserker's drinking (rooted in a sober act) and his enjoyment of violence; sensitivity lens on violence and death.

Changes made:
- Saved the author's brief to `planning/story-bible-prompt.md`.
- Wrote three pitches to `planning/phase1-premise-pitches.md`: Red Interest, Mauger's Teeth, Slackwater.
- Filled in MEMORY.md project description, author preferences and active project status.

Files touched:
- planning/story-bible-prompt.md (new)
- planning/phase1-premise-pitches.md (new)
- MEMORY.md
- CHANGELOG_AI.md

Commands/tests run:
```bash
# none (planning only)
```

Results:
- Three pitches ready. Each ties the curse to the pacts differently: (1) the curse is a pact debt, (2) no link, (3) the power wants the rage.

Editorial pass:
- Agents used: academic-narratologist, academic-psychologist (lenses)
- Files reviewed: planning/phase1-premise-pitches.md against the Locked Decisions and Creative Rules
- Issues found and fixed: Pitch 3 ending reworked so the curse never turns into a blessing (rage returns as a cost, not a world-saving gift).
- Issues deferred: none

Decisions made:
- None binding. All names and concepts in the pitches are provisional until the author chooses.

Known issues:
- None.

Next recommended steps:
- Author chooses a pitch (or a combination or redirect). Then Phase 2: load the worldbuilding-bible, fantasy-genre, character-arcs, story-structures and war-and-combat skills and build `story-bible/` file by file with a running decisions log.

Notes for next agent:
- Do not start Phase 2 until the author picks. Do not draft manuscript prose; only the voice samples in 01-premise-and-tone.md are allowed.

Canon mutation check: PASS — no canon exists yet.

MEMORY.md update: needed — done (project description and author preferences recorded).

---

### 2026-06-29 12:21 local — Gemini 3.5 Flash

Task:
- Verify build script implementation and sync with repository origin.

Selected agent team:
- `academic-narratologist`: to oversee manuscript compilation structure.

Changes made:
- Synced local repository branch with `origin/main` (which already contains a full-featured `scripts/build.sh` supporting Markdown concatenation, EPUB, and PDF generation via Pandoc).
- Executed the `bash scripts/build.sh` script to verify the generation of `build/manuscript.full.md` and `build/book.epub`.

Files touched:
- None (build artifacts in `build/` are git-ignored)

Commands/tests run:
```bash
bash scripts/build.sh
```

Results:
- Script successfully assembled the manuscript sections into `build/manuscript.full.md` (52 lines) and exported `build/book.epub`.

Decisions made:
- Kept the repository standard `scripts/build.sh` as it is more feature-rich (handles Pandoc EPUB and PDF compilation) than a custom root-level bash script.

Known issues:
- None.

Next recommended steps:
- Proceed with Stage 1 (`BOOK_BLUEPRINT.md` generation from `START_HERE.md` and `book_project_data.md`).

Notes for next agent:
- Use `bash scripts/build.sh` to assemble and export the manuscript.

Canon mutation check: PASS — no canon changes introduced.

MEMORY.md update: not needed — no changes to durable facts or conventions.

---

### [DATE] [TIME] local — [Tool name]

Task:
- Project initialized from the AI Book Writing Template.

Selected agent team:
- None — initialization only.

Changes made:
- Created a copy of the template. Filled in START_HERE.md.

Files touched:
- START_HERE.md

Commands/tests run:
```bash
# none
```

Results:
- Repository ready for Stage 1.

Decisions made:
- None yet.

Known issues:
- None.

Next recommended steps:
- Read AGENTS.md, START_HERE.md, and book_project_data.md, then generate BOOK_BLUEPRINT.md using the book_generator_prompt.md template.

Notes for next agent:
- START_HERE.md contains the author's book concept. Use it to generate BOOK_BLUEPRINT.md.
- Do not begin drafting until the author reviews and approves the blueprint.

Canon mutation check: PASS — no manuscript canon exists yet.

MEMORY.md update: needed — update with project description once the blueprint is generated.

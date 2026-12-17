# MEMORY.md

Durable project facts, decisions, and author preferences.
Read before starting work. Update only when something stable changes.
Chronological handoffs live in `CHANGELOG_AI.md` — do not duplicate them here.

---

## What this project is

Mature sword & sorcery standalone novel for adult readers. Pulp-classic tone over a dark, gritty, collapsing late-medieval empire. Protagonist is a morally ambiguous berserker with a worsening cursed bloodline, a drinking problem rooted in something he did, and a revenge engine fused to an awakening pact-power. Full brief and locked decisions: `planning/story-bible-prompt.md`.

---

## Source of truth

- Repo files and `CHANGELOG_AI.md` are authoritative. Do not rely on chat history.
- `AGENTS.md` is the universal cross-tool contract. `CLAUDE.md`, `GEMINI.md`, and `.github/copilot-instructions.md` are thin shims pointing to it.
- Startup: read `CHANGELOG_AI.md`, `MEMORY.md`, `.ai/rules/*`; select the smallest useful agent team from `.ai/agents/` and state it before working.

---

## Two-stage pipeline

This is a two-stage book-writing project.

**Stage 1** = Planning: Story Bible → `BOOK_BLUEPRINT.md`. Do not start Stage 2 until blueprint is approved by the author.

**Stage 2** = Drafting: one chapter per session, one file per chapter (`manuscript/chapters/chNN.md`), one commit per session. Standing authorization to commit — do not ask before committing.

---

## Conventions

- Manuscript is one Markdown file per chapter. There is no single `manuscript.md`. Order is governed by `manuscript/manifest.md`.
- Chapter length follows dramatic function — chapters end when the scene is complete, not when a word count is reached.
- Full editorial pass is mandatory before any handoff.
- Next steps in `CHANGELOG_AI.md` are mandatory while the book is unfinished. Never write "none" or "no next step" unless the book is complete and verified.

---

## Author preferences

- The author's Locked Decisions and Creative Rules in `planning/story-bible-prompt.md` are binding; that brief wins over skills where they conflict.
- Hard limits include: no song/sound magic, no memory magic (flag first if ever needed), no chosen ones or prophecies, no cheap redemption, no tidy curse cure, no generic fantasy names, no modern slang or therapy-speak, no casual magic, no evil-empire-vs-rebels setup.
- Process: Phase 1 pitches → author chooses → Phase 2 builds `story-bible/` file by file → Phase 3 consistency pass and report.
- Answer first, explanation after.
- **Red Interest chapter length (author, 2026-12-15):** at least 2,000 words, about 3,000 on average, never more than 4,000. This overrides the no-minimum, no-maximum default in `.ai/rules/book-length-and-pacing.md` for this book. Vary lengths inside the range.
- **Red Interest book length:** 150,000-200,000 words.
- **Content:** explicit violence. Sex is real and dirty, with no love, no relationships and no love interest (rules in `story-bible/09-style-guide.md`).

---

## Active project

- **Title:** Red Interest (confirmed by the author)
- **Genre:** Sword & sorcery (dark, mature), standalone, no sequel hook
- **Story bible:** complete in `story-bible/` (Phases 1-3 done). Start at `story-bible/00-README.md`. `story-bible/decisions-log.md` is the canon authority; `story-bible/consistency-report.md` lists open questions for the author.
- **Story bible status:** complete; all author questions answered (decisions log A12-A22).
- **Blueprint status:** Approved by the author 2026-12-15 (`BOOK_BLUEPRINT.md`).
- **Stage 2 status:** In progress. Drafted: ch 1-3 (3,224 + 2,648 + 2,515 words). Next: ch 4, "One Part of Four." Running total: Movement I 8,387 / ~42,000; book 8,387 / ~175,500. Part divider `part-1.md` is in the manifest.
- **Known decisions:**
  - Odo Scarrow (b. YC 267, 44) hunts Factor Agathe Brune of the Counting House, who collected his daughter Wenna on the Scarrow Note (signed YC 210). The red is the Lender's interest. Rule of Weight: only deliberate, clear-headed acts count toward a life's weight; red kills don't.
  - Story runs Day 1 to the Close (Day 73) of YC 311, with a coda on Days 74 and 81. 56 chapters in four movements of fourteen, about 175,000 words planned.
  - Close third, past tense, single POV (Odo) except the chapter 40 coda (Saul Rook).
  - Ending: Odo kills Brune sober, signs the First Note and pays it in full with himself. Every door shuts. Fulmere is spared. About 9,000 die in Corl first.
- **Public template repository:** https://github.com/hottweelz/writing-template-for-ai

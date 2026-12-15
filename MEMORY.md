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

---

## Active project

- **Title:** TBD (Phase 1 pitches in `planning/phase1-premise-pitches.md`: Red Interest / Mauger's Teeth / Slackwater)
- **Genre:** Sword & sorcery (dark, mature), standalone
- **Blueprint status:** Not started. Story bible Phase 1 done, awaiting the author's pitch choice
- **Stage 2 status:** Not started
- **Known decisions:** [Record major creative and structural decisions as they are made]
- **Public template repository:** https://github.com/hottweelz/writing-template-for-ai

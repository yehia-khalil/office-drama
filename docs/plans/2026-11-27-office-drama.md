# Office Drama Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A public Claude Code skill and plugin that gives a multi-agent team persistent characters, relationships, a break room, an HR desk that escalates to the human, and end-of-run awards, without the drama changing the work.

**Architecture:** Markdown only, with no code. `SKILL.md` is loaded by the lead agent (the showrunner). `cast-member.md` is a fill-in block that the showrunner pastes into each worker brief. The JSON templates seed `.office/`. Only the showrunner writes the state; workers only append to `breakroom.md`.

**Tech Stack:** Claude Code skill format (YAML frontmatter + Markdown) and the Claude Code plugin manifest.

**Spec:** `DESIGN.md`

## Global Constraints
- Drama never changes a verdict; a grudge may only make someone look harder.
- Grudges and gossip cite only real events.
- Work outputs stay professional; one aside line only when `settings.aside_in_outputs` is true (default false).
- Workers never read the break room. Only the showrunner writes `cast.json` and `state.json`.
- Every break-room line is signed: `**<Name> (<role>):** <text>`, under about 300 characters, with 1–3 lines per task.
- Score range -5..+5. Defaults: accepted first try +1, praise +1, sent back -1, broke someone's work -2, HR ruling ±2.
- HR triggers: the same point disputed twice, an accusation or refusal, a pair score of -4 or lower, or a character asking for HR.
- No names, tools or paths specific to any one user. Nothing requires git, PRs or a chat integration.

## Review Focus
1. A worker brief that arrives without a drama block: the worker just works normally and never invents a persona.
2. A team whose roles aren't dev/review/test (for example researcher/writer/editor): the starter cast is generated for those roles, with nothing hardcoded.
3. A fight that's really a technical disagreement: HR flags the technical question to the team's normal process and doesn't let the ruling decide it.
4. A missing or corrupt `.office/state.json`: the showrunner re-seeds it from the templates and says so, rather than crashing or inventing history.
5. A breakroom file that keeps growing: the showrunner trims it to a recap once it passes 200 lines.

---

### Task 1: Scaffold, templates and plugin manifest

**Files:**
- Create: `.claude-plugin/plugin.json` (name `office-drama`, version `0.1.0`, MIT licence, description from DESIGN.md's first paragraph)
- Create: `skills/office-drama/templates/starter-cast.json`: four example characters for the roles lead, builder, reviewer and tester. Each has `name`, `role`, `personality`, `quirks[]`, `catchphrase`, `voice`, and the starter set includes one seeded rivalry.
- Create: `skills/office-drama/templates/state.json`, with these keys: `breakroom` (`{ "kind": "file", "path": ".office/breakroom.md" }`), `settings` (`drama_level: "spicy"`, `aside_in_outputs: false`, `events_per_run: 1`, `hr_score_threshold: -4`, `score_events: {...defaults}`), `scores` (`{"A|B": n}`), `moods`, `grudges[]` (`{from, to, receipt, run}`), `alliances[]`, `hr_rulings[]`, `awards[]`, `runs`.
- Create: `skills/office-drama/templates/hr-complaint.md` and `templates/wrap-up.md`.
- Create: `.gitignore` (`.office/`), `LICENSE` (MIT).

- [ ] Step 1: Write the files.
- [ ] Step 2: Validate with `python3 -m json.tool` on each JSON file. Expected: no errors.
- [ ] Step 3: `git init` and commit "Scaffold plugin and templates".

### Task 2: Cast member block

**Files:** Create `skills/office-drama/cast-member.md`.

It contains placeholders the showrunner fills in: `{{name}}`, `{{role}}`, `{{personality}}`, `{{feelings}}` (a one-line feeling about each colleague, plus favourite and nemesis), `{{gossip}}` (the latest 3–5 lines), `{{mood}}` and `{{breakroom_how}}` (how to post). It also carries the worker rules from Global Constraints, plus the required report ending `Mood: <word>. Aside: <one line>.`

- [ ] Step 1: Write it, with RED/GREEN checks borrowed from superpowers:writing-skills. First dispatch a subagent with a small fake task, a filled-in block and a review verdict it hates. Expected: it stays in character in the break room, the verdict follows the evidence, the report ends with the Mood/Aside line, and it doesn't try to read the break room.
- [ ] Step 2: Fix any rule the agent broke and re-run until it passes.
- [ ] Step 3: Commit.

### Task 3: Showrunner SKILL.md

**Files:** Create `skills/office-drama/SKILL.md`. The frontmatter description triggers on requests to make an agent team more human, add drama, give agents personalities or rivalries, or run an office.

Sections, each short:
1. **Setup:** if `.office/` is missing, seed it from the templates, with the cast generated for the team's actual roles (Review Focus 2) and the user's drama level asked once. On corrupt state, re-seed and say so (Review Focus 4).
2. **Briefing:** fill in `cast-member.md` for each worker and append it to the brief. Never put drama into the task itself.
3. **During the run:** read the break room after each worker report. Score events from the reports and the Mood/Aside lines. Update moods, grudges (with receipts) and alliances. At most `events_per_run` office events.
4. **HR desk:** check the triggers, send the complaint to the human using `hr-complaint.md`, and keep any technical question separate (Review Focus 3). Record the ruling, post it to the break room, apply ±2.
5. **Wrap-up:** awards, a newsletter and a 3-line summary using `wrap-up.md`. Trim the break room to a recap once it's over 200 lines (Review Focus 5).
6. **Other break rooms:** how to use a chat tool instead of the file (signed lines, workers post only, the showrunner reads).
7. **Guardrails:** Global Constraints, restated in the showrunner's voice.

- [ ] Step 1: Write it.
- [ ] Step 2: Pressure-test with a subagent playing the showrunner on a scripted run: three workers, one task sent back twice, and one praise. Expected: the scores match the defaults, an HR complaint goes out on the second dispute, and the wrap-up has the awards and newsletter. Then test a non-dev team (researcher/writer/editor) and an empty `.office/`. Expected: a fitting cast, and nothing invented in state.
- [ ] Step 3: Fix and re-run until it passes. Commit.

### Task 4: README

**Files:** Create `README.md`, covering:
- what it is;
- a sample break-room excerpt taken from Task 3's test run;
- install, both as a plugin and by copying into `.claude/skills/`;
- the settings;
- how to share one cast across projects (`~/.claude/office/`);
- guardrails.

- [ ] Step 1: Write it. Step 2: Commit.

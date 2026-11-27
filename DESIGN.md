# Office drama: design

A public, generic skill that makes multi-agent teams feel like a real office. Agents argue, hold grudges, keep a favourite and a nemesis, and take escalated fights to the human. It's meant to be fun to read, and the drama never changes the outcome of the work.

## Who it's for
Anyone running a team of AI agents: Claude Code subagents or agent teams, Orca or Conductor workers, or any setup where one lead agent briefs other agents and collects their results. The skill makes no assumptions about git, PRs or any particular chat tool.

## Goals
- Each role on the team has a persistent character (name, personality, quirks, catchphrase) that carries over between runs.
- Relationships carry over too: a score for each pair, a favourite and a nemesis, and grudges that cite real events from the work.
- Moods, alliances, gossip, and occasional office events (a quit threat, a new hire, a performance review).
- A break room where the characters talk to each other.
- HR desk: fights that escalate go to the human with both sides. The human's ruling is canon, and the characters react to it.
- End-of-run awards and a short office newsletter.

## Non-goals / anti-goals
- Drama never changes a verdict. Reviews, test results and decisions stay evidence-based; a grudge can only make someone look harder.
- No invented history. Grudges and gossip cite things that really happened in this run or earlier ones.
- Work outputs stay professional: code, commits and anything people outside the team read get no drama, or at most a one-line aside if the user turns that on.
- Drama never blocks or slows the real work, and never replaces the team's own escalation path for real technical questions.
- No integrations needed to work. Everything runs on local files.

## Approaches
1. Everyone plays themselves: workers read the break room and write the shared state. It feels the most alive, but agents writing state at the same time clash, and gossip clutters their context.
2. Showrunner only: the lead agent writes all the drama. Safe, but the agents never speak for themselves.
3. **Hybrid (picked).** Workers post in character but don't read the room. The lead agent is the showrunner: it owns the state, reads the room, puts gossip into the next brief, runs the HR desk and writes the awards.

## The design

**Skill layout** (installable as a Claude Code plugin, and also usable by copying the folder into `.claude/skills/`):
- `SKILL.md`: the showrunner's instructions, which the lead agent loads.
- `cast-member.md`: the block the showrunner fills in and pastes into each worker brief (who you are, how you feel about everyone right now, the latest gossip, and the rules).
- `templates/`: a starter cast, the HR complaint message, the awards and the newsletter.

**Two roles**
- *Showrunner* (the lead agent): sets up the cast the first time, keeps the state, adds the drama block to each brief, reads the break room, decides when to escalate, and runs the end-of-run wrap-up.
- *Cast member* (each worker): stays in character, posts to the break room, and ends its report with a one-line "mood + aside" that the showrunner scores.

**State** in `.office/` at the project root, which the user can move to `~/.claude/office/` to keep one cast across all projects.
- `cast.json`: one character per role slot.
- `state.json`: pair scores (-5..+5), moods, grudges with receipts, alliances, HR rulings, and award history.
- `breakroom.md`: the break room. Workers only append to it, one signed line at a time (`**Rami (dev):** ...`), and the showrunner trims old lines into a recap.

Only the showrunner writes `cast.json` and `state.json`.

**Pluggable break room.** The local file is the default. `SKILL.md` adds a short section on swapping in a chat tool (Slack, Discord, an MCP chat room). The rules for that:
- characters still sign each line, because many tools post every agent under one name;
- workers still only post, and only the showrunner reads.

**Score events** (defaults, tunable in `state.json`):

| Event | Effect |
|---|---|
| Work accepted first try | +1 |
| Public praise | +1 |
| Work sent back | -1 |
| Broke someone's work | -2 |
| HR ruling | ±2 |

Each character's favourite is their highest-scoring colleague and their nemesis the lowest. Every new cast starts with one seeded rivalry.

**Worker rules**
- Post 1–3 break-room lines per task, at natural moments (picked up the task, hit a snag, finished), each under about 300 characters.
- Don't read the room.
- Stay in character in the break room and in the report; stay professional in work outputs.

**HR desk.** The showrunner escalates to the human when any of these happens:
- the same point is disputed twice;
- an accusation or a refusal;
- a pair's score reaches -4;
- a character asks for HR.

The complaint includes:
- each side in their own voice (two lines);
- what's really at stake;
- a suggested ruling.

If a real technical question is hidden in the fight, it's flagged separately so it goes through the team's normal process. The ruling is recorded and posted to the break room, and the characters react.

**End of run.** The showrunner posts awards (Employee of the Month, Most Dramatic, plus one made up for this run) and a 5-line newsletter to the break room, and gives the human a 3-line summary.

**Settings** (in `state.json`): drama level (mild / spicy / soap opera), whether a one-line aside is allowed in work outputs, how often office events happen, and the HR thresholds.

## Left to the builder
- The starter cast: names, personalities and seeded rivalries.
- The exact wording of the templates.
- The plugin manifest and a README with a sample break-room excerpt.

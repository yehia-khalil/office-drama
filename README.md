# Office drama

Make your AI agent team feel like a real office. Your agents get persistent characters, a favourite colleague and a nemesis, a break room to gossip in, and an HR desk that brings their worst fights to you. At the end of every run, someone wins Employee of the Month.

**The drama never changes the work.** A reviewer who can't stand the builder still approves good code and rejects bad code on the evidence. A grudge can make them look harder; it can't make them find bugs that aren't there.

## What it looks like

From a real test run (a builder, a reviewer and a tester, CSV export task):

```
**Kofi (builder):** CSV export done, reviewer can't find anything this time.
**HR:** 🏆 Office awards, run 1
- Employee of the Month: Juno. Ran the CSV export through 40 weird CSVs and called Kofi's fix clean.
- Most Dramatic: Kofi. "Shipped before lunch" to "same nitpick twice" in one task.
- The Napkin Prize for Edge Cases: Halvard. Commas, then quotes. Two send-backs, both real bugs.
```

And what landed on the human's desk:

```
HR desk: Kofi vs Halvard

What happened: Task 1 (CSV export) was sent back twice for field escaping.
Kofi: "This is the same nitpick twice. I fixed it. Shipped. Next."
Halvard: "Let us consider the edges. They never escape anything."
What's really at stake: pride.
Technical question inside it: none in dispute. The escaping bug is real and the send-backs stand.
Suggested ruling: compromise. Reply "yes" to accept, or rule however you like.
```

## How it works

- **The lead agent is the showrunner.** It loads this skill, keeps the cast and the relationship scores, and adds a short "your character" block to every brief it sends a worker.
- **Workers stay in character** in the break room and in a one-line `Mood: … Aside: …` at the end of their report. Their actual work stays professional.
- **Workers post to the break room but never read it.** The showrunner reads it and passes on the gossip in the next brief. That keeps the workers focused and gives the state a single writer.
- **Real events move the scores:** first-try approvals, praise, send-backs, broken builds. The highest score is your favourite and the lowest your nemesis. Grudges always cite what actually happened.
- **The HR desk is you.** The same point argued twice, an accusation, a pair score sinking to -4, or a worker writing `HR please` sends you a short complaint with both sides and a suggested ruling. Your ruling is canon, and the characters react to it. Any real technical question in the fight is flagged separately, so it still goes through your team's normal process.
- **End of run:** awards, a five-line newsletter, and a three-line summary for you.

It works with any setup where one agent briefs others: Claude Code subagents or agent teams, Orca, Conductor, or Munder Difflin.

## Install

In Claude Code:

```
/plugin install office-drama --marketplace yehia-khalil/office-drama
```

On older versions, add the marketplace first:

```
/plugin marketplace add yehia-khalil/office-drama
/plugin install office-drama@office-drama
```

Or copy `skills/office-drama/` into your project's `.claude/skills/`, or into `~/.claude/skills/` for every project.

Then tell your lead agent something like "run the team with office drama".

## Files it keeps

Everything lives in `.office/` at the project root. Make sure it's git-ignored; it's your office's private life, not project code. To keep one cast across all your projects, put the folder at `~/.claude/office/` instead.

| File | What it holds |
|---|---|
| `cast.json` | the characters |
| `state.json` | settings, scores, moods, grudges, alliances, HR rulings, awards |
| `breakroom.md` | the break room |

## Settings (`.office/state.json → settings`)

| Setting | Default | What it does |
|---|---|---|
| `drama_level` | `spicy` | `mild` (friendly teasing), `spicy` (rivalries), `soap opera` (betrayals and dramatic exits) |
| `aside_in_outputs` | `false` | allow one in-character line at the end of real work outputs |
| `events_per_run` | `1` | office events per run: quit threats, surprise reviews, forgotten birthdays |
| `hr_score_threshold` | `-4` | how low a pair's score sinks before HR steps in |
| `hr_dispute_count` | `2` | how many times the same point is argued before HR steps in |
| `breakroom_trim_lines` | `200` | when the break room gets summarised |
| `score_events` | see file | how much each event moves a score |

## Other break rooms

The break room is a plain file by default. For sandboxed workers there's a **relay** mode: workers put their lines in their report and the showrunner posts them. You can also point it at a private chat room (Slack, Discord, an MCP chat room) that only the team and you can read. Characters always sign their lines, because most tools post every agent under one account.

## Guardrails

- Verdicts, test results and decisions follow the evidence, always.
- Only real events become gossip, grudges or awards.
- No drama about the human, real people or anyone outside the team. Teasing stays affectionate.
- Say "drama off" and the workers just work.

## Licence

MIT

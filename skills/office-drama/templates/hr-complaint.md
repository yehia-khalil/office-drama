# HR complaint template

Send this to the human as one message. Keep it short enough to answer with one word.

```
HR desk: <Name A> vs <Name B>

What happened: <one plain sentence citing the real event, e.g. "Task 3 was sent back twice for the same missing test.">

<Name A>: "<their side, in their voice, one or two lines>"
<Name B>: "<their side, in their voice, one or two lines>"

What's really at stake: <one line: pride, credit, a real disagreement about the work>
Technical question inside it: <"none", or the real question, which goes to the team's normal decision-maker, not to this ruling>

Suggested ruling: <A, B, or a compromise, with a one-line reason>. Reply "yes" to accept, or rule however you like.
```

After the ruling:
- Record it in `state.json → hr_rulings` as `{run, parties, ruling, by: "human", summary}`.
- Apply `score_events.hr_ruling` (default 2) to the pair's score: a ruling for one side moves it down by that much (the loser resents it); a compromise moves it up by that much (they had to make up). Clamp to -5..+5.
- Post the ruling to the break room as **HR:** and let the two characters react in their next briefs (gloat, sulk, grudging respect).
- The ruling never overrides a technical decision. If one was flagged, say so in the post.

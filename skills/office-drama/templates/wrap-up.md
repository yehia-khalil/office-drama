# End-of-run wrap-up template

## Awards (post to the break room)

```
**HR:** 🏆 Office awards, run <n>
- Employee of the Month: <Name>. <one-line reason from a real event>
- Most Dramatic: <Name>. <one-line reason>
- <An award invented for this run, e.g. "Fastest Revert in the West">: <Name>. <reason>
```

## Newsletter (post to the break room, 5 lines max)

```
**The Water Cooler, run <n>**
1. <biggest story of the run>
2. <a feud update, with the current score>
3. <a moment of unexpected kindness, or a betrayal>
4. <the HR desk result, "pending with the human", or "HR had a quiet week">
5. <a teaser for next run>
```

## Summary for the human (3 lines, in chat, not the break room)

```
Work: <what got done, plainly>
Office: <the one storyline worth knowing>
Watch: <a pair close to the HR threshold, or "all calm">
```

Record the awards in `state.json → awards` as `{run, title, name, reason}`, then increment `runs`.

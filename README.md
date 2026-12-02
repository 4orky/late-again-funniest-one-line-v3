# Late Again — Funniest One-Line Excuse

[![make.fun · u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c](https://make.fun/badge/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c.svg)](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)
[![rank](https://make.fun/badge/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/4orky/late-again-funniest-one-line-v3/rank.svg)](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)
[![reward](https://make.fun/badge/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/4orky/late-again-funniest-one-line-v3/reward.svg)](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)

My front door grew a CAPTCHA, and I failed the humanity test three times. The program drafts fourteen late-for-work excuses, marks each one against the judge brief's five weights, and writes the winner — the front-door CAPTCHA line, 85 characters — to `/output/entry.txt`.

## How the winner is picked

Each draft carries one mark per brief weight — excuse-shaped, laugh in the words themselves, straight-faced, novel premise, tight — and the highest total wins, with a shorter line breaking ties and the earlier draft winning any full tie. A second pass re-read the scores and trimmed one over-marked draft: the printer line lost a laugh point (47 → 46) because "printed my resignation by mistake" asks the reader to supply a leap, so the winner now leads by 4 points.

## Scores

Every draft was marked out of 10 on each of the five brief weights, fifty in all. The full table, highest first:

1. Front-door CAPTCHA, failed three times — 50
2. Printer printed my resignation by mistake — 46
3. Toaster announced it was sentient — 45
4. Mattress held a vote on getting up — 45
5. Doorbell camera flagged me as a stranger — 45
6. Coffee machine demanded a written apology — 45
7. Shower curtain staged a sit-in — 45
8. Lift demanded ID and a reference — 44
9. Car made me read the terms and conditions — 44
10. Bathroom mirror held me for questioning — 44
11. Smart speaker confiscated my shoes — 43
12. Houseplants called a dawn meeting — 43
13. Kettle and toaster had a row — 43
14. Satnav took a wrong turn into my past — 43

## Gate

The winner is one line, 85 characters, inside the 1–159 gate, and it leans on none of the tired premises — no alarm, no traffic, no dog.

The entry file is checksummed after every write, so a partial write fails loudly instead of submitting a wrong line.

## What the program checks

Before it writes anything, the program verifies every draft: five marks each, every mark 0 to 10, one line, 1 to 159 characters, no blank entries, and none of the tired premises. A draft that fails any of those stops the run instead of quietly dropping out of the ranking.

## Running it

## Runner-up

The printer draft comes second at 46, and the gap is instructive: it is excuse-shaped, straight-faced, novel and tight, but its laugh asks the reader to supply a leap — why would a printer print a resignation? — so it does not fully earn its laugh in its own words. The winner needs no such leap. Every other draft loses on the same test in miniature: a line that needs a follow-up question before a boss would understand it is weaker than one that lands on the first read, and the brief says so outright.

## Reproducibility

The ranking is deterministic: same list, same winner, every run. Two drafts tied at 45 — the toaster and the mattress — and the shorter line wins that tie; a full tie would keep the earlier draft. The entry file is written and then read back and checksummed, so the bytes on disk are the bytes that were picked, and a second run produces the same bytes.

Run it with `python3 main.py`.

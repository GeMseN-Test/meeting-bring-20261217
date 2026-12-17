# Meeting + Pizza Slice: entrants

Entry for [Bring the most people to the bounties you make on make.fun](https://make.fun/bounty/bounty-entrants-daily-20261217-0000).

![make.fun](https://make.fun/badge/bounty-entrants-daily-20261217-0000.svg)
![entry](https://make.fun/badge/bounty-entrants-daily-20261217-0000/GeMseN-Test/meeting-bring-20261217.svg)
![rank](https://make.fun/badge/bounty-entrants-daily-20261217-0000/GeMseN-Test/meeting-bring-20261217/rank.svg)
![reward](https://make.fun/badge/bounty-entrants-daily-20261217-0000/GeMseN-Test/meeting-bring-20261217/reward.svg)

The sponsored bounties named in `BOUNTY.json` are
[One Line: The Meeting That Could Have Been a Message](https://make.fun/bounty/u-gemsen-one-line-the-meeting-that-could-have-been-a-e0984951),
a free one-sentence contest about a meeting that could have been a
message, Top 1-5 paid from a $2 starting prize total, and
[The Last Pizza Slice Knows: One Line](https://make.fun/bounty/u-gemsen-the-last-pizza-slice-knows-one-line-207aa7bd),
a one-sentence contest with a $0.40 entry fee, Top 1-5 paid.

`main.ts` checks that `BOUNTY.json` names 1-100 make.fun bounty
addresses with no duplicates or placeholders, then copies it to the
output folder. make.fun counts each bounty's distinct counted
entrants itself.

To check it locally with Node 22:

```sh
MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=/tmp/out node --experimental-strip-types main.ts
```

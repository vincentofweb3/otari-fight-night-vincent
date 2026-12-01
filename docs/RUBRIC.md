# RUBRIC: how this project targets the official scoring

## The weights

The brief for this project states the official weights as: cost 30, accuracy 25, originality 20,
runtime 15, presentation 10.

The official DoraHacks event page (fetched 2026-11-26,
`https://dorahacks.io/hackathon/mozilla-jam-sesh-1/detail`) publishes the same five point values,
30 / 25 / 20 / 15 / 10, under these criterion names: **Beat the stock team**, **Architecture
story**, **Pound for pound**, **Show and tell**, **Friction log**. The brief's labels are used
below as the row labels, with the official criterion beside it so nothing is ambiguous.

| Weight | Label used in the brief | Official criterion | What judges look for | What this project targets |
|---|---|---|---|---|
| 30 | cost | Beat the stock team | The net-repair delta against the stock team on the entrant's own machine, and whether it holds on a second seed | The whole conservative-local design: fewer broken clean cells is the cheapest way to raise net repair, because net repair subtracts broken clean cells from fixed dirty cells. `prompts/conservative-clean.md` and `prompts/conservative-check.md` ask for minimal repair instead of a rewrite |
| 25 | accuracy | Architecture story | Why the job is split this way, and evidence in the log that each stage changed the result | The architecture stays the starter's: one local model, a map stage named `clean`, a verify stage named `check`, batches of 5. The story is the prompt change, not a new topology: `docs/SPEC.md` gives the stage-by-stage behavior and the invariants, and `docs/EXPERIMENTS.md` has the runs that show whether `check` earns its seconds |
| 20 | originality | Pound for pound | Net repair per GB of model weights, and seconds taken | One model, `qwen2.5:3b`, on its stock digest. No vote, no second model, no new weights, so the team loads the same weights as the stock team and keeps the stock team's request count and clock. The length of the new prompts is the only new cost, and it is measured against the stock prompts in `docs/EXPERIMENTS.md` |
| 15 | runtime | Show and tell | A screen recording of up to 3 minutes with a voice, showing the fight, the card and what changed and why | `docs/DEMO.md` is the 3-minute script: the fight, the card, the prompt diff, and the narration. The video itself has to be recorded by the human entrant |
| 10 | presentation | Friction log | Specific, honest answers to the three feedback questions in `SUBMISSION.md` | `SUBMISSION.md` section 3 now carries a drafted answer for each of the three questions, written with the measured numbers and the friction log we actually hit: the HTTP 502 `LLM provider error` and `The gateway could not connect to the provider`, the battery sleep behind them, the OOM kill, the Ollama load timeout and the gateway's own timeout. Each draft is marked `HUMAN CONFIRM` with a short and a long wording, so the entrant confirms it and says it in their own words |

## Eligibility, from the same page

These are pass or fail conditions, not points, and they constrain everything above:

- Requests served locally must be 100%. The team names one local Ollama model and no hosted model.
- Plain public Ollama tags only, no `-cloud` tags, no custom Modelfiles.
- The team must fit in 16 GB of RAM. One 3B model does.
- Scored settings are `PRESET=medium` and `ROWS=50`.
- The official stock sha256 `13571dac3037` on the card, and a clean answer-key check.
- The scoring seed is never published. The top entries are rerun by the organizers on a 16 GB
  machine, and the rerun is what counts.

## How the 30 points are actually won

Net repair is `(dirty cells fixed - clean cells broken) / dirty cells`. Both terms share the same
denominator, so a broken clean cell cancels a fixed dirty cell one for one. The conservative
prompts therefore target the second term directly: valid cells are copied verbatim, only clearly
malformed cells are rewritten, and a questionable cell is left alone. The cost of being conservative
is a missed repair; the cost of being wrong is a cancelled repair plus a negative contribution.
That trade is the whole bet, and `docs/EXPERIMENTS.md` is how it gets measured.

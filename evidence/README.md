# Evidence: the cards behind the numbers in SUBMISSION.md

Six scored fights on the entrant's own laptop, plus the request log of each one: four with this
team's configuration, one ablation, and two stock-versus-stock control runs. The cards are the
organizer's own `fight-card.json` output, byte for byte; the logs carry request metadata only
(team, stage, model, provider, rows in and out, seconds, token counts, error text). No dataset rows,
no prompts, no keys.

| File | Run id | Seed / rows | Team file and sha256 | Ours | Stock | Delta | Failed requests, ours / stock |
|---|---|---|---|---|---|---|---|
| `fight-card-seed-12345-2stage.json` | `20261130T092759050899Z` | 12345 / 50 | `team.yml` `00d1b212c177` | 50.6% | 24.7% | +25.9 | 0 / 0 |
| `fight-card-seed-67890-2stage.json` | `20261130T003012303091Z` | 67890 / 50 | `team.yml` `00d1b212c177` | 63.8% | 49.3% | +14.5 | 0 / 0 |
| `fight-card-seed-12345-1stage-ablation.json` | `20261129T211908408945Z` | 12345 / 50 | `team-ablation.yml` `7889388ad4ce` | 32.1% | 28.4% | +3.7 | 0 / 0 |
| `fight-card-seed-31337-2stage-insurance.json` | `20261130T205759799492Z` | 31337 / 50 | `team.yml` `00d1b212c177` | 74.7% | 69.0% | +5.7 | 0 / 0 |

The first two are the submission candidates. The third is the ablation: the same clean prompt with
the `check` stage removed, on the same seed and the same file, so the two-stage run can be read as
"the second stage is what earns the difference" instead of an assertion. The fourth is the
insurance run: a third seed, fought after the two submission candidates were already in place,
with the team file unchanged. It is here because it is the least flattering of the three `team.yml`
cards: the stock team is much stronger on that file, our lead shrinks with it, and the control
runs below show that its +5.7 point delta sits inside the stock team's own spread on that file.
The two control cards are the stock team against itself on the same seed 31337 file.

## Verify them

```bash
uv run fight.py check-card evidence/fight-card-seed-12345-2stage.json
uv run fight.py check-card evidence/fight-card-seed-67890-2stage.json
uv run fight.py check-card evidence/fight-card-seed-12345-1stage-ablation.json
uv run fight.py check-card evidence/fight-card-seed-31337-2stage-insurance.json
uv run fight.py check-card evidence/control-card-stock-vs-stock-seed-31337-run1.json
uv run fight.py check-card evidence/control-card-stock-vs-stock-seed-31337-run2.json
```

The `fight-stdout-*.log` files are the console output of the fights themselves, as the terminal
printed it: the per-request lines, the two net-repair lines and the saved run directory. They are
what the demo video shows on screen, so a judge can read the same fight output without running
anything. `fight-stdout-stock-control-31337.log` holds both control fights and the two stock
against stock deltas.

Each one exits 0 and prints:

```text
fight-card-<name>.json: PASS. Referee commit is on main, hashes match, local, scored config, no answer-key flags. Now rerun it.
```

`PASS` means the card may be rerun. It is not a score: the organizers rerun the team themselves on
their own machine and on a seed they roll when submissions close.

## The machine these came from

Intel Core i7-5500U (2 cores, 4 threads), Intel HD 5500, no CUDA, 9 GB RAM available to WSL2,
Ollama 0.40.18 serving `qwen2.5:3b` at digest `357c53fb659c`, the Otari gateway 0.54.0 in Docker.
Every request was served locally; each card says 100% local. The rerun happens on a 16 GB
machine, where the stock team is stronger than it was here, so treat the absolute percentages as
this machine's numbers and the deltas as the comparison that was measured under the same conditions
on both sides.

## Noise

The stock team is stochastic, so the same seed does not give it the same score twice. On seed
12345 the stock side scored 24.7% and 28.4% in two runs, a 3.7-point spread; the organizer
measured 42.0% and 40.9% on their reference machine, about a point or two. Both two-stage runs
above are outside that band.

## The control runs: the stock team against itself

Two fights on the seed 31337 file (sha256 `3af8414a628a`) with `teams/stock.yml` on both sides,
so every clean side is one more sample of the stock team's score on that file:

| run | stock side | stock side as "yours" | failed requests |
|---|---|---|---|
| `control-card-stock-vs-stock-seed-31337-run1.json` (`20261201T050704889458Z`) | 58.6% | 58.6% | 0 / 2 |
| `control-card-stock-vs-stock-seed-31337-run2.json` (`20261201T071803086823Z`) | 59.8% | 62.1% | 0 / 0 |

With the stock sample of the submitted seed 31337 fight (69.0%, 0 failed requests), four clean
samples of the same stock configuration on that file scored 58.6%, 59.8%, 62.1% and 69.0%: a
**10.4-point spread**. The three control samples cluster between 58.6% and 62.1%, and the stock
sample of the submitted fight is the high outlier. That fight's stock side also took 14454.4
request seconds against about 3400 in the controls, so it did not run under the same machine
conditions.

Consequence, and it is the honest one: the +5.7 point delta of the seed 31337 card is inside that
10.4-point spread, so it is reported and not claimed. The lead is claimed on the two seeds where
it is larger than the measured spread: +25.9 points on seed 12345, where the stock team's own
spread on that file is 3.7 points, and +14.5 points on seed 67890, where no control band was
measured, so that one stands as a single measured fight rather than as a band-backed result.

The seed matters more than the noise. The stock side scored 24.7%, 49.3% and 69.0% on the three
files above, and our lead over it was +25.9, +14.5 and +5.7 points. The lead shrinks as the stock
team gets better on the file, so the honest reading of the three cards is "the two-stage team was
ahead on every seed tried, by between 5.7 and 25.9 points, and on the file where the stock team's
own spread is widest that margin is inside its noise", not "it wins by 25 points". The
organizers rerun on their own machine and their own seed, where the stock team is stronger than it
was here.

[VERIFIED: local file evidence/fight-card-seed-12345-2stage.json]
[VERIFIED: local file evidence/fight-card-seed-67890-2stage.json]
[VERIFIED: local file evidence/fight-card-seed-12345-1stage-ablation.json]
[VERIFIED: local file evidence/fight-card-seed-31337-2stage-insurance.json]
[VERIFIED: local file evidence/control-card-stock-vs-stock-seed-31337-run1.json]
[VERIFIED: local file evidence/control-card-stock-vs-stock-seed-31337-run2.json]
[VERIFIED: local file docs/organizers.md]

# Evidence: the cards behind the numbers in SUBMISSION.md

Four scored fights on the entrant's own laptop, plus the request log of each one. The cards are
the organizer's own `fight-card.json` output, byte for byte; the logs carry request metadata only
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
insurance run: a third seed, fought after the submission candidates were already in place, with
the team file unchanged. It is here because it is the least flattering of the three `team.yml`
cards, and it shows that the margin follows the seed: the stock team is much stronger on this
file, and our lead shrinks with it.

## Verify them

```bash
uv run fight.py check-card evidence/fight-card-seed-12345-2stage.json
uv run fight.py check-card evidence/fight-card-seed-67890-2stage.json
uv run fight.py check-card evidence/fight-card-seed-12345-1stage-ablation.json
uv run fight.py check-card evidence/fight-card-seed-31337-2stage-insurance.json
```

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

The seed matters more than the noise. The stock side scored 24.7%, 49.3% and 69.0% on the three
files above, and our lead over it was +25.9, +14.5 and +5.7 points. The lead shrinks as the stock
team gets better on the file, so the honest reading of the three cards is "the two-stage team was
ahead on every seed tried, by between 5.7 and 25.9 points", not "it wins by 25 points". The
organizers rerun on their own machine and their own seed, where the stock team is stronger than it
was here.

[VERIFIED: local file evidence/fight-card-seed-12345-2stage.json]
[VERIFIED: local file evidence/fight-card-seed-67890-2stage.json]
[VERIFIED: local file evidence/fight-card-seed-12345-1stage-ablation.json]
[VERIFIED: local file evidence/fight-card-seed-31337-2stage-insurance.json]
[VERIFIED: local file docs/organizers.md]

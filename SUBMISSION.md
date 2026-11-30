# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Both cards below passed the organizer's own gate before they were pasted here:

```
$ uv run fight.py check-card
fight-card.json: PASS. Referee commit is on main, hashes match, local, scored config, no answer-key flags. Now rerun it.
exit=0
```

They are the apples-to-apples pair. On both seeds the stock team and this team ran on the same
messy file, on the same machine, in the same fight, and **neither side lost a request**, so the
deltas below are the prompts and not a machine that fell over. [VERIFIED: local file
runs/20261130T092759050899Z/fight-card.json]

| | seed 12345 | seed 67890 |
|---|---|---|
| this team, net repair | **50.6%** | **63.8%** |
| stock team, net repair | 24.7% | 49.3% |
| delta in points | **+25.9** | **+14.5** |
| dirty cells fixed, this team | 48 / 81 | 44 / 69 |
| dirty cells fixed, stock | 44 / 81 | 36 / 69 |
| clean cells broken, this team | 7 | 0 |
| clean cells broken, stock | 24 | 2 |
| cells exactly right, this team | 81.2% | 88.0% |
| cells exactly right, stock | 77.0% | 86.0% |
| failed requests, stock / this team | 0 / 0 | 0 / 0 |
| request seconds, stock / this team | 4383.1 / 6466.4 | 7329.0 / 10677.0 |
| requests, stock / this team | 12 / 24 | 12 / 23 |
| net repair per GB, this team | 26.2 | 33.1 |
| requests served locally | 100% | 100% |

Absolute repair rate per column, the share of the dirty cells in that column that were repaired.
Stock against this team:

| column | seed 12345 | seed 67890 |
|---|---|---|
| date | 80.0% / 75.0% | 88.2% / 88.2% |
| vendor | 29.4% / 41.2% | 0.0% / 23.1% |
| amount | 53.8% / 69.2% | 90.0% / 100.0% |
| category | 46.4% / 50.0% | 31.6% / 52.6% |
| note | 100.0% / 100.0% | 60.0% / 60.0% |

The two cards are the `team.yml` and the two prompt files in this repo: the team sha256 on both is
`00d1b212c177`, the stock sha256 is the official `13571dac3037`, the model digest is the official
`357c53fb659c` for `qwen2.5:3b`, and the answer-key check on both is clean. [VERIFIED: local file
docs/FACTS.md]

Two earlier cards from this project exist under `runs/` and are **not** the ones being submitted:
`runs/20261128T052128777857Z` and `runs/20261128T155020358454Z`. On this laptop the stock team
lost 2 requests on the first and 8 on the second to the gateway's provider timeout, and the
organizer's gate rejects both:

```
$ uv run fight.py check-card runs/20261128T052128777857Z/fight-card.json
fight-card.json: FAIL
  - stock team had 2 failed request(s); its score may be depressed
exit=2
```

The cause was the machine, not the team file: this Windows laptop's sleep timers were not all off,
and the gateway loses the provider connection when the host sleeps. The fix was the power settings
(`powercfg`), not a prompt change, and after it the stock side kept all of its requests on all
three fights of the final round. [VERIFIED: local file docs/AUDIT.md]

**Seed 12345, `ROWS=50 PRESET=medium`, run directory `runs/20261130T092759050899Z`:**

```markdown
# Fight card: Otari Fight Night

**conservative-local** beat the stock team by **+25.9 points**: net repair 50.6% vs 24.7% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-11-30T12:48:24+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 5.15.167.4-microsoft-standard-WSL2 (x86_64)
- CPU: Intel(R) Core(TM) i7-5500U CPU @ 2.40GHz
- RAM: 9 GB
- GPU: none detected
- Ollama 0.40.18, Otari unknown at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 24.7% | **50.6%** (+25.9) |
| Problems fixed | 44 / 81 | 48 / 81 |
| Clean cells broken | 24 | 7 |
| Cells exactly right (reference) | 77.0% | 81.2% |
| Duplicates kept | 0 | 3 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 1 |
| Rows a model lost or garbled (kept as-is) | 16 | 1 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 31 | 36 |
| Request seconds (including failures) | 4383.1 | 6466.4 |
| Requests | 12 | 24 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 12.8 | 26.2 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 80.0%, vendor 29.4%, amount 53.8%, category 46.4%, note 100.0%

Repair rate per column, yours: date 75.0%, vendor 41.2%, amount 69.2%, category 50.0%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 24 |
| Errors | 0 | 0 |
| Prompt tokens | 17570 | 48387 |
| Completion tokens | 6693 | 6842 |
| Avg gateway latency (ms) | 364581 | 267790 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 12 | 58 | 3366.3 | 1 | 0 |
| check | qwen2.5:3b | 12 | 56 | 3100.1 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 24037 | 3499 | 49.9% | 52.1% | ollama: 12 |
| check | 24350 | 3343 | 50.1% | 47.9% | ollama: 12 |

Most request time: **clean** (52.1%). Most tokens: **check** (50.1%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.24.20.19:11434`
- Prompt bytes: stock 1746, yours 8521
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `00d1b212c177`, stock `13571dac3037`.
```

**Seed 67890, `ROWS=50 PRESET=medium`, run directory `runs/20261130T003012303091Z`:**

```markdown
# Fight card: Otari Fight Night

**conservative-local** beat the stock team by **+14.5 points**: net repair 63.8% vs 49.3% on 50 rows (56 messy, 69 problems), preset `medium`. Generated 2026-11-30T09:15:38+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 5.15.167.4-microsoft-standard-WSL2 (x86_64)
- CPU: Intel(R) Core(TM) i7-5500U CPU @ 2.40GHz
- RAM: 9 GB
- GPU: none detected
- Ollama 0.40.18, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 49.3% | **63.8%** (+14.5) |
| Problems fixed | 36 / 69 | 44 / 69 |
| Clean cells broken | 2 | 0 |
| Cells exactly right (reference) | 86.0% | 88.0% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 2 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 44 | 38 |
| Request seconds (including failures) | 7329.0 | 10677.0 |
| Requests | 12 | 23 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 25.5 | 33.1 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 88.2%, vendor 0.0%, amount 90.0%, category 31.6%, note 60.0%

Repair rate per column, yours: date 88.2%, vendor 23.1%, amount 100.0%, category 52.6%, note 60.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | n/a | 23 |
| Errors | n/a | 0 |
| Prompt tokens | n/a | 46384 |
| Completion tokens | n/a | 7215 |
| Avg gateway latency (ms) | n/a | 454966 |
| Cost | n/a | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 12 | 56 | 6515.7 | 0 | 0 |
| check | qwen2.5:3b | 11 | 52 | 4161.3 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 23993 | 3494 | 51.3% | 61.0% | ollama: 12 |
| check | 22391 | 3721 | 48.7% | 39.0% | ollama: 11 |

Most request time: **clean** (61.0%). Most tokens: **clean** (51.3%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.24.20.19:11434`
- Prompt bytes: stock 1746, yours 8521
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=67890 PRESET=medium ROWS=50 make fight`. Messy file sha256 `76ba97fe5783`. Team file sha256 `00d1b212c177`, stock `13571dac3037`.
```

<!-- HUMAN TODO: The two cards above are already pasted from real runs in this environment and
both passed `uv run fight.py check-card` with exit code 0. Read them once, and keep them if you
agree with the numbers. If you rerun a fight before submitting, replace the card with the new one
and paste its check-card output here.
Numbers to copy, and where each one lives (all inside the run directory the fight printed as
`saved run: runs/<timestamp>`; the project-root copy is only the last run):
- The card itself: `runs/20261130T092759050899Z/fight-card.md` for seed 12345 and
  `runs/20261130T003012303091Z/fight-card.md` for seed 67890.
- Seed and row count: the card's "Reproduce" section, which also prints the messy file sha256.
- Requests served locally, for your team: the "Stock vs your team" table, `Requests served locally`
  row, "yours" column. It has to read 100%. [VERIFIED: local file AGENTS.md]
- Stock sha256: the "Reproduce" section, `stock 13571dac3037`. [VERIFIED: local file fightnight/integrity.py]
- Model digest: the "Integrity" section, `qwen2.5:3b 357c53fb659c`. [VERIFIED: local file fightnight/integrity.py]
- Answer-key check: the last line of the "Integrity" section, which has to read
  "no dataset ids or golden rows found in prompts".
Run the steps in `docs/RUNBOOK.md`; it lists every file and row for every number. -->

## 2. Team

Your `team.yml` and every prompt it uses are in the repo. The team sha256 on your card must match
them. In a few sentences: why did you split the job this way, and which stage made the difference?

<!-- HUMAN TODO: In a few sentences, why did you split the job this way, and which stage made the difference? Use the numbers from your own runs. `docs/SPEC.md` has the architecture and the reasoning.
Numbers to copy, and where each one lives (in `runs/<run>/fight-card.md`, the scored run):
- Your net repair and the stock team's, and the delta in points: the "Stock vs your team" table,
  `Net repair` row, and the headline line above the table.
- Dirty cells fixed and clean cells broken, for both teams: the same table, `Problems fixed` and
  `Clean cells broken` rows. The argument in `docs/SPEC.md` is that broken clean cells cancel
  fixed dirty cells one for one.
- Which stage did the work: the "Your team, stage by stage" table, the `clean` and `check` rows
  (requests, rows, seconds, rows lost or garbled), and the "Where the work went" table for prompt
  tokens and time share per stage.
- The cost side, if you mention it: `Request seconds`, `Requests`, `Model weights loaded` and
  `Net repair per GB` rows of the same table.
Measured answers to "which stage made the difference", from the ablation on the same seed and the
same messy file, so you can write this from facts:
- The team without the `check` stage, `team-ablation.yml`, run directory
  `runs/20261129T211908408945Z`: net repair 32.1%, 33 of 81 fixed, 7 broken, 2611.8 request
  seconds, 12 requests, against the stock team's 28.4%, so +3.7 points, which is the size of the
  stock team's own run to run spread on that file.
- The team with the `check` stage, `team.yml`, run directory `runs/20261130T092759050899Z`: net
  repair 50.6%, 48 of 81 fixed, 7 broken, 6466.4 request seconds, 24 requests, against the stock
  team's 24.7%, so +25.9 points.
- The check stage is worth 15 more fixed cells and no more broken cells, for 2.5 times the request
  seconds and the same 1.93 GB of weights. [VERIFIED: local file docs/AUDIT.md]
Do not write a number that is not on a card. -->

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

<!-- HUMAN TODO: Where did setup or the fight slow you down or break? Steps to reproduce if you can.
Numbers to copy, and where each one lives (in `runs/<run>/fight-card.md`, the scored run):
- Request seconds for your team and for stock: the `Request seconds` row of the "Stock vs your
  team" table.
- Failed requests, and rows a model lost or garbled: the `Failed requests` and
  `Rows a model lost or garbled (kept as-is)` rows of the same table.
- Average gateway latency per request: the "Otari usage" table, `Avg gateway latency (ms)` row.
- Which commit produced the run, and whether the working tree was dirty at the time:
  `runs/<run>/run.json`, fields `revision` and `working_tree_dirty`.
For setup problems that have no number on the card, write the step that failed and the exact
command, for example the Docker Desktop WSL integration message or the first model pull time. -->

**What did you look for in Otari (dashboard, logs, config) and not find?**

<!-- HUMAN TODO: What did you look for in Otari (dashboard, logs, config) and not find?
Numbers to copy, and where each one lives (in `runs/<run>/fight-card.md`, the scored run):
- What the gateway actually reports per team: the "Otari usage (from the gateway's own log, per
  team key)" table, with request count, error count, prompt tokens, completion tokens, average
  latency and cost.
- Which provider served each stage: the "Providers (requests)" column of the "Where the work
  went" table.
- The gateway URL and the address Otari used to reach Ollama from inside Docker: the
  `Ollama ... Otari ... at ...` line of the "Machine" section, and the `Otari reached Ollama at ...`
  line of the "Integrity" section.
- Per request, if you needed it: `runs/<run>/fight-log.jsonl`, one JSON object per line, with the
  stage, model, provider, rows in and out, seconds and tokens.
The dashboard itself is at `http://localhost:8000`; the admin key is printed by `make keys`.
[VERIFIED: local file fightnight/cli.py] -->

**Would you put Otari in front of your own local models after this? Why or why not?**

<!-- HUMAN TODO: Would you put Otari in front of your own local models after this? Why or why not?
Numbers to copy, and where each one lives (in `runs/<run>/fight-card.md`, the scored run):
- Cost per fight, as the gateway reported it: the `Cost` row of the "Otari usage" table, for your
  team and for stock.
- Requests served locally, for your team: the `Requests served locally` row of the "Stock vs your
  team" table.
- Throughput you would care about: the `Request seconds` and `Requests` rows of the same table,
  and the per-stage seconds in the "Your team, stage by stage" table.
Say yes or no in the first sentence, then the numbers. -->

## 4. Video

Link to your screen recording, up to 3 minutes, with your voice: `make fight` running, your fight
card, and what you changed in `team.yml` and why.

<!-- HUMAN TODO: Link to your own screen recording, up to 3 minutes, with your voice. The timed script is in `docs/DEMO.md`.
Numbers to copy, and where each one lives:
- The seed and row count visible on the card you record: the card's headline line and its
  "Reproduce" section, from the same run you paste into section 1.
- The two net repair numbers and the delta you say out loud: the "Stock vs your team" table,
  `Net repair` row.
The video has to be your own screen recording with your own voice, under three minutes, with no
AI-generated video. [VERIFIED: local file README.md] -->

# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Paste your `fight-card.md` here. Its "Requests served locally" row must show 100% for your team, the official
stock sha256 `13571dac3037`, and a clean answer-key check in the Integrity section. Run it on a second seed too if you can; judges like a delta that holds.

Below is the card from the scored configuration that has actually run in this environment, on
`SEED=12345 ROWS=50 PRESET=medium`, run directory `runs/20261128T052128777857Z`, git `5b04833`, with
a dirty working tree (the team file and the two prompts are the changes). Its team sha256 is
`00d1b212c177`, which is the sha256 of the `team.yml` and the two prompt files in this repo, so the
card and the files match. [VERIFIED: local file fight-card.md]

Two things to say about these cards in the feedback answers. First, this team scored 56.8% and
59.4% net repair on the two seeds, with 4 and 3 clean cells broken, 0 and 1 failed requests, 0 real
rows dropped and 0 junk rows kept in both. Second, the stock team lost 2 requests to gateway
timeouts on the first seed and 8 on the second, which is where its 71 rows lost or garbled come
from, so the headline deltas of +33.3 and +47.8 points are mostly the machine and not the prompts.
On the two 20 row runs, where both teams kept all their requests, the same team scored 63.9% and
69.4% against the stock team's 50.0% and 55.6%. [VERIFIED: local file docs/AUDIT.md]

**Seed 12345, `ROWS=50 PRESET=medium`, run directory `runs/20261128T052128777857Z`:**

```markdown
# Fight card: Otari Fight Night

**conservative-local** beat the stock team by **+33.3 points**: net repair 56.8% vs 23.5% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-11-28T12:02:33+00:00.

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
| Net repair | 23.5% | **56.8%** (+33.3) |
| Problems fixed | 41 / 81 | 50 / 81 |
| Clean cells broken | 22 | 4 |
| Cells exactly right (reference) | 75.8% | 81.2% |
| Duplicates kept | 1 | 4 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 29 | 1 |
| Failed requests (timeouts, gateway errors) | 2 | 0 |
| Real rows a model tried to delete (refused) | 18 | 35 |
| Request seconds (including failures) | 6370.4 | 13924.4 |
| Requests | 12 | 24 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 12.2 | 29.4 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 23.5%, amount 84.6%, category 35.7%, note 100.0%

Repair rate per column, yours: date 75.0%, vendor 47.1%, amount 76.9%, category 50.0%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 24 |
| Errors | 2 | 0 |
| Prompt tokens | 14712 | 48383 |
| Completion tokens | 5258 | 6801 |
| Avg gateway latency (ms) | 523830 | 574046 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 12 | 58 | 3996.8 | 1 | 0 |
| check | qwen2.5:3b | 12 | 56 | 9927.6 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 24037 | 3490 | 49.9% | 28.7% | ollama: 12 |
| check | 24346 | 3311 | 50.1% | 71.3% | ollama: 12 |

Most request time: **check** (71.3%). Most tokens: **check** (50.1%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `5b04833`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.24.20.19:11434`
- Prompt bytes: stock 1746, yours 8521
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `00d1b212c177`, stock `13571dac3037`.
```

**Seed 67890, `ROWS=50 PRESET=medium`, run directory `runs/20261128T155020358454Z`:**

```markdown
# Fight card: Otari Fight Night

**conservative-local** beat the stock team by **+47.8 points**: net repair 59.4% vs 11.6% on 50 rows (56 messy, 69 problems), preset `medium`. Generated 2026-11-29T01:55:48+00:00.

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
| Net repair | 11.6% | **59.4%** (+47.8) |
| Problems fixed | 10 / 69 | 44 / 69 |
| Clean cells broken | 2 | 3 |
| Cells exactly right (reference) | 75.6% | 85.6% |
| Duplicates kept | 0 | 3 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 71 | 5 |
| Failed requests (timeouts, gateway errors) | 8 | 1 |
| Real rows a model tried to delete (refused) | 24 | 32 |
| Request seconds (including failures) | 12532.3 | 10074.8 |
| Requests | 12 | 23 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 6.0 | 30.8 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 23.5%, vendor 7.7%, amount 30.0%, category 5.3%, note 10.0%

Repair rate per column, yours: date 94.1%, vendor 15.4%, amount 100.0%, category 52.6%, note 60.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | n/a | 23 |
| Errors | n/a | 1 |
| Prompt tokens | n/a | 44479 |
| Completion tokens | n/a | 6439 |
| Avg gateway latency (ms) | n/a | 434197 |
| Cost | n/a | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 12 | 56 | 6426.8 | 5 | 1 |
| check | qwen2.5:3b | 11 | 54 | 3648.1 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 21969 | 3127 | 49.3% | 63.8% | ollama: 11, unknown: 1 |
| check | 22510 | 3312 | 50.7% | 36.2% | ollama: 11 |

Most request time: **clean** (63.8%). Most tokens: **check** (50.7%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `5b04833`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.24.20.19:11434`
- Prompt bytes: stock 1746, yours 8521
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=67890 PRESET=medium ROWS=50 make fight`. Messy file sha256 `76ba97fe5783`. Team file sha256 `00d1b212c177`, stock `13571dac3037`.
```

<!-- HUMAN TODO: Paste your own fight-card.md here, and say which seed or seeds you ran it on.
Numbers to copy, and where each one lives (all inside the run directory the fight printed as
`saved run: runs/<timestamp>`; the project-root copy is only the last run):
- The card itself: `runs/<run>/fight-card.md`, from the run with `SEED=12345 ROWS=50 PRESET=medium`.
  Paste it whole, then paste the second-seed card (`SEED=67890`) below it.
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
Do not write a number that is not on the card. -->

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

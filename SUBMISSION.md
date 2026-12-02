# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Every card below passed the organizer's own gate before it was pasted here:

```
$ uv run fight.py check-card
fight-card.json: PASS. Referee commit is on main, hashes match, local, scored config, no answer-key flags. Now rerun it.
exit=0
```

They are apples to apples. On every seed the stock team and this team ran on the same messy file, on
the same machine, in the same fight, and **neither side lost a request**, so the deltas below are
the prompts and not a machine that fell over. [VERIFIED: local file
evidence/fight-card-seed-12345-2stage.json] [VERIFIED: local file
evidence/fight-card-seed-67890-2stage.json] [VERIFIED: local file
evidence/fight-card-seed-31337-2stage-insurance.json]

| | seed 12345 | seed 67890 | seed 31337 |
|---|---|---|---|
| this team, net repair | **50.6%** | **63.8%** | **74.7%** |
| stock team, net repair | 24.7% | 49.3% | 69.0% |
| delta in points | **+25.9** | **+14.5** | **+5.7** |
| dirty cells fixed, this team | 48 / 81 | 44 / 69 | 68 / 87 |
| dirty cells fixed, stock | 44 / 81 | 36 / 69 | 61 / 87 |
| clean cells broken, this team | 7 | 0 | 3 |
| clean cells broken, stock | 24 | 2 | 1 |
| cells exactly right, this team | 81.2% | 88.0% | 91.2% |
| cells exactly right, stock | 77.0% | 86.0% | 89.2% |
| failed requests, stock / this team | 0 / 0 | 0 / 0 | 0 / 0 |
| request seconds, stock / this team | 4383.1 / 6466.4 | 7329.0 / 10677.0 | 14454.4 / 10098.7 |
| requests, stock / this team | 12 / 24 | 12 / 23 | 12 / 22 |
| net repair per GB, this team | 26.2 | 33.1 | 38.7 |
| requests served locally | 100% | 100% | 100% |

This team was ahead on every seed tried, by between **+5.7 and +25.9 points**. The stock baseline
moves with the file: it scored 24.7%, 49.3% and 69.0% on these three files, so the lead shrinks
when the file is easy for the stock team and widens when it is not. The honest claim is the range,
not the best number. Seed 31337 was fought after the two cards above, as insurance, on a seed no
earlier run had used; its card and request log are in `evidence/`, and it is listed here for the
same reason the other two are: a claim the organizers can check.

The stock team is stochastic, so before quoting a delta we measured how far it moves on its own.
Two control fights, the stock team against itself on the seed 31337 file, are in `evidence/` and
pass the organizer's gate:

| stock team's own runs on the seed 31337 file | net repair | failed requests |
|---|---|---|
| control run 1, stock side | 58.6% | 0 |
| control run 1, "yours" side | 58.6% | 2, excluded |
| control run 2, stock side | 59.8% | 0 |
| control run 2, "yours" side | 62.1% | 0 |
| the submitted seed 31337 fight, stock side | 69.0% | 0 |

Four clean samples of the same stock configuration on that file, so a **10.4-point spread**. That
is wider than the +5.7 point delta of the seed 31337 card, so that card is reported and not
claimed: on that file the stock team is strong enough and noisy enough that our lead sits inside
its own spread. The claim that survives the control is the one from the seed where the stock's
spread is small: on seed 12345 it scored 24.7% and 28.4%, a 3.7-point band, against our +25.9
points. On seed 67890 the lead is +14.5 points in one measured fight, with no control band measured
on that file, so that one stands as a single fight and not as a band-backed result.
[VERIFIED: local file evidence/README.md]

Absolute repair rate per column, the share of the dirty cells in that column that were repaired.
Stock against this team:

| column | seed 12345 | seed 67890 | seed 31337 |
|---|---|---|---|
| date | 80.0% / 75.0% | 88.2% / 88.2% | 77.3% / 86.4% |
| vendor | 29.4% / 41.2% | 0.0% / 23.1% | 52.4% / 61.9% |
| amount | 53.8% / 69.2% | 90.0% / 100.0% | 93.8% / 81.2% |
| category | 46.4% / 50.0% | 31.6% / 52.6% | 58.3% / 79.2% |
| note | 100.0% / 100.0% | 60.0% / 60.0% | 100.0% / 100.0% |

The one column where the stock team beats this team on seed 31337 is `amount`. The conservative
prompts leave an amount alone unless the dirty value is unambiguously recoverable from the row,
and on that file the stock team was willing to normalize more of them. That is the known weak spot,
named here rather than hidden.

The cards are the `team.yml` and the two prompt files in this repo: the team sha256 on every one
of them is `00d1b212c177`, the stock sha256 is the official `13571dac3037`, the model digest is the
official `357c53fb659c` for `qwen2.5:3b`, and the answer-key check on every one is clean.
[VERIFIED: local file docs/FACTS.md]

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

<!-- HUMAN TODO: The three cards above are already pasted from real runs in this environment and
all three passed `uv run fight.py check-card` with exit code 0. Read them once, and keep them if you
agree with the numbers. If you rerun a fight before submitting, replace the card with the new one
and paste its check-card output here.
Numbers to copy, and where each one lives (all inside the run directory the fight printed as
`saved run: runs/<timestamp>`; the project-root copy is only the last run):
- The card itself: `evidence/fight-card-seed-12345-2stage.md` for seed 12345,
  `evidence/fight-card-seed-67890-2stage.md` for seed 67890 and
  `evidence/fight-card-seed-31337-2stage-insurance.md` for seed 31337. The same cards are in the
  public repo, so a judge can check them without this working copy.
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

Every draft below is written with the numbers that this machine actually produced. Each one is
marked `HUMAN CONFIRM`: read it, say it in your own words, and delete the comment above it. The
short version comes first, the longer one after it, and the numbers are identical in both, so
pick whichever fits your voice. [VERIFIED: local file docs/AUDIT.md] [VERIFIED: local file
evidence/README.md]

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

<!-- HUMAN CONFIRM: draft answer. Say it in your own words and delete this comment. The error
lines and the durations are quoted from the fight logs in `runs/` and from the container's own log;
the power settings are from `docs/AUDIT.md`. -->

Short version, about 70 words:

> The slow parts were the machine, not the model. Ollama's default 5-minute load timeout is too
> short for a CPU-only load with warm-up, which takes about 10 minutes here, so I raised it to 30
> minutes and kept the model resident. The fight's own read timeout killed one request at 1808.7
> seconds, so it is 3600 now. And the worst problem was invisible: the laptop was on battery, where
> the power plan sleeps after 900 seconds, and twelve requests died with
> `HTTP 502 ... {"detail":"LLM provider error"}` (one with
> `{"detail":"The gateway could not connect to the provider"}`), after 53.5 to 2472.5 seconds each;
> ten of the twelve were stock-team requests.
> On mains power, with the battery timers at zero, three fights in a row ran with zero failed
> requests. A later control run lost two more, with the same symptom and a different cause: the
> gateway could not reach Ollama at all, because Ollama was not running.

Long version, with the steps:

> Five things, in the order they bit.
>
> 1. The first fight never started. Under the 6 GB WSL memory cap the kernel OOM killed
>    `llama-server` while it was loading: `Out of memory: Killed process 71803 (llama-server)`, and
>    the fight stopped at "preflight for model 'qwen2.5:3b' failed: timed out". Fix: `memory=9GB`
>    and `swap=8GB` in `%USERPROFILE%\.wslconfig`, then `wsl --shutdown` from PowerShell.
> 2. Ollama's default model load timeout of 5 minutes is shorter than the about 10 minutes this
>    CPU needs for a load with warm-up, so the chat request answered
>    `{"error":"timed out waiting for llama-server to start - "}`. Fix: `OLLAMA_LOAD_TIMEOUT=30m` and
>    `OLLAMA_KEEP_ALIVE=-1` in the service that starts `ollama serve`, so the 1.9 GB of weights stay
>    resident between fights.
> 3. The referee's own read timeout killed a check request at 1808.7 seconds with
>    `ReadTimeout: timed out`, which left those rows as they were. Fix: `TIMEOUT_SECONDS=3600` in
>    `.env`. Our own successful requests ran up to 2189 seconds, so 3600 is the floor.
> 4. `docker compose up -d --force-recreate` needs about two minutes before the gateway answers,
>    and the referee's own wait is 60 seconds, so a fight started too early died with "Otari at
>    http://localhost:8000 did not answer within 60s". Fix: wait for
>    `http://localhost:8000/api/v1/health` to answer 200 first.
> 5. The one that cost me two scored cards was the laptop itself. The AC power indices were already
>    zero, but the battery ones were not: sleep after 900 seconds, hibernate after 10800 seconds and
>    sleep on lid close, and the machine was discharging, not on mains
>    (`Get-CimInstance Win32_Battery` reported `BatteryStatus: 1`). When the host sleeps, the
>    gateway loses the provider connection, and the requests come back as
>    `HTTP 502 from Otari for 'ollama:qwen2.5:3b': {"detail":"LLM provider error"}`, once as
>    `{"detail":"The gateway could not connect to the provider"}`, after 53.5 to 2472.5 seconds
>    each. Twelve requests died that way across three fights: ten of them stock-team requests with 10
>    rows per batch and two of mine. That is where the stock team's lost rows came from. Fix: `powercfg /change standby-timeout-dc 0`,
>    `powercfg /change hibernate-timeout-dc 0`,
>    `powercfg /setdcvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0`,
>    `powercfg /setactive SCHEME_CURRENT`, and the charger plugged in for the whole fight. After
>    that, three consecutive 50-row fights ran with zero failed requests on either side.
>
>    The same 502 turned up once more later, with a different cause. A control fight on 2026-12-01
>    lost two requests: one after 157.96 seconds with `{"detail":"LLM provider error"}` and one after
>    20.10 seconds with `{"detail":"The gateway could not connect to the provider"}`, and the second
>    one is what the gateway says when Ollama is not listening at all. The sleep timers were already
>    at zero on both power plans then, so the sleep explanation does not cover it: the provider was
>    not there. Same symptom, different fault.
>
> Two more things worth knowing: a fight does not survive a WSL restart, because the referee, the
> gateway and Ollama all live inside that virtual machine, and `make` is not installed in WSL, so
> every command here is `uv run fight.py`.

<!-- Numbers behind this answer, all measured:
- Failed requests and their durations: `runs/20261127T174758009242Z/fight-log.jsonl` (1: ours),
  `runs/20261128T052128777857Z/fight-log.jsonl` (2, both on the stock side) and
  `runs/20261128T155020358454Z/fight-log.jsonl` (9: 8 stock, 1 ours). Twelve in all, ten of them
  stock-team requests. The error text is quoted verbatim from those lines.
- The two later failures with the other cause: `runs/20261201T050704889458Z/fight-log.jsonl`, both
  on the second side of the control fight, 157.96 and 20.10 seconds.
- The referee's own timeout: `runs/20261127T174758009242Z/fight-log.jsonl`, 1808.7 seconds.
- The OOM kill, the Ollama load timeout, the container wait and the power settings:
  `docs/AUDIT.md`, sections "Environment bring-up" and "The organizer gate".
- The three fights with zero failed requests: `evidence/README.md`. -->

**What did you look for in Otari (dashboard, logs, config) and not find?**

<!-- HUMAN CONFIRM: draft answer. Say it in your own words and delete this comment. -->

Short version, about 60 words:

> I could not find a per-request timeout for the Ollama provider, and that was the one thing that
> would have saved two fights. The gateway gave up on requests of 298.4 to 2472.5 seconds and
> answered 502, while Ollama's own log showed the same request still generating 60 seconds after
> the gateway had let go of it. The gateway config is outside the fence, so there was nothing to
> change from inside the team.

Long version:

> What the gateway does give you is good. The per-key usage log is the card's "Otari usage"
> table: requests, errors, prompt tokens, completion tokens, average latency and cost, per team
> key. The provider column in "Where the work went" comes from the response headers, so every
> request shows whether it was served by the local Ollama; a failed request has no header and shows
> up as "unknown", which is how I could tell that the failures were the stock team's long batches
> and not mine. The dashboard at `http://localhost:8000` shows the same per-key numbers live, and
> `docker compose logs otari` has the lines the card's numbers come from.
>
> What I could not find was a timeout knob for the Ollama provider. The gateway's provider call
> gave up on its own: `Provider call failed for ollama:qwen2.5:3b: Server disconnected without
> sending a response. (TimeoutError)`, then `POST /api/v1/chat/completions 502 Bad Gateway`, while
> Ollama's log showed `[GIN] 500 | 19m40s | POST /api/chat` followed by `srv stop: cancel task`,
> that is, the generation was still running when the client hung up. The failures happened after
> 53.5 seconds and after 2472.5 seconds, so it is not one fixed timeout either. The provider
> timeout lives in `otari.yml`, and `otari.yml` and `docker-compose.yml` are outside the fence for
> this entry, so from inside the team the only lever was to make the requests shorter.
>
> Two smaller things that cost me time. The container's built-in health check reports `unhealthy`
> while the gateway is serving fine, because the image probes `/api/v1/health` and the gateway does
> not serve that path, so `docker inspect` is misleading and the real check is
> `http://localhost:8000/api/v1/health`. And the card's Machine line says "Otari unknown" when
> `docker compose logs` takes longer than the referee's own 10 second limit on a loaded machine,
> even though the container log does contain "Otari v0.54.0 is running at http://localhost:8000".

<!-- Numbers behind this answer:
- Gateway usage per team key, providers per stage, cost: the "Otari usage" and "Where the work
  went" tables of every card in section 1.
- The gateway's own error lines and the Ollama log lines: `docs/AUDIT.md`, sections
  "Environment bring-up, part two" and "The scored run, and what the machine did to it".
- The provider column showing `unknown` for failed requests: the "Where the work went" table of
  the card in `runs/20261128T155020358454Z`. -->

**Would you put Otari in front of your own local models after this? Why or why not?**

<!-- HUMAN CONFIRM: draft answer. Say it in your own words and delete this comment. -->

Short version, about 50 words:

> Yes for the audit trail, no for the control. The gateway cost nothing, the cost row reads $0.00
> for both teams on every card, and every request was served by the local Ollama behind it. What it
> did not give me was a way to configure the provider timeout, which is exactly the knob that would
> have saved those earlier cards.

Long version:

> Yes, for the part I did not expect to value: the paper trail. Every request carries the provider
> name in the response headers, the gateway logs usage per team key, and the fight card is built
> from those logs, so "100% of requests served locally" is evidence rather than a promise. On top
> of that, the cost is $0.00 for the whole fight for both teams, and the model roster is switched
> on for you: "Otari discovered qwen2.5:3b on ollama; switched on qwen2.5:3b at $0".
>
> But I would not put it in front of anything where I need to own the request lifecycle. The
> average gateway latency on my three cards, 267790 ms, 454966 ms and 458458 ms, is the model call itself: a
> 3B model on this CPU takes minutes per request, and the gateway is not the bottleneck. The
> bottleneck is the one setting I could not reach. The provider timeout is not configurable from
> the gateway config I was allowed to touch, so a slow machine plus a long batch plus a stock team
> that sends 10 rows per request is enough to turn a five-hour fight into a failed card. My rule
> after this: put Otari in front of local models when you want one key, one dashboard and one
> provider header, and keep the model server directly in front of you when you need to control
> timeouts, batching or which weights are resident.

<!-- Numbers behind this answer:
- Cost $0.00 for both teams: the "Otari usage" table, `Cost` row, on every card in section 1.
- Average gateway latency 267790 ms, 454966 ms and 458458 ms: the same table, `Avg gateway latency (ms)` row.
- Requests served locally 100%: the "Stock vs your team" table, `Requests served locally` row.
- The roster line: `docs/AUDIT.md`, "Otari came up and found the model". -->

## 4. Video

Link to your screen recording, up to 3 minutes, with your voice: the fight card, the two
per-column tables, the ablation, and the friction log.

**Video:** https://youtu.be/lYwxbG8yCKU — "Mozilla Otari fight night Demo-Video" (channel
`@VINCENTDEV01`), a screen recording with my own voice: the fight card, the two per-column repair
tables, the `check`-stage ablation, `check-card` printing PASS, and the friction log, shot by shot
from `docs/DEMO.md` on the machine that produced the cards above. [VERIFIED: local file
docs/DEMO.md]

<!-- HUMAN TODO: the uploaded cut is 4:38 long and the rule is "up to 3 minutes", so trim it to
3:00 or less, upload that version, and replace the URL above, the one in `README.md` and the one
in the DoraHacks form with the new one. YouTube cannot shorten a video after the upload, so this
needs a new upload and a new URL. To get the existing cut from 4:38 to 3:00: drop the opening
shot, drop the `team.yml` shot, halve the friction-log narration, keep the close to about ten
seconds, and cut the pauses between shots. Do not cut shot 3, 4, 5 or 7: they carry the card, the
per-column tables, the ablation and the friction log, which is what the "Show and tell" criterion
asks the video to show. -->

## 5. Requirement checklist

The README's "Submit" section lists three things. Here is each one, what satisfies it, and what
is still the human's to do. [VERIFIED: local file README.md]

| Requirement | Satisfied by | Status |
|---|---|---|
| A link to your public GitHub repo, made from this template, with your `team.yml`, every prompt it uses, and `SUBMISSION.md` filled in | `https://github.com/vincentofweb3/otari-fight-night-vincent` at `main`. `team.yml` there hashes to `00d1b212c177`, the team sha256 printed on every submitted card, and the two prompts it references are in the repo | Done. Paste the link in the DoraHacks form |
| A link to the video, up to 3 minutes, a screen recording with your voice, no AI-generated video | `https://youtu.be/lYwxbG8yCKU`, a screen recording of this machine with my own voice, shot by shot from `docs/DEMO.md` | **HUMAN TODO**: the uploaded cut is 4:38 long and the rule is "up to 3 minutes", so trim it, upload the 3-minute version, and put its URL in section 4 above, in `README.md` and in the form |
| An email address to reach you if you win, in the DoraHacks form and not in the repo | the form | **HUMAN TODO**: put it in the form only. Do not write it in this repository |

No card file has to be uploaded. The two submitted cards, their JSON, and the request log of each
fight are in the repository at `evidence/`, and `evidence/README.md` says how to verify them with
`uv run fight.py check-card evidence/fight-card-seed-12345-2stage.json` and the same command for
the other two, which exits 0 for all three. [VERIFIED: local file evidence/README.md]

The eligibility conditions the event page lists, and where each one is checked:

| Condition | Where it is visible | Status |
|---|---|---|
| Every request served locally | `Requests served locally` = 100% on every submitted card | Met |
| Plain public Ollama tags, no `-cloud` tags, no retagged weights | `Model digests from Ollama: qwen2.5:3b 357c53fb659c` on every card | Met |
| A team that fits in 16 GB | one 3B model, 1.93 GB of weights loaded, the stock team's own set | Met |
| Scored settings `PRESET=medium` and `ROWS=50` | the headline line and the "Reproduce" section of every card | Met |
| The official stock sha256 `13571dac3037` | the "Reproduce" section of every card | Met |
| A clean answer-key check | "Answer-key check: no dataset ids or golden rows found in prompts" on every card | Met |
| The referee untouched, the card reproducible | `Referee code sha256 f8ffb651e804`, and `check-card` exits 0 on every card | Met |


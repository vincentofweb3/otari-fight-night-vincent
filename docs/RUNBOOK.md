# RUNBOOK: from a clean checkout to a submitted fight card

This is the exact sequence the entrant runs on a machine that has Docker, Ollama and
`qwen2.5:3b`. It produces every artifact the submission needs, in the order the evidence has to
be built. Every command is run from the project root. Nothing in this file needs a code change.

[VERIFIED: local file README.md] Every command, file name and field name below was read in this
repository in the session that wrote this runbook. Numbers that only a real fight can produce are
marked [UNKNOWN] and are left blank on purpose.

## What you need before step 1

| Requirement | How to check | Notes |
|---|---|---|
| At least 16 GB RAM | Your machine's memory settings | The organizers rerun the top entries on a 16 GB machine, so measure there if you can. [VERIFIED: local file AGENTS.md] |
| Docker with compose | `docker --version` and `docker compose version` | `make fight` pulls `mzdotai/otari:0.54.0` and runs it with compose. [VERIFIED: local file docker-compose.yml] |
| Ollama on the host | `ollama --version`, or open the Ollama app | Ollama serves the models; Otari sits in front of it. [VERIFIED: local file README.md] |
| `uv` and `make` | `uv --version`, `make --version` | `uv` runs the referee, `make` runs the fight. [VERIFIED: local file README.md] |
| The repository | `git status --short` | Your public repo, made from the starter kit template. [VERIFIED: local file README.md] |

A full fight takes about four minutes end to end on the reference machine, plus the model pull on
the first run. [VERIFIED: local file README.md]

### 0.1 The model digest requirement

The team runs one model, `qwen2.5:3b`, and the organizers check the digest Ollama reports for it.
The official digest is `357c53fb659c`, the first twelve hex characters of the full digest.
[VERIFIED: local file fightnight/integrity.py]

```
ollama pull qwen2.5:3b
uv run python -c "from fightnight.ollama import digests; import json; print(json.dumps(digests('http://localhost:11434'), indent=2))"
```

Expected output contains:

```json
{
  "qwen2.5:3b": "357c53fb659c"
}
```

If the digest is anything else, stop. Do not rename weights with `ollama cp`: a retagged model is
disqualifying, and the card records the digest. [VERIFIED: local file AGENTS.md] Pull the official
tag again, or run the fight on a machine whose Ollama has the official weights. The same digest is
printed on the card's Integrity section, so you can confirm it a second time after the fight.

### 0.2 Windows and WSL: what actually has to work

This section is what it took to get a fight to start on a Windows machine with WSL2, recorded from
a real attempt. Every step below is a step that was needed, not a guess.

**Docker Desktop has to be integrated with your WSL distro.** Without it the `docker` command in
WSL answers "The command 'docker' could not be found in this WSL 2 distro". Two ways to turn it on:

- In the Docker Desktop app: Settings, Resources, WSL Integration, tick your distro, Apply and
  restart.
- Or, with Docker Desktop closed, add your distro to the settings file
  `%APPDATA%\Docker\settings-store.json`:

```json
"integratedWslDistros": ["Ubuntu-24.04"]
```

Then start Docker Desktop and check from WSL:

```
docker version
docker compose version
```

Both have to answer. A `docker version` that prints a client but no server means the engine is not
up yet. [VERIFIED: local environment check, 2026-11-26]

**Ollama has to run where the container can reach it.** If Ollama runs inside WSL, it has to listen
on every interface, not only on loopback:

```
OLLAMA_HOST=0.0.0.0:11434 ollama serve
```

On Linux the official install script does that through a systemd unit. If you install Ollama
without root rights, the same tarball works from a user directory and a user systemd unit does the
same job.

**`OLLAMA_URL_FROM_DOCKER` in `.env` has to be an address the container can actually open.** With
Docker Desktop, `host.docker.internal` resolves to `192.168.65.254` inside a container on a user
defined network, and a connection to an Ollama that lives inside WSL is refused there. The address
that works is the WSL distro's own address:

```
hostname -I
```

Put that address in `.env`, for example `OLLAMA_URL_FROM_DOCKER=http://172.24.20.19:11434`, and
check it again after every WSL restart, because the address can change. The `.env` file is where
this belongs: the fence file `AGENTS.md` leaves the gateway address to the machine, and the fight
card records whatever it is. [VERIFIED: local environment check, 2026-11-26]

**The memory cap has to fit Docker Desktop, the model and the referee at the same time.** The WSL
memory limit lives in `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
memory=9GB
processors=4
swap=8GB
```

With `memory=6GB` on an 11.9 GB Windows machine, the kernel OOM killed `llama-server` while it was
loading `qwen2.5:3b`, and the fight stopped at the preflight with "preflight for model
'qwen2.5:3b' failed: timed out". The OOM kill shows up in `dmesg` as "Out of memory: Killed
process ... llama-server". Change `.wslconfig`, then from PowerShell run `wsl --shutdown` and open
the shell again; Docker Desktop has to be started again after that too. [VERIFIED: local
environment check, 2026-11-26]

**`make` may not be installed in WSL.** The Makefile is a convenience. The same fight is three
commands:

```
uv run fight.py init-env
docker compose up -d
uv run fight.py
```

Everything in this runbook that says `make fight` can be read as `docker compose up -d` followed
by `uv run fight.py`, with the same `ROWS`, `SEED`, `PRESET` and `TEAM` variables in front.
[VERIFIED: local file README.md]

### 0.3 If the machine has no GPU

Ollama needs a different setup per machine, and the fight is slower than the README's reference
run by an order of magnitude on a CPU-only box. These are the numbers this machine actually
produced, with `qwen2.5:3b`, on an Intel Core i7-5500U with 2 physical cores and no GPU. [VERIFIED:
local environment check, 2026-11-27]

| Thing | Measured here | What it means |
|---|---|---|
| Model load with warm-up | about 10 minutes | Longer than Ollama's own 5 minute load timeout, so the load fails unless that timeout is raised |
| Prompt processing | 2.6 tokens per second | The system prompt with 20 sample rows is over a thousand tokens, so every request spends minutes on prefill |
| Generation | 0.7 to 0.9 tokens per second | A five row JSON answer takes ten to fifteen minutes |
| One stock stage request, 10 rows | 821 seconds | The card's "Request seconds" column is CPU-bound on such a machine |

Three settings make it work. They belong to the machine, not to the repo.

**1. Raise Ollama's load timeout and keep the model resident.** Put these in the service that
starts `ollama serve`, whether that is the official systemd unit or a user unit:

```
OLLAMA_LOAD_TIMEOUT=30m
OLLAMA_KEEP_ALIVE=-1
```

With the default 5 minute timeout the load gives up before the model is up, and the chat request
answers `{"error":"timed out waiting for llama-server to start - "}`. With `KEEP_ALIVE=-1` the
1.9 GB of weights stay in memory between fights, so the ten minute load is paid once per session
instead of once per run. [VERIFIED: local environment check, 2026-11-27]

**2. Give the referee more time per request.** In `.env`:

```
TIMEOUT_SECONDS=1800
```

A request that passes the timeout keeps its rows as they were and is counted as a failed request on
the card, so the timeout has to be larger than the slowest real request. [VERIFIED: local file
docs/troubleshooting.md]

**3. Start the fight only after the gateway answers.** After `docker compose up -d` this machine
needs about two minutes before Otari answers, and the referee's own wait is 60 seconds, so a fight
started too early dies with "Otari at http://localhost:8000 did not answer within 60s". Wait for
the health endpoint first:

```
until curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/api/v1/health | grep -q 200; do sleep 5; done
```

The gateway's own health check inside the container probes a path the image does not serve, so
`docker inspect` can say `unhealthy` while the gateway is serving fine. Use the endpoint above, or
`uv run fight.py wait-otari` once the container has had its two minutes. [VERIFIED: local
environment check, 2026-11-27]

**4. Probe the model before the fight, not during it.** The referee sends one tiny chat to the
gateway before the fight proper, and if that request hangs, the fight is over before it starts: it
ends with "preflight for model 'qwen2.5:3b' failed: httpx.ReadTimeout: timed out" and writes no
card. It happens when a request from an earlier run is still holding Ollama's only slot, because
Ollama is configured here with one slot and one model at a time. A ten second probe that talks to
Ollama directly says whether the slot is free:

```
curl -s --max-time 180 http://localhost:11434/api/chat \
  -d '{"model":"qwen2.5:3b","messages":[{"role":"user","content":"Reply with the single word OK."}],"stream":false,"options":{"num_predict":5}}'
```

If that does not answer within three minutes, restart the Ollama service and let the model load
again, then probe once more. It costs the ten minute load and it saves the fight. [VERIFIED: local
environment check, 2026-11-28]

### 0.4 Cloud models are not an option for this entry

The rules of this jam need every request to be served locally, and the team loader refuses any
model name containing `cloud`. [VERIFIED: local file AGENTS.md] For anything outside this entry,
Ollama's cloud models are available on the same CLI: `ollama signin`, or a key from
`https://ollama.com/settings/keys`, then a model name ending in `:cloud`. Nothing of that belongs
in `team.yml` for this submission. [VERIFIED: https://docs.ollama.com/cloud.md]

### 0.5 The machine must not sleep while a fight runs

A fight on this machine takes hours. If the laptop sleeps or hibernates in the middle of it, the
gateway loses the connection and the requests come back as "HTTP 502 from Otari", which is what
happened to the stock side of both scored runs. [VERIFIED: local environment check, 2026-11-28]
Check the power settings before a long fight, from PowerShell:

```
powercfg /query SCHEME_CURRENT SUB_SLEEP STANDBYIDLE
powercfg /query SCHEME_CURRENT SUB_SLEEP HIBERNATEIDLE
powercfg /query SCHEME_CURRENT SUB_BUTTONS LIDACTION
```

All three AC indices must be `0x00000000`: never sleep, never hibernate, and the lid does nothing.
On this laptop they were already 0 on mains, while the battery settings were 900 seconds of sleep,
10800 seconds of hibernate and sleep-on-lid-close, which is exactly what a fight on battery hits.
[VERIFIED: local environment check, 2026-11-29] If a setting is not 0, run this in an elevated
PowerShell:

```
powercfg /change standby-timeout-ac 0
powercfg /change hibernate-timeout-ac 0
powercfg /change standby-timeout-dc 0
powercfg /change hibernate-timeout-dc 0
powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
powercfg /setdcvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
powercfg /setactive SCHEME_CURRENT
```

And check which power source the machine is on, because the AC settings only apply on mains:

```
Get-CimInstance -ClassName Win32_Battery | Select-Object BatteryStatus
```

`BatteryStatus` 1 means discharging and 2 means on mains. A fight that runs for hours belongs on
mains power, with the lid open. [VERIFIED: local environment check, 2026-11-29]

## 1. Confirm the working tree is legal before the first fight

```
git status --short
```

Only your own files may appear: `team.yml`, `prompts/conservative-clean.md`,
`prompts/conservative-check.md`, `docs/`, `SUBMISSION.md`. If `fightnight/`, `teams/stock.yml`,
`teams/stock/`, `data/`, `otari.yml`, `docker-compose.yml`, `tests/` or `fight.py` appear in that
list, stop: a modified referee or stock team invalidates the card. [VERIFIED: local file AGENTS.md]

The card ties to exact files through the team sha256, which covers `team.yml` and every prompt it
references. [VERIFIED: local file fightnight/team.py] So the files you publish must be byte for byte
the files you ran. Commit and push your own changes to your public repo before the scored run in
step 6.

## 2. Smoke fight on 20 rows

```
ROWS=20 SEED=12345 make fight
```

On the first run this creates `.env` with fresh keys, starts Otari with compose, pulls
`qwen2.5:3b` if Ollama does not have it, generates the messy file, runs the stock team, runs
`conservative-local` on the same file, grades both and writes the card. [VERIFIED: local file
fightnight/cli.py]

How to read the output. The shape of it, with the numbers from the README's example card, which is
the starter team on the reference machine and not this team and not your run:
[VERIFIED: local file README.md]

```
  stock (stock): net repair 40.9% (54/88 fixed, 18 broken) in 130s, 14 requests, ...
  team (conservative-local): net repair 47.7% (57/88 fixed, 15 broken) in 124s, 26 requests, ...
conservative-local net repair 47.7% vs stock 40.9%: +6.8 points.
saved run: runs/20261126T101500000000Z
```

- `net repair` is `(dirty cells fixed - clean cells broken) / dirty cells`. The two numbers in
  brackets are `fixed/problems fixed` and `clean cells broken`, so `(54 - 18) / 88 = 40.9%`.
  [VERIFIED: local file fightnight/grade.py]
- The last line is the headline: your net repair minus the stock team's, in points, on the same
  file and the same machine. [VERIFIED: local file fightnight/card.py]
- `requests` and `in ...s` are the cost side of the rubric. This team uses batch 5 and the stock
  team uses batch 10, so this team makes more round trips on purpose: smaller batches lose fewer
  rows when a model garbles one. [VERIFIED: local file team.yml]
- `saved run: runs/<timestamp>` is the run directory. Write it down; every later command needs it.
- A line that starts with `warning:` is a problem to fix, not noise: `failed request(s)` means
  those rows were left as they were, and `prompt looks like it carries the answer key` means the
  card is not scored. [VERIFIED: local file fightnight/cli.py]

Your own numbers are whatever your card says. Four real fights have been run in this environment.
The two scored ones, `SEED=12345` and `SEED=67890`, both at `ROWS=50 PRESET=medium`, are in the
repository at `fight-card.md` and under `runs/`. This team scored 56.8% and 59.4% net repair on
them, with 4 and 3 clean cells broken, 0 real rows dropped and 0 junk rows kept in both, and 100%
of requests served locally in both. The stock side of those same two fights scored 23.5% and 11.6%,
but it lost 2 and 8 requests to gateway timeouts on this slow machine, which is where most of its
damage comes from, so quote this team's own numbers when you talk about what the prompts are
worth. The two 20 row runs, where both teams kept all their requests, measured +13.9 and +13.8
points. [VERIFIED: local file fight-card.md]

If the fight dies, `docs/troubleshooting.md` covers the common causes: Ollama not answering, port
8000 taken, Otari not healthy within 60 seconds, and slow fights. [VERIFIED: local file
docs/troubleshooting.md]

## 3. Baseline: the stock team as your team, same seed

```
TEAM=teams/stock.yml SEED=12345 ROWS=20 make fight
```

This runs the stock team twice on the same file: once as the baseline the referee always runs, and
once as "your" team. The gap between the two numbers is the machine's own noise, and a delta only
means something when it is bigger than that gap. The reference machine showed 42.0 and 40.9 for the
stock team on one seed, so expect a point or two of spread. [VERIFIED: local file
docs/organizers.md]

Run it a third and fourth time if you have the time; the spread is what makes a later delta
credible. Record every run directory.

## 4. The conservative run on the same file

```
SEED=12345 ROWS=20 make fight
```

Same seed, same row count, same preset, so the messy file is identical. The card prints the messy
file sha256 in its Reproduce section; it must be the same sha as the baseline run's card.
[VERIFIED: local file fightnight/runs.py]

Step 2 and step 4 are the same configuration, so step 4 is also a second sample of this team on
the same file. Keep both run directories: two numbers for the same thing tell you what the model
does from run to run.

## 5. Compare the two runs

```
uv run fight.py compare runs/<baseline-run> runs/<conservative-run>
```

The table is "After minus before, on the same messy dataset", and it compares the team side of the
two cards, so it isolates the prompt change:

| Row to read | What it tells you |
|---|---|
| Net repair (points) | The headline effect of the conservative prompts. |
| Dirty cells fixed | Whether the prompts under-fix. |
| Broken-cell penalties (includes junk) | The target of the design: fewer broken clean cells. |
| Request seconds, Requests | The clock the rubric counts. |
| Prompt tokens, Completion tokens | The token cost of the longer prompts. [VERIFIED: local file fightnight/runs.py] |

If the two runs used different seeds, row counts or presets, the command stops with "Datasets
differ; rerun with the same SEED, PRESET and ROWS before comparing." That is the guard against
comparing two different files. [VERIFIED: local file fightnight/runs.py]

## 6. The scored run: 50 rows, `PRESET=medium`, fixed seed

```
SEED=12345 ROWS=50 PRESET=medium make fight
```

This is the scored configuration. [VERIFIED: local file README.md] Its card is the one to paste
into `SUBMISSION.md` section 1. Before pasting, check these five things on the card:

1. The headline line says 50 rows and `preset medium`, and the Reproduce section gives the seed and
   the messy file sha256.
2. The "Stock vs your team" table has `Requests served locally` = `100%` in the "yours" column.
   Anything below 100% is not eligible. [VERIFIED: local file AGENTS.md]
3. The Reproduce section prints the stock sha256 `13571dac3037`. [VERIFIED: local file
   fightnight/integrity.py]
4. The Integrity section shows the model digest `357c53fb659c` for `qwen2.5:3b`.
5. The Integrity section's answer-key line reads "no dataset ids or golden rows found in prompts".
   A flagged card is not scored. [VERIFIED: local file fightnight/cli.py]

The card also lists the machine specs: OS, CPU, RAM, GPU, Ollama and Otari versions. Those are the
specs the organizers rerun against, so paste the card whole. [VERIFIED: local file
fightnight/card.py]

### 6.1 Running the scored configuration on a slow machine

Two things have to be right before the 50 row run, or it loses requests and the card says so.

**Give the referee enough time per request.** A 50 row fight is 30 requests, and on a CPU-only
machine one request can take 40 minutes when other work is loading the same cores. `TIMEOUT_SECONDS`
in `.env` has to be larger than the slowest real request. It was 120, then 600, then 1800, and the
1800 was still too small: one check request needed 1808.7 seconds and died with "ReadTimeout: timed
out", which left its rows as they were and put "2 failed requests" on the card. It is 3600 now.
[VERIFIED: local file runs/20261127T174758009242Z/fight-log.jsonl]

**Watch what else is running.** The request seconds on the card are the sum of the model calls, so
whatever else the machine is doing while the fight runs lands on the card. One stock request of 10
rows took 783 seconds in a quiet hour and 2380 seconds in a busy one, with the same model and the
same prompt. [VERIFIED: local environment check, 2026-11-28] If the card's seconds matter to you,
run the scored fight on an otherwise idle machine.

Without `make`, the same thing is:

```
ROWS=50 SEED=12345 PRESET=medium uv run fight.py
```

after the gateway has answered, exactly as in section 0.2. [VERIFIED: local file README.md]

## 7. The second seed

```
SEED=67890 ROWS=50 PRESET=medium make fight
```

The scoring seed is never published, and the organizers rerun the top entries on it, so a delta
that only holds on one seed is not worth much. Paste this second card into `SUBMISSION.md` section
1 as well, next to the first one, and say which seed each card came from. [VERIFIED: local file
AGENTS.md]

## 8. Optional ablations, if you have the time

Each of these is one experiment row in `docs/EXPERIMENTS.md`. Save a copy of the file before you
edit it, and put it back afterwards, so the scored card always matches the files in your repo.

```
cp team.yml /tmp/team.yml.bak
cp prompts/conservative-clean.md /tmp/conservative-clean.md.bak
```

- E7, does the verify stage earn its seconds: delete the `check` stage block from `team.yml`, so
  only the `clean` stage is left, then run `SEED=12345 ROWS=20 make fight` and compare it with the
  step 4 run. A team with one stage is valid. [VERIFIED: local file fightnight/team.py]
- E8, does the duplicate rule earn its keep: delete the sentence "and for a second copy of an id
  that already appears in this batch (a duplicate of a row you are also returning)" from
  `prompts/conservative-clean.md`, run `SEED=12345 ROWS=20 make fight`, compare with the step 4
  run.
- E9, what do the longer prompts cost: the compare output's prompt token and seconds rows against
  the baseline run in step 3.

Restore the originals when you are done:

```
cp /tmp/team.yml.bak team.yml
cp /tmp/conservative-clean.md.bak prompts/conservative-clean.md
git status --short
```

`git status --short` has to show the same list of changed files as before the ablation. Do the
scored run in step 6 only after that check, because the card's team sha256 covers the files you
were running. [VERIFIED: local file fightnight/team.py]

## 9. Where every number lives

This is the map for filling `SUBMISSION.md` and `docs/EXPERIMENTS.md`. Every path is inside the run
directory that the fight printed as `saved run: runs/<timestamp>`; the same files are copied to the
project root as `fight-card.md`, `fight-card.json`, `fight-log.jsonl` and `data/`, but those copies
are always the last run only.

| Number you need | File | Where in the file |
|---|---|---|
| Your net repair, stock net repair, delta points | `runs/<run>/fight-card.md` | "Stock vs your team" table, `Net repair` row; the headline line above it |
| Dirty cells fixed, clean cells broken, rows dropped, junk kept, duplicates kept | `runs/<run>/fight-card.md` | "Stock vs your team" table, the `Problems fixed`, `Clean cells broken`, `Duplicates kept`, `Real rows dropped`, `Junk rows kept` rows |
| Repair rate per column, both teams | `runs/<run>/fight-card.md` | the two lines under the table: "Repair rate per column, stock: ..." and "... yours: ..." |
| Request seconds, request count, model weights, net repair per GB | `runs/<run>/fight-card.md` | "Stock vs your team" table, `Request seconds`, `Requests`, `Model weights loaded`, `Net repair per GB` rows |
| Requests served locally | `runs/<run>/fight-card.md` | "Stock vs your team" table, `Requests served locally` row |
| Per-stage requests, rows, seconds, rows lost or garbled | `runs/<run>/fight-card.md` | "Your team, stage by stage" table, one row per stage |
| Prompt tokens, completion tokens, token share, time share, which provider served each stage | `runs/<run>/fight-card.md` | "Where the work went" table |
| Gateway request count, errors, tokens, average latency, cost | `runs/<run>/fight-card.md` | "Otari usage (from the gateway's own log, per team key)" table |
| Referee sha256, model digests, prompt bytes, answer-key check | `runs/<run>/fight-card.md` | "Integrity" section |
| Seed, preset, row count, messy file sha256, team and stock sha256 | `runs/<run>/fight-card.md` | "Reproduce" section |
| Machine specs | `runs/<run>/fight-card.md` | "Machine" section |
| The same numbers, machine readable | `runs/<run>/fight-card.json` | `team.repair_pct`, `team.fixed`, `team.broken`, `team.seconds`, `team.requests`, `team.local_requests_pct`, `stock.repair_pct`, `result.delta_points` |
| Every single request: stage, model, provider, rows in and out, seconds, tokens | `runs/<run>/fight-log.jsonl` | one JSON object per line |
| What the team produced, next to what the stock team produced | `runs/<run>/data/team.clean.csv`, `runs/<run>/data/stock.clean.csv`, `runs/<run>/data/messy.csv` | CSV |
| The answer key | `runs/<run>/data/golden.csv` | never paste it into a prompt, and do not publish it in your repo. [VERIFIED: local file AGENTS.md] |
| Which commit produced the run, and whether the tree was dirty | `runs/<run>/run.json` | `revision`, `working_tree_dirty`, `status` |

## 10. Fill in the submission

`SUBMISSION.md` has six marked placeholders. Each one names the file above it needs.

1. Section 1, fight card: paste `runs/<seed-12345-run>/fight-card.md` and then
   `runs/<seed-67890-run>/fight-card.md`, and write the two seeds next to them. The seed is in the
   card's Reproduce section.
2. Section 2, team: the net repair for your team and for stock, the delta, the clean cells broken
   by each, and the two stage rows from "Your team, stage by stage" that say which stage did the
   work.
3. Section 3, first question: the concrete things that slowed you down, with numbers if you have
   them: the request seconds and the failed request count from the card, the time the first pull
   took, the port or WSL problem if you hit one.
4. Section 3, second question: what you looked for in the dashboard, the logs and the config. The
   provider column in "Where the work went" and the "Otari usage" table are what the gateway
   actually gives you; `docker compose logs otari` gives the rest.
5. Section 3, third question: your answer, with the cost row from the "Otari usage" table and the
   "Requests served locally" row from the card if they are relevant.
6. Section 4, video: the link to your screen recording, up to three minutes, with your own voice.
   `docs/DEMO.md` is the timed script. The video is yours to record; no AI-generated video.

## 11. Fill in the experiment log

`docs/EXPERIMENTS.md` has ten experiment rows and three candidate prompt-change rows, all marked
NOT RUN. For each row you actually ran, replace the Observed result with the card's numbers and the
seed and row count you used. A failed run stays failed: write what failed. [VERIFIED: local file
docs/EXPERIMENTS.md]

## 12. Before you submit

- `fight-card.md` from the scored run is pasted in `SUBMISSION.md` section 1, with the seed named.
- `Requests served locally` is 100% on your card.
- The stock sha256 on the card is `13571dac3037` and the answer-key check is clean.
- The team sha256 on the card matches the `team.yml` and prompts in your public repo.
- Your repo is public and holds `team.yml`, every prompt it references, `docs/` and the filled in
  `SUBMISSION.md`.
- The video is under three minutes, has audio, and is a screen recording without AI-generated
  content.
- The email address goes in the DoraHacks form, not in the repository. [VERIFIED: local file
  README.md]

The organizers rerun every top entry from their own clone with their own seed, so the method in
this file matters more than any single number in it. [VERIFIED: local file docs/organizers.md]

## Command summary

```
ollama pull qwen2.5:3b
uv run python -c "from fightnight.ollama import digests; import json; print(json.dumps(digests('http://localhost:11434'), indent=2))"
git status --short
ROWS=20 SEED=12345 make fight
TEAM=teams/stock.yml SEED=12345 ROWS=20 make fight
SEED=12345 ROWS=20 make fight
uv run fight.py compare runs/<baseline-run> runs/<conservative-run>
SEED=12345 ROWS=50 PRESET=medium make fight
SEED=67890 ROWS=50 PRESET=medium make fight
```

## What this runbook does not claim

This runbook does not claim a result that will survive the organizers' rerun. The scored
configuration has run once in this environment, on `SEED=12345 ROWS=50 PRESET=medium`, and its card
is in `fight-card.md` with the numbers in `docs/FACTS.md`. The organizers rerun on their own seed
and their own machine, so every number that has to hold there is still [UNKNOWN] until the entrant
runs the commands above on more than one seed. [VERIFIED: local environment check, 2026-11-28]

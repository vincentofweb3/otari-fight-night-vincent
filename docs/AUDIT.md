# AUDIT: what changed against the stock baseline

## Files created

| File | What it is |
|---|---|
| `prompts/conservative-clean.md` | Minimal-repair prompt for the `clean` map stage |
| `prompts/conservative-check.md` | Minimal-repair prompt for the `check` verify stage |
| `team-ablation.yml` | The E7 ablation: `team.yml` with the check stage removed, so the clean stage only, same clean prompt, same model, same batch 5. Run with `TEAM=team-ablation.yml`. `team.yml` was not touched for it |
| `docs/SPEC.md` | Goal, pipeline, stage behavior, invariants, net repair effect, out of scope, risks |
| `docs/RUBRIC.md` | The scoring weights and what this project targets under each |
| `docs/RUNBOOK.md` | The exact command sequence for the human, from prerequisites to the pasted submission, with the file and row for every number |
| `docs/EXPERIMENTS.md` | Numbered experiment log with the measured result in every row that has run |
| `docs/DEMO.md` | The 3-minute demo script |
| `docs/AUDIT.md` | This file |
| `docs/FACTS.md` | Every external factual claim, tagged verified, assumption or unknown |

## Files modified

| File | Change |
|---|---|
| `team.yml` | Team renamed to `conservative-local`, both stages point at the new prompt files, the comment block below the name now describes this team instead of the starter. Unchanged during the finalization round: the E7 ablation was run as `team-ablation.yml`, so the team sha256 on the three submitted cards, `00d1b212c177`, is still the sha256 of the files in this repo |
| `SUBMISSION.md` | Prose kept, one clearly marked `<!-- HUMAN TODO: ... -->` placeholder for every question the entrant has to answer, and every placeholder names the number to copy and the file and row it lives in. Section 1 now carries the three cards that passed the organizer's gate, `runs/20261130T092759050899Z` for seed 12345, `runs/20261130T003012303091Z` for seed 67890 and `runs/20261130T205759799492Z` for seed 31337, leads with the apples-to-apples comparison and the absolute per-column repair percentages, and says plainly that the two earlier cards fail `check-card` and are not the ones being submitted. The three feedback answers are drafted from the measured numbers and marked `<!-- HUMAN CONFIRM: ... -->` for the entrant to say in their own words. Section 4 carries the uploaded video link, with a marked note that the cut is 4:38 and the rule is 3:00 |
| `README.md` | A `This entry` section after the intro: the video link, the repo link, the three-seed result table with the +5.7 to +25.9 range, the two-stage team and the `check-card` command a judge can run. The `Submit` section ends with this entry's repo and video links |
| `docs/AUDIT.md` | This file: the verification section now carries the commands and their real output from this session, including the Docker probe, the power preflight, the three finalization fights and the `check-card` exit code for each card |
| `docs/EXPERIMENTS.md` | The numbered experiment log, with the measured result in every row that has run, plus the prompt changes that were considered and not applied, each with the hypothesis and the command that would measure it, and the R rows for the three finalization fights |
| `docs/FACTS.md` | Every external factual claim, tagged verified, assumption or unknown, with the power preflight, the E7 comparison and the three submitted cards added |
| `docs/RUNBOOK.md` | Section 0.5 added: the power settings a long fight needs, the `powercfg` commands, the battery check and the exact commands for an elevated PowerShell |

## Files left untouched on purpose

`prompts/clean.md` and `prompts/check.md` are the stock prompts and are the baseline reference for
the experiments, so they stay exactly as they were. `teams/stock.yml`, `teams/stock/`,
`fightnight/`, `data/`, `otari.yml`, `docker-compose.yml`, `tests/` and `fight.py` were not touched.
The `docs/` directory already held `organizers.md`, `troubleshooting.md`, `wiring.md` and
`superpowers/`; those stock documents were kept, because deleting them is outside the fence and the
top level README links to them. The seven files listed above are the files added under `docs/`.

## One decision that goes beyond the brief, stated plainly

The brief asked the prompts to drop rows only when the id is empty. Both new prompts also allow a
`"drop": true` on a second copy of an id that already appears in the same batch, which is the rule
the stock prompt in `prompts/clean.md` uses.

Reason: `fightnight/grade.py` compares one copy per id and skips the whole row when the output
still holds a duplicated id, so a kept duplicate scores none of that row's repairs, and
`AGENTS.md` says in as many words that keeping junk and duplicates costs. Dropping the redundant
copy cannot break a clean cell: the other copy holds the same cells, or the same cells with a typo
in the vendor. The cost of getting it wrong is a missed repair, never a negative.

What the measurement added: the rule as written can only fire inside one batch, and in the scored
file every pair of duplicate copies sits in two different batches, so it never fires. The referee
is more generous than the prompt, though: `fightnight/pipeline.py` honors a drop for any row whose
id really does appear twice in the file, and refuses a drop of a unique row with no penalty to the
score, so the stock team's luckier drops were worth 4 of the 5 duplicates. This team kept 4
duplicates, which hid about 8 dirty cells, roughly 10 points of net repair. The sentence stays,
because the stock baseline keeps it and the comparison stays fair, but it is not worth anything on
its own in a batched run. [VERIFIED: local file fightnight/pipeline.py]

## Fence compliance, file by file

| Path | Allowed to edit | Status |
|---|---|---|
| `team.yml` | Yes | Modified. Same two stages, same model `qwen2.5:3b`, same batch 5, same stage names `clean` and `check`. Only the team name and the two prompt paths changed, plus the comment block. No hosted model, no model name containing `cloud`, no vote, no new stage type |
| `prompts/conservative-clean.md` | Yes | Created. Markdown, outside `data/`, no golden row, no dataset id, no amount next to a vendor and a category on the same line. The note rule was rewritten after the first card showed the note column at 0.0% repair, and the referee's leak scan was run again on the edited file over 502 datasets with no finding |
| `prompts/conservative-check.md` | Yes | Created. Same checks as above, same note rule rewrite |
| `prompts/clean.md` | Yes, but not needed | Untouched, kept as the baseline reference |
| `prompts/check.md` | Yes, but not needed | Untouched, kept as the baseline reference |
| `team-ablation.yml` | Yes, a new top-level file | Created for experiment E7. One stage, the same clean prompt, the same model, the same batch 5. It loaded in the referee's own loader with sha256 `7889388ad4ce`, and the referee's prompt leak scan found nothing in it on seeds 12345 and 67890 or on a sweep of seeds 1 to 500 |
| `docs/SPEC.md` | New `.md` outside `data/` | Created |
| `docs/RUBRIC.md` | New `.md` outside `data/` | Created |
| `docs/RUNBOOK.md` | New `.md` outside `data/` | Created. The human-facing command sequence, with the RAM and digest requirements, the file and row for every number, and the paste map for the six submission placeholders. Section 0.5 on the power settings was added in the finalization round. No number from a fight appears in it |
| `docs/EXPERIMENTS.md` | New `.md` outside `data/` | Created |
| `docs/DEMO.md` | New `.md` outside `data/` | Created |
| `docs/AUDIT.md` | New `.md` outside `data/` | Created |
| `docs/FACTS.md` | New `.md` outside `data/` | Created |
| `SUBMISSION.md` | Yes | Modified. Section 1 now carries the two cards that passed `check-card` with exit code 0, `runs/20261130T092759050899Z` and `runs/20261130T003012303091Z`, with the apples-to-apples table, the absolute per-column repair percentages and the note that the two older cards fail the gate. The stock sha256 `13571dac3037` is unchanged, "Requests served locally" and 100% are unchanged, every other stock technical value is unchanged. Only the answer slots got placeholders, and each placeholder now names the number to copy and the file and row it lives in |
| `.env` | Yes | Machine configuration only. `TIMEOUT_SECONDS` is 3600 and `PRESET` is `medium`; `OLLAMA_URL_FROM_DOCKER` is repointed at this WSL address after every restart. No key was printed, read out or copied anywhere |
| `fightnight/` | No | Untouched, including the referee, the grader and the card builder |
| `teams/stock.yml`, `teams/stock/` | No | Untouched |
| `data/` | No | Untouched and not read. No golden row and no dataset id went into any prompt |
| `otari.yml` | No | Untouched |
| `docker-compose.yml` | No | Untouched |
| `tests/` | No | Untouched |
| `fight.py` | No | Untouched |
| Git history | No commits, no adds, no history changes by this agent | Read-only git commands only: `git status --short`, `git diff --stat`, `git log --oneline`, `git branch -vv`, `git remote -v`. HEAD is `1cf07e3`, the commit that holds this team and its documentation, and it is on `origin/main` |

## Verification run in this environment: commands and real output

Everything below was run in this environment on 2026-11-26 from the project root. The commands are
shown with their real output. Nothing is paraphrased.

### 1. Docker and Ollama: not available, plainly

```
$ command -v docker
/mnt/c/Program Files/Docker/Docker/resources/bin/docker

$ docker --version
The command 'docker' could not be found in this WSL 2 distro.
We recommend to activate the WSL integration in Docker Desktop settings.

For details about using Docker Desktop with WSL 2, visit:

https://docs.docker.com/go/wsl2/

exit=1

$ command -v ollama
ollama: not on PATH

$ uv --version
uv 0.13.7 (x86_64-unknown-linux-gnu)

$ python3 --version
Python 3.12.3
```

Docker Desktop is installed as a Windows binary but its WSL integration is off, and Ollama is not
installed here. So `make fight`, `make up`, `uv run fight.py compare` and every model call could
not be run in this environment. `docs/RUNBOOK.md` is the human's replacement for that, step by step.

### 2. The team file loads in the referee's own loader

The script reads the team with `fightnight.team.load_team`, the same function the referee uses
before every fight. It was kept outside the repository, in `/tmp/opencode/verify_team.py`, so the
repo stays clean.

```
$ PYTHONPATH=. uv run python /tmp/opencode/verify_team.py
team.yml: name='conservative-local' sha256=66d443257d3d
team.yml: models=['qwen2.5:3b']
team.yml: stage='clean' type=map model=qwen2.5:3b batch=5 retry=0 prompt=conservative-clean.md prompt_outside_data=True
team.yml: stage='check' type=verify model=qwen2.5:3b batch=5 retry=0 prompt=conservative-check.md prompt_outside_data=True
teams/stock.yml: name='stock' sha256=13571dac3037
teams/stock.yml: models=['qwen2.5:3b']
teams/stock.yml: stage='clean' type=map model=qwen2.5:3b batch=10 retry=0 prompt=clean.md prompt_outside_data=True
teams/stock.yml: stage='check' type=verify model=qwen2.5:3b batch=10 retry=0 prompt=check.md prompt_outside_data=True
```

Reading it: the team loads under the referee's own loader, the name is `conservative-local`, both
stages are the intended ones, both prompts resolve outside `data/`, and the stock file still hashes
to the official `13571dac3037`. The loader raises on an unknown stage type, an unknown key, a
missing prompt, a prompt under `data/`, a prompt that is not `.md` or `.txt` and any model name
containing `cloud`, so a successful load is a check on all of those at once.
[VERIFIED: local file fightnight/team.py]

### 3. The referee's prompt leak scan finds nothing in the two prompt files

The scan is the referee's own function, `fightnight.integrity.prompt_leaks`, with the golden rows
built in memory by the public generator, `fightnight.corrupt.make_golden`. No file under `data/` was
read, and no golden row was written into any prompt.

```
$ PYTHONPATH=. uv run python /tmp/opencode/verify_team.py
prompt leak scan: referee function fightnight.integrity.prompt_leaks
seed=12345 rows=50 preset=medium -> team findings: none
seed=12345 rows=50 preset=medium -> stock findings: none
seed=67890 rows=50 preset=medium -> team findings: none
seed=67890 rows=50 preset=medium -> stock findings: none
sweep seeds 1..500 at rows=50 -> datasets with a team finding: 0
positive control (temporary file in /tmp with a dataset id and a generated golden-row line) -> findings: ['control-prompt.md: mentions dataset id(s) T0001', 'control-prompt.md: 1 line(s) match a golden row of this dataset']
control file deleted
```

Reading it: the two planned seeds and a sweep of 500 further seeds at 50 rows each produce no
finding, so neither prompt carries a `T0000`-style dataset id and no line in either prompt carries
a golden row's vendor, amount and category together. The positive control proves the scan is not a
no-op: it fires on a file that does carry both, and that file was a temporary file in `/tmp` which
was deleted right after and is not part of the team. The scan checks the two rules the referee
applies to the card. [VERIFIED: local file fightnight/integrity.py]

### 4. The test suite

```
$ uv run --group dev pytest -q
........................................................................ [ 85%]
............                                                             [100%]
84 passed in 4.54s
```

The suite was run four times in this session and passed every time; the wall clock moved between
2.58s and 9.60s depending on the machine's load, the count of 84 never moved.

## Environment bring-up, recorded (same day, later)

The first pass above ran without Docker and without Ollama. Both were installed afterwards, and the
fight was then started for the first time. It did not finish: the model load was OOM killed. Every
command below really ran. [VERIFIED: local environment check, 2026-11-26]

### Ollama, installed user-local

The official installer needs root, and `sudo` on this machine needs a password that was not
available in a non-interactive shell, so the same official artifact the installer downloads was
installed into the user's home directory instead. The `.tar.zst` that `install.sh` prefers was
fetched from `https://ollama.com/download/ollama-linux-amd64.tar.zst` and unpacked with the
`zstandard` module; the CUDA libraries were skipped because this machine has no NVIDIA GPU.

```
$ curl http://localhost:11434/api/version
{"version":"0.40.18"}

$ systemctl --user status ollama --no-pager
● ollama.service - Ollama (user-local install in WSL, CPU only)
     Active: active (running) since Thu 2026-11-26 19:19:36 WAT
   Main PID: 42135 (ollama)
```

The service is a systemd user unit, `~/.config/systemd/user/ollama.service`, and it sets
`OLLAMA_HOST=0.0.0.0:11434` so that a container can reach it.

### The model, and the digest the rules care about

```
$ ollama list
NAME          ID              SIZE      MODIFIED
qwen2.5:3b    357c53fb659c    1.9 GB    3 minutes ago

$ PYTHONPATH=. uv run python -c "from fightnight.ollama import digests; import json; print(json.dumps(digests('http://localhost:11434'), indent=2))"
{
  "qwen2.5:3b": "357c53fb659c"
}
```

The digest is the official one, read by the referee's own code path. [VERIFIED: local file
fightnight/integrity.py]

### Docker Desktop, WSL integration turned on

Docker Desktop was installed but not integrated with this distro, which is why `docker` answered
"The command 'docker' could not be found in this WSL 2 distro". The integration was enabled by
adding the distro to `%APPDATA%\Docker\settings-store.json` with Docker Desktop closed, then
starting Docker Desktop. The settings file was backed up first, as
`settings-store.json.bak-20261126`.

```
$ docker version --format 'client={{.Client.Version}} server={{.Server.Version}}'
client=28.0.1 server=28.0.1

$ docker compose version
Docker Compose version v2.33.1-desktop.1
```

### What the container can and cannot reach

```
$ docker run --rm --network 01-mozilla-otari_default busybox:latest sh -c 'nslookup host.docker.internal; wget -qO- -T 5 http://172.24.20.19:11434/api/version; wget -qO- -T 5 http://host.docker.internal:11434/api/version'
Address: 192.168.65.254
{"version":"0.40.18"}
wget: can't connect to remote host (192.168.65.254): Connection refused
```

So `host.docker.internal` does not reach an Ollama that runs inside WSL, and the WSL distro's own
address does. `.env` was changed accordingly, to `OLLAMA_URL_FROM_DOCKER=http://172.24.20.19:11434`.
That file is machine configuration; no key was printed, read out or copied anywhere.

### Otari came up and found the model

```
$ docker compose up -d
$ uv run fight.py wait-otari
Otari is up at http://localhost:8000
```

The gateway's own startup line: "Otari discovered qwen2.5:3b on ollama; switched on qwen2.5:3b at
$0". The container's built-in health check reports `unhealthy` because it probes
`/api/v1/health`; the referee's own check passes, so this is a probe path in the image, not a
broken gateway.

### The fight did not finish: the model load was OOM killed

```
$ ROWS=20 SEED=12345 uv run fight.py
  stock: teams/stock.yml (qwen2.5:3b)
  yours: team.yml (qwen2.5:3b)
  Ollama 0.40.18, models present
  Otari 0.54.0 at http://localhost:8000: Otari discovered qwen2.5:3b on ollama; switched on qwen2.5:3b at $0
error: preflight for model 'qwen2.5:3b' failed: timed out

$ dmesg | grep -i "out of memory"
Out of memory: Killed process 71803 (llama-server) total-vm:2419008kB, anon-rss:1651944kB
```

The cause is the WSL memory cap: `%USERPROFILE%\.wslconfig` had `memory=6GB`, and that cap covers
the Docker Desktop virtual machine and this distro together. The cap was raised to 9 GB with 8 GB
of swap, and the next step is `wsl --shutdown` from PowerShell, which applies it and also stops
Docker Desktop. `TIMEOUT_SECONDS` in `.env` was raised from 120 to 600 for the same reason: a
3B model on this CPU answers a five row request slowly, and a request that passes the timeout
keeps its rows as they were and is counted as a failed request on the card. [VERIFIED: local file
docs/troubleshooting.md]

`make` is not installed in this WSL distro, so every `make` command in `docs/RUNBOOK.md` was run as
its plain equivalent: `uv run fight.py init-env`, `docker compose up -d`, `uv run fight.py wait-otari`,
`uv run fight.py`. [VERIFIED: local file README.md]

## Environment bring-up, part two: after the WSL restart

The memory cap was raised and `wsl --shutdown` applied it. Everything below really ran after that
restart. [VERIFIED: local environment check, 2026-11-27]

```
$ free -h
               total        used        free      shared  buff/cache   available
Mem:            8.7Gi       4.4Gi       3.1Gi       15Mi       1.5Gi       4.3Gi

$ systemctl --user is-active ollama
active

$ curl -s http://localhost:11434/api/version
{"version":"0.40.18"}

$ docker version --format 'client={{.Client.Version}} server={{.Server.Version}}'
client=28.0.1 server=28.0.1
```

The WSL address came back as the same `172.24.20.19`, and `.env` was pointed at it again anyway,
because that is the step that has to be repeated after every WSL restart.

### Three settings the fight needed

**Ollama's own model load timeout was too short.** The first chat request answered:

```
{"error":"timed out waiting for llama-server to start - "}
```

Ollama's default load timeout is 5 minutes and the load with warm-up takes about 10 minutes on this
CPU. The service unit now sets `OLLAMA_LOAD_TIMEOUT=30m` and `OLLAMA_KEEP_ALIVE=-1`, so the 1.9 GB
of weights stay resident for the rest of the session. With those two settings the same request
answered:

```
reply: OK
eval tokens: 2 eval seconds: 0.9
total duration s: 609.4
```

**The referee's request timeout was too short.** `TIMEOUT_SECONDS` in `.env` went from 120 to 600
and then to 1800. A request that passes the timeout keeps its rows as they were and is counted as a
failed request on the card. [VERIFIED: local file docs/troubleshooting.md]

**The fight has to wait for the gateway.** A fight started right after `docker compose up -d
--force-recreate` died with "error: Otari at http://localhost:8000 did not answer within 60s
(Server disconnected without sending a response.)" because the container needs about two minutes to
answer on this machine. Waiting for `http://localhost:8000/api/v1/health` to answer 200 first fixed
it. The container's own health check says `unhealthy` all the same, because the image probes
`/api/v1/health` and the gateway does not serve that path. [VERIFIED: local environment check]

### The speed of this machine, measured on a live request

Ollama's own timings during the first stock stage request:

```
slot print_timing: id  0 | task 6 | prompt processing, n_tokens = 512, progress = 0.33, t = 197.37 s / 2.59 tokens per second
slot print_timing: id  0 | task 6 | n_gen = 355, tg = 0.89 t/s, tg_3s = 0.95 t/s
```

The stock team's six requests took 4368 seconds in total. The CPU is an Intel Core i7-5500U with 2
physical cores and no GPU, and three other coding agent sessions were running on the same machine at
the time, which is visible in the load average of 13. [VERIFIED: local environment check]

## The fight that ran

A full fight finished on 2026-11-27, on `SEED=12345 ROWS=20 PRESET=medium`, and the card is in the
repository at `fight-card.md` with the run directory at `runs/20261127T111920839921Z`.
[VERIFIED: local file fight-card.md]

```
conservative-local beat the stock team by +13.9 points: net repair 63.9% vs 50.0% on 20 rows
(22 messy, 36 problems), preset medium.

                        stock     yours
Net repair              50.0%     63.9%   (+13.9)
Problems fixed          20 / 36   24 / 36
Clean cells broken      2         1
Cells exactly right     82.0%     87.0%
Duplicates kept         0         0
Real rows dropped       0         0
Junk rows kept          0         0
Rows lost or garbled    3         0
Failed requests         0         0
Request seconds         4367.7    4745.1
Requests                6         9
Model weights loaded    1.93 GB   1.93 GB
Net repair per GB       25.9      33.1
Requests served locally 100%      100%
```

The card's integrity section is what the organizers check against their own rerun, and it is clean on
this run: referee code sha256 `f8ffb651e804` at git `5b04833`, model digest `qwen2.5:3b`
`357c53fb659c`, stock team sha256 `13571dac3037`, this team's sha256 `66d443257d3d`, and "Answer-key
check: no dataset ids or golden rows found in prompts". The fight ran 15 requests with no failures
and no rows lost or garbled in the team's own stages. [VERIFIED: local file fight-card.md]

One thing on the card is a cosmetic gap rather than a failure: the machine line says "Otari
unknown at http://localhost:8000". The referee reads the Otari version out of the container's own
logs, and this install writes that line somewhere the referee does not look. The gateway itself
answered every request, 15 of 15, with 0 errors. [VERIFIED: local file fight-card.md]

## The second fight: the note rule rewritten, and two lost requests

The first fight found a column that was not being repaired at all: the note column scored 0.0%
repair for this team against 100.0% for the stock team, and the only dirty note in that file was
the quoted one, `“auto-pay”`, which the model left exactly as it was. The note rule in both prompts
was one line, "trim spaces at the ends and remove curly quotation marks. Keep the wording itself
exactly as it is", which reads like permission to leave a note alone. [VERIFIED: local file
data/messy.csv]

Candidate P4 in `docs/EXPERIMENTS.md` was applied: the note rule in `prompts/conservative-clean.md`
and `prompts/conservative-check.md` now names the two dirty shapes, says that a quoted note is
malformed even when the words inside are right, and shows the quoted note “auto-pay” becoming
auto-pay. Nothing else in either prompt changed. The referee's own leak scan was run on the edited
prompts over 502 datasets and found nothing. [VERIFIED: local file fightnight/integrity.py]

The second fight, run directory `runs/20261127T174758009242Z`, is where it landed. [VERIFIED: local
file fight-card.md]

| | first fight | second fight |
|---|---|---|
| Team sha256 | `66d443257d3d` | `00d1b212c177` |
| Prompt bytes | 7597 | 8521 |
| Net repair | 63.9% | 69.4% |
| Dirty cells fixed | 24 / 36 | 25 / 36 |
| Clean cells broken | 1 | 0 |
| Cells exactly right | 87.0% | 89.0% |
| Note column repair | 0.0% | 100.0% |
| Stock side of the same fight | 50.0% | 55.6% |
| Delta | +13.9 | +13.8 |
| Failed requests | 0 | 2 |
| Request seconds | 4745.1 | 6628.0 |

The note rule did what it was supposed to do, and the broken-cell count fell to zero. Two requests
were lost, though, and the log says why. [VERIFIED: local file runs/20261127T174758009242Z/fight-log.jsonl]

```
{"team": "team", "stage": "clean", "seconds": 298.4, "error": "HTTP 502 from Otari for 'ollama:qwen2.5:3b': {\"detail\":\"LLM provider error\"}"}
{"team": "team", "stage": "check", "seconds": 1808.7, "error": "ReadTimeout: timed out"}
```

The second one is the referee's own timeout. `TIMEOUT_SECONDS` was 1800, the request needed longer,
and the rows in it were left as they were. Raising it to 3600 fixes that half.

The first one is inside the gateway. The container's own log says:

```
[11/27/26 19:30:22] ERROR Provider call failed for ollama:qwen2.5:3b: Server disconnected without sending a response. (TimeoutError)
INFO: 172.19.0.1:60084 - "POST /api/v1/chat/completions HTTP/1.1" 502 Bad Gateway
```

Ollama's log shows that request still generating 60 seconds after the gateway had given up on it,
with no error on Ollama's side, so the gateway's client is what gave up. The gateway's provider
timeout lives in `otari.yml`, which the fence does not allow editing, and the Ollama provider in the
gateway's own stack takes no per-request timeout at all. [VERIFIED: local environment check,
2026-11-27] The only lever left inside the fence is to make the requests shorter, which is what
candidates P1, P2 and P3 in `docs/EXPERIMENTS.md` are for.

### What the two fights say about the stock team's own spread

The stock side scored 50.0% and 55.6% on the same messy file, sha256 `ccc8608b8c8a`, on two
different days of fighting. This team scored 63.9% and 69.4% on the same two fights. The delta was
+13.9 and +13.8 points. So both the teams and the gap move by several points from run to run on
this machine, and one fight is not enough to call any of it stable. [VERIFIED: local file
fight-card.md] Experiment E6 exists for that, and it has not been run.

## The scored run, and what the machine did to it

The scored configuration is `SEED=12345 ROWS=50 PRESET=medium`, and the first attempt at it died
without producing a card. Three stock requests finished, and then WSL was restarted under the
machine: `uptime` said "up 7 min" afterwards, the referee process was gone, and the run directory
`runs/20261127T223719155810Z` held the three finished requests and nothing else. [VERIFIED: local
environment check, 2026-11-28]

The restart also took the engines with it, and the check below is what the environment looked like
after putting it back. [VERIFIED: local environment check, 2026-11-28]

```
$ systemctl --user show ollama -p ExecStart -p ActiveEnterTimestamp -p NRestarts
NRestarts=0
ExecStart={ path=/home/vincent/.local/ollama/bin/ollama ; argv[]=/home/vincent/.local/ollama/bin/ollama serve ; ... }
ActiveEnterTimestamp=Sat 2026-11-28 06:11:07 WAT

$ ollama --version
ollama version is 0.40.18

$ ollama list
NAME          ID              SIZE      MODIFIED
qwen2.5:3b    357c53fb659c    1.9 GB    35 hours ago

$ docker version --format 'client={{.Client.Version}} server={{.Server.Version}}'
client=28.0.1 server=28.0.1
$ docker compose version
Docker Compose version v2.33.1-desktop.1

$ curl -s -o /dev/null -w "health=%{http_code}" http://localhost:8000/api/v1/health
health=200

$ free -h
               total        used        free      shared  buff/cache   available
Mem:            8.7Gi       2.8Gi       3.2Gi       16Mi       3.0Gi       5.9Gi
```

Two things about the engines are worth writing down, because both cost time on this machine.

**The model digest is still the official one.** `ollama list` reports `357c53fb659c` for
`qwen2.5:3b` after the restart, which is the digest the organizers check. [VERIFIED: local file
fightnight/integrity.py]

**The WSL address did not change this time**, so `.env` still pointed at
`http://172.24.20.19:11434` and the container reached Ollama without an edit. The runbook still
says to check it after every restart, because it can change. [VERIFIED: local environment check]

**A fight does not survive a WSL restart.** The referee, the gateway and Ollama all live inside
this virtual machine, so a restart of the machine takes the whole fight with it. The run that was
going on is lost, and the run directory keeps only the requests that had already been logged. The
scored run was started again after the environment was checked. [VERIFIED: local environment check,
2026-11-28]

**The card's "Otari unknown" line was the machine, not the gateway.** The referee reads the Otari
version out of `docker compose logs` with a 10 second limit, and on a loaded machine that call
exceeded the limit. The container log does carry "Otari v0.54.0 is running at
http://localhost:8000", and the same function returns "0.54.0" when the machine is quiet and the
command takes 0.38 seconds. [VERIFIED: local file fightnight/cli.py]

### What else was running on the machine

The load average was 20 on 4 logical CPUs while the first attempt at the scored run was going, with
three other coding agent sessions taking about 2.5 cores between them and `llama-server` taking
1.2. The same stock request of 10 rows took 783 seconds in a quiet hour and 2380 seconds in the
busy one. That difference lands on the card's request seconds, because the card sums the model
calls. [VERIFIED: local environment check, 2026-11-28]

## The scored card

The scored configuration has run: `SEED=12345 ROWS=50 PRESET=medium`, run directory
`runs/20261128T052128777857Z`, card `fight-card.md`. [VERIFIED: local file fight-card.md]

```
conservative-local beat the stock team by +33.3 points: net repair 56.8% vs 23.5% on 50 rows
(58 messy, 81 problems), preset medium.

                        stock     yours
Net repair              23.5%     56.8%   (+33.3)
Problems fixed          41 / 81   50 / 81
Clean cells broken      22        4
Cells exactly right     75.8%     81.2%
Duplicates kept         1         4
Real rows dropped       0         0
Junk rows kept          3         0
Rows lost or garbled    29        1
Failed requests         2         0
Request seconds         6370.4    13924.4
Requests                12        24
Model weights loaded    1.93 GB   1.93 GB
Net repair per GB       12.2      29.4
Requests served locally 100%      100%
```

This team kept every request it made: 24 requests, 0 failed, 0 real rows dropped, 0 junk rows
kept, 1 row lost or garbled, 100% of requests served locally. The stock side of the same fight
lost two requests to the gateway timeouts described above, and that is where its 22 broken clean
cells and 29 lost rows come from. The honest reading of the +33.3 points is therefore two numbers:
the prompts are worth roughly the +13.8 points the two healthy 20 row fights measured, and the
machine's flakiness with the stock team's batch of 10 is worth the rest. [VERIFIED: local file
docs/FACTS.md]

### The two columns this team still loses on

The card's per-column line for this run: date 75.0%, vendor 47.1%, amount 76.9%, category 50.0%,
note 100.0%. Against the stock team's date 65.0%, vendor 23.5%, amount 84.6%, category 35.7%, note
100.0%. The amount column is the only one where the stock team is ahead, and the four cells behind
it are named in the data: the amount `1817.65 USD` was left as it was, `134.5` was left as it was,
`232.4` lost its trailing zero, and `35.35` kept its dollar sign. The stock team got three of
those four right and missed the fourth. That is experiment E13, and its change is a mechanical
amount rule rather than a new idea. [VERIFIED: local file data/team.clean.csv]

The duplicates are a structural cost and not a rule that can be fixed. Every pair of copies in this
file sits in two different batches, so the model never sees both copies in one request, and the
referee gives a duplicated id no repairs at all. This team kept 4 duplicates, which hid about 8
dirty cells, roughly 10 points of net repair. The stock team flagged 4 of the 5 copies for dropping
by luck and the referee honoured them, because it drops a row whose id really does appear twice in
the file and refuses a drop of a unique row with no penalty to the score. [VERIFIED: local file
fightnight/pipeline.py]

### The stage split

The `check` stage took 71.3% of the request time and 50.1% of the tokens, against the `clean`
stage's 28.7% and 49.9%. Whether that is worth it is still experiment E7, which has not been run.
[VERIFIED: local file fight-card.md]

## The second scored card, and what the machine did to both stock sides

The second seed has run as well: `SEED=67890 ROWS=50 PRESET=medium`, run directory
`runs/20261128T155020358454Z`. [VERIFIED: local file fight-card.md]

```
conservative-local beat the stock team by +47.8 points: net repair 59.4% vs 11.6% on 50 rows
(56 messy, 69 problems), preset medium.

                        stock     yours
Net repair              11.6%     59.4%   (+47.8)
Problems fixed          10 / 69   44 / 69
Clean cells broken      2         3
Cells exactly right     75.6%     85.6%
Duplicates kept         0         3
Real rows dropped       0         0
Junk rows kept          0         0
Rows lost or garbled    71        5
Failed requests         8         1
Request seconds         12532.3   10074.8
Requests                12        23
Model weights loaded    1.93 GB   1.93 GB
Net repair per GB       6.0       30.8
Requests served locally 100%      100%
```

Read the two scored cards together, and the honest picture is this. This team scored 56.8% and
59.4% net repair on the two seeds, broke 4 and 3 clean cells, dropped no real rows, kept no junk
rows and lost 0 and 1 requests. The stock team scored 23.5% and 11.6% on the same two fights, but
it lost 2 and 8 requests to the gateway timeouts, which is where its 29 and 71 rows lost or
garbled come from. The deltas of +33.3 and +47.8 points are therefore mostly the machine. The
number that survives is this team's own score across two seeds at the scored size: 56.8% and 59.4%,
a spread of 2.6 points. [VERIFIED: local file docs/FACTS.md]

The per-column lines move with the seed, which is what a different file does. On seed 12345 the
weak column was amount at 76.9%; on seed 67890 amount was 100.0% and note fell to 60.0%, vendor
15.4% and category 52.6%. Four dirty amount cells on the first seed and one on the second, so the
amount rule has more to do than the note rule does. [VERIFIED: local file fight-card.md]

### The first attempt at this run

It died in the referee's preflight, before a card could be written. A chat request to Ollama had
hung for 23 minutes, Ollama's only slot stayed busy for that time, and the preflight read timed
out. The gateway's own periodic provider tests failed with "Provider connection test failed for
'ollama' (TimeoutError)" during the same window. A tiny probe chat answered with OK in 66 seconds
once the slot was free, 43 of those seconds spent on the prefill of a 36 token prompt, because the
prompt cache bookkeeping on this box is slow. The launcher now probes the model with a 180 second
cap before every fight and restarts the Ollama service when the probe fails. [VERIFIED: local
environment check, 2026-11-28]

## The organizer gate: `check-card` on every card

`uv run fight.py check-card` is the gate the organizers apply to a submitted card. It verifies the
referee commit is on this repo's main, that the referee code and the stock team hashes match that
commit, that every request was served locally, that the dataset is the scored configuration, that
no prompt carries the answer key, and that the stock team did not lose requests. [VERIFIED: local
file fightnight/integrity.py]

Both scored cards from the first pass fail it, for one reason:

```
$ uv run fight.py check-card runs/20261128T052128777857Z/fight-card.json
fight-card.json: FAIL
  - stock team had 2 failed request(s); its score may be depressed
exit=2
```

The seed 67890 card fails the same way with 8 failed stock requests. The finding is not about the
prompts: every failure in both fights was an HTTP 502 from the Otari gateway, never a referee
timeout, and the first failing request's error line is in the run's own log. [VERIFIED: local file
runs/20261128T155020358454Z/fight-log.jsonl]

The cause is the machine, not the team file, and the brief's preflight found it. This is a Windows
laptop whose sleep timers were not all off, and the gateway loses the provider connection when the
host sleeps. The preflight below was run before the finalization fights, and the two settings that
were not right were fixed before the first of them ran.

### The power preflight, with its real output

```
$ powershell.exe -NoProfile -Command "powercfg /query SCHEME_CURRENT SUB_SLEEP STANDBYIDLE"
    Current AC Power Setting Index: 0x00000000
    Current DC Power Setting Index: 0x00000384

$ powershell.exe -NoProfile -Command "powercfg /query SCHEME_CURRENT SUB_SLEEP HIBERNATEIDLE"
    Current AC Power Setting Index: 0x00000000
    Current DC Power Setting Index: 0x00002a30

$ powershell.exe -NoProfile -Command "powercfg /query SCHEME_CURRENT SUB_BUTTONS LIDACTION"
    Current AC Power Setting Index: 0x00000000
    Current DC Power Setting Index: 0x00000001

$ powershell.exe -NoProfile -Command "Get-CimInstance -ClassName Win32_Battery | Select-Object BatteryStatus"
BatteryStatus            : 1
EstimatedChargeRemaining : 95
```

Reading it: all three AC indices are 0, so on mains the laptop cannot sleep, cannot hibernate and
does nothing when the lid closes. The battery indices were not 0: 900 seconds of sleep, 10800
seconds of hibernate, and sleep when the lid closes, which is exactly what a fight on battery hits.
`BatteryStatus` 1 is discharging, so the machine was on battery when the preflight ran. The DC
indices were set to 0, without elevation, and the charger was plugged in; the check after the fight
started reported `BatteryStatus: 2`, which is mains. [VERIFIED: local environment check,
2026-11-29]

```
$ powershell.exe -NoProfile -Command "powercfg /change standby-timeout-dc 0"
$ powershell.exe -NoProfile -Command "powercfg /change hibernate-timeout-dc 0"
$ powershell.exe -NoProfile -Command "powercfg /setdcvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0"
$ powershell.exe -NoProfile -Command "powercfg /setactive SCHEME_CURRENT"
$ powershell.exe -NoProfile -Command "powercfg /qh SCHEME_CURRENT SUB_SLEEP STANDBYIDLE"
    Current AC Power Setting Index: 0x00000000
    Current DC Power Setting Index: 0x00000000
```

`.env` keeps `TIMEOUT_SECONDS=3600`, `.wslconfig` keeps `memory=9GB`, and Ollama's service
environment is unchanged, because the organizers' rerun uses Ollama's defaults and the submitted
numbers have to be reproducible there. [VERIFIED: local environment check, 2026-11-29]

### Fight B, the ablation, and the first card that passes the gate

`team-ablation.yml` is `team.yml` with the check stage removed: the clean stage only, the same
clean prompt, the same model, the same batch size. It is an experiment file; `team.yml` was not
touched for this run. [VERIFIED: local file team-ablation.yml]

The run: `TEAM=team-ablation.yml SEED=12345 ROWS=50 PRESET=medium`, run directory
`runs/20261129T211908408945Z`.

```
$ uv run fight.py check-card
fight-card.json: PASS. Referee commit is on main, hashes match, local, scored config, no answer-key flags. Now rerun it.
exit=0
```

The card's own numbers, against the two-stage team on the same seed and the same messy file:

| | stock | one stage, `team-ablation.yml` | two stages, `team.yml` |
|---|---|---|---|
| Net repair | 28.4% | 32.1% | 56.8% |
| Problems fixed | 44 / 81 | 33 / 81 | 50 / 81 |
| Clean cells broken | 21 | 7 | 4 |
| Duplicates kept | 0 | 5 | 4 |
| Junk rows kept | 3 | 1 | 0 |
| Rows lost or garbled | 8 | 1 | 1 |
| Failed requests | 0 | 0 | 0 |
| Request seconds | 5833.7 | 2611.8 | 13924.4 |
| Requests | 12 | 12 | 24 |
| Net repair per GB | 14.7 | 16.6 | 29.4 |
| Requests served locally | 100% | 100% | 100% |
| Repair rate per column, date / vendor / amount / category / note | 70.0 / 35.3 / 92.3 / 39.3 / 33.3 | 50.0 / 17.6 / 46.2 / 39.3 / 100.0 | 75.0 / 47.1 / 76.9 / 50.0 / 100.0 |

The two-stage column is from `runs/20261128T052128777857Z`, whose stock side lost two requests and
whose card therefore fails the gate; the two-stage team's own numbers are its own. The ablation
fight's stock side had no failed requests, so +3.7 points is the honest delta for the one-stage
team on this seed, and the check stage is worth 17 more fixed cells and 3 fewer broken cells, which
is 24.7 points of net repair, for 5.3 times the request seconds and the same 1.93 GB of weights.
The two-stage team stays. [VERIFIED: local file fight-card.md]

The card's referee line reads `git c90c3df` on this card against `git 5b04833` on the two earlier
cards, and the referee code sha256 is `f8ffb651e804` on all three, so the referee source itself did
not change; the field is the last commit that touched `fightnight/`, and the history around it did.
The gate checks that commit against `main` and the hashes against it, and it passed. [VERIFIED:
local file fightnight/integrity.py]

## The finalization round

The fights of this round, their run directories and their cards are in the R rows of
`docs/EXPERIMENTS.md`. [VERIFIED: local file docs/EXPERIMENTS.md]

### Fight C, the second seed for the winning configuration, and the second card through the gate

`TEAM=team.yml SEED=67890 ROWS=50 PRESET=medium`, run directory `runs/20261130T003012303091Z`,
started 2026-11-30 01:30 local and finished at 10:15 local. The machine was on mains power for all
of it, and no request failed on either side. [VERIFIED: local environment check, 2026-11-30]

```
$ uv run fight.py check-card
fight-card.json: PASS. Referee commit is on main, hashes match, local, scored config, no answer-key flags. Now rerun it.
exit=0
```

```
conservative-local beat the stock team by +14.5 points: net repair 63.8% vs 49.3% on 50 rows
(56 messy, 69 problems), preset medium.

                        stock     yours
Net repair              49.3%     63.8%   (+14.5)
Problems fixed          36 / 69   44 / 69
Clean cells broken      2         0
Cells exactly right     86.0%     88.0%
Duplicates kept         0         1
Real rows dropped       0         0
Junk rows kept          0         0
Rows lost or garbled    2         0
Failed requests         0         0
Request seconds         7329.0    10677.0
Requests                12        23
Model weights loaded    1.93 GB   1.93 GB
Net repair per GB       25.5      33.1
Requests served locally 100%      100%
```

This is the same seed and the same messy file as the earlier run `runs/20261128T155020358454Z`,
where the stock side lost 8 requests and the card said +47.8 points. With the stock side healthy,
the delta on this seed is +14.5 points. The team's own score moved from 59.4% to 63.8% between the
two runs of the same file, so the run to run spread of this team on one file is a few points, and
the +14.5 points is the number that survives a healthy baseline. [VERIFIED: local file
fight-card.md]

The first request of the team's `clean` stage took 2189.0 seconds, the slowest of the fight, and
the rest of the run sat between 64 and 387 seconds per request. The gateway's provider timeout did
not fire, and the referee's own 3600 second limit was not reached either. [VERIFIED: local file
runs/20261130T003012303091Z/fight-log.jsonl]

### Fight D, the two-stage team on seed 12345

`TEAM=team.yml SEED=12345 ROWS=50 PRESET=medium`, run directory `runs/20261130T092759050899Z`,
started 2026-11-30 10:27 local and finished at 13:48 local. This fight exists because the E7
comparison needs a stock run without failed requests on both sides: the ablation's stock side is
clean, and the earlier two-stage run on this seed is not. [VERIFIED: local environment check,
2026-11-30]

```
$ uv run fight.py check-card
fight-card.json: PASS. Referee commit is on main, hashes match, local, scored config, no answer-key flags. Now rerun it.
exit=0
```

```
conservative-local beat the stock team by +25.9 points: net repair 50.6% vs 24.7% on 50 rows
(58 messy, 81 problems), preset medium.

                        stock     yours
Net repair              24.7%     50.6%   (+25.9)
Problems fixed          44 / 81   48 / 81
Clean cells broken      24        7
Cells exactly right     77.0%     81.2%
Duplicates kept         0         3
Real rows dropped       0         0
Junk rows kept          3         1
Rows lost or garbled    16        1
Failed requests         0         0
Request seconds         4383.1    6466.4
Requests                12        24
Model weights loaded    1.93 GB   1.93 GB
Net repair per GB       12.8      26.2
Requests served locally 100%      100%
```

This card and the seed 67890 card are the two in `SUBMISSION.md` section 1. [VERIFIED: local file
SUBMISSION.md]

### The E7 comparison, one stage against two stages, seed 12345

Both sides of this table are measured on the same messy file, sha256 `4dfac1d1a095`, on the same
machine, with a stock side that lost no request in either fight. [VERIFIED: local file
fight-card.md]

| | one stage (`team-ablation.yml`) | two stages (`team.yml`) |
|---|---|---|
| Net repair | 32.1% | 50.6% |
| Dirty cells fixed | 33 / 81 | 48 / 81 |
| Clean cells broken | 7 | 7 |
| Cells exactly right (reference) | 72.9% | 81.2% |
| Delta against the stock team | +3.7 | +25.9 |
| Stock team on the same file | 28.4%, 0 failed requests | 24.7%, 0 failed requests |
| Request seconds | 2611.8 | 6466.4 |
| Requests | 12 | 24 |
| Prompt tokens | 24037 | 48387 |
| Completion tokens | 3489 | 6842 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 16.6 | 26.2 |
| Repair rate per column, date / vendor / amount / category / note | 50.0 / 17.6 / 46.2 / 39.3 / 100.0 | 75.0 / 41.2 / 69.2 / 50.0 / 100.0 |

The check stage buys 15 more fixed cells and no more broken cells, which is +18.5 points of net
repair, for 2.5 times the request seconds and 2.0 times the prompt tokens at the same 1.93 GB of
weights. The stock team's own run to run spread on that file is 3.7 points, so the one-stage
delta of +3.7 points is inside the noise and the two-stage delta of +25.9 points is not. The
two-stage team stays in `team.yml`. [VERIFIED: local file fight-card.md]

### The two cards that are being submitted, and the two that are not

| Card | Seed | Team | Net repair | Stock | Delta | Failed requests | check-card |
|---|---|---|---|---|---|---|---|
| `runs/20261130T092759050899Z` | 12345 | `team.yml`, two stages | 50.6% | 24.7% | +25.9 | 0 and 0 | exit 0, PASS |
| `runs/20261130T003012303091Z` | 67890 | `team.yml`, two stages | 63.8% | 49.3% | +14.5 | 0 and 0 | exit 0, PASS |
| `runs/20261128T052128777857Z` | 12345 | `team.yml`, two stages | 56.8% | 23.5% | +33.3 | 0 and 2 | exit 2, FAIL |
| `runs/20261128T155020358454Z` | 67890 | `team.yml`, two stages | 59.4% | 11.6% | +47.8 | 1 and 8 | exit 2, FAIL |

The two older cards stay in `runs/` as the record of the machine fault. Their deltas are not
submitted, because the gate rejects them and because their stock sides did not finish. [VERIFIED:
local file fight-card.md]

### The insurance run: a third seed, with nothing changed

`runs/20261130T205759799492Z`, seed 31337, `TEAM=team.yml ROWS=50 PRESET=medium`, started
2026-11-30 21:57 local and finished 2026-12-01 04:33 local. No prompt, no team file and no `.env`
setting was changed for it. This team: net repair 74.7%, 68 of 87 dirty cells fixed, 3 clean cells
broken, 10098.7 request seconds, 22 requests, 0 failed requests, 100% of requests served locally.
The stock side of the same fight: 69.0%, 61 of 87 fixed, 1 broken, 14454.4 seconds, 12 requests,
0 failed requests. Delta +5.7 points. `uv run fight.py check-card` exits 0 with "fight-card.json:
PASS. Referee commit is on main, hashes match, local, scored config, no answer-key flags."
[VERIFIED: local file fight-card.md]

Two facts came out of it that belong in the entry rather than in a footnote. The stock team's own
score moves a lot from seed to seed, 24.7%, 49.3% and 69.0% on the three files, and this team's
lead over it was +25.9, +14.5 and +5.7 points, so the lead is positive on every seed tried and
shrinks as the stock team gets stronger on the file. And the amount column is the one column where
the stock team is ahead on this file, 93.8% against 81.2%, which is the weak spot E13 names. The
card is in `evidence/fight-card-seed-31337-2stage-insurance.json` with its request log, labelled as
the insurance run, and it is the third of the three submitted cards, and the least flattering of
them: the stock team is much stronger on that file. [VERIFIED: local file
evidence/fight-card-seed-31337-2stage-insurance.json]

Two things had to be fixed before this fight could run, and both are worth recording. The first
attempt at it loaded the model cold, and the probe in the launcher cancelled the load when its own
client disconnected: Ollama logged "499 client connection closed before llama-server finished
loading" and then "Load failed: context canceled". The launcher now waits 900 seconds, but on a
loaded machine the load itself needs longer than that, so the fight was started directly and the
referee's own preflight, with `TIMEOUT_SECONDS=3600`, owned the load window. The second fact is
that with other work on the same four logical CPUs, Ollama generated at 0.18 to 0.23 tokens per
second instead of the 0.7 to 0.9 it manages when the machine is quiet, and a stock request of ten
rows then takes about 3200 seconds instead of about 900. The first two requests of that fight took
3192.2 and 3463.6 seconds; after the other sessions were paused the rest ran between 384 and 906
seconds. A fight on this machine needs the box to itself, and the card's seconds are a property of
the box as much as of the prompts. [VERIFIED: local run directory, local Ollama journal]

## The human-facing material, prepared for the entrant

`SUBMISSION.md` section 3 now carries a drafted answer to each of the three feedback questions, and
section 5 a requirement checklist, both written with the measured numbers and both marked for the
entrant to confirm. The drafts quote the real error lines out of the fight logs, so they can be
checked against `evidence/`. These are the two lines as they are in
`runs/20261128T155020358454Z/fight-log.jsonl`, the shortest failed stock request of that fight and
the longest:

```
{"team": "stock", "stage": "check", "model": "qwen2.5:3b", "provider": "unknown", "rows_in": 10, "rows_out": 0, "seconds": 53.46519968999928, "prompt_tokens": 0, "completion_tokens": 0, "unparsed": 10, "error": "HTTP 502 from Otari for 'ollama:qwen2.5:3b': {\"detail\":\"The gateway could not connect to the provider\"}"}
{"team": "stock", "stage": "clean", "model": "qwen2.5:3b", "provider": "unknown", "rows_in": 10, "rows_out": 0, "seconds": 2472.4774624170022, "prompt_tokens": 0, "completion_tokens": 0, "unparsed": 10, "error": "HTTP 502 from Otari for 'ollama:qwen2.5:3b': {\"detail\":\"LLM provider error\"}"}
```

`docs/DEMO.md` is now a shot-by-shot recording script of at most three minutes: eight shots with
time codes, the exact command for each one, the narration, and where every number comes from. Every
command in it was run before the script was written, and the two `check-card` commands it shows
print `PASS` with exit code 0. [VERIFIED: local file docs/DEMO.md]

## What was not verified, and why

A fight has finished, so the earlier blocker is gone. What is still missing is listed here.

Unverified, because the run was not done:

- The amount rule change in E13, and the prompt trims P1, P2 and P3. None of them has been applied
  or measured.
- The one-stage team on the second seed. E7 was measured on seed 12345 only, where both the
  one-stage and the two-stage runs have a stock side without failed requests. A one-stage run on
  seed 67890 would put the E7 comparison on two seeds.
- The organizers' rerun on a 16 GB machine, and on their own unpublished seed.
- A dedicated stock against stock run, `TEAM=teams/stock.yml`, which E6 asks for. Two of them are
  running now on seed 31337, where the stock side scored 69.0% in the insurance fight and our lead
  there was the smallest of the three, so the band on that file is the open question. Until they
  finish, the band comes from the stock side of three real fights: 28.4% and 24.7% on the seed
  12345 file with no failed request, a 3.7 point spread. Two samples are a band, not a
  distribution.

Unverified, because it cannot be checked from here:

- Whether the model will behave the same way on hardware with a GPU. The whole run above was CPU
  bound on an Intel Core i7-5500U with no GPU at all.
- Whether the prompts hold on a different messy file. The corpus is generated from a seed, and
  three files were fought at the scored size, 12345, 67890 and 31337. The stock team's score on
  them was 24.7%, 49.3% and 69.0%, so the file matters as much as the seed label.

Verified, in this environment:

- The unit tests: `uv run --group dev pytest -q`, 84 passed on every run.
- The team file loads in the referee's own loader: name `conservative-local`, two stages, `clean`
  as a map and `check` as a verify, both on `qwen2.5:3b` with batch 5, both prompt files resolved
  outside `data/`, and the stock file at the official sha256 `13571dac3037`.
- The ablation file loads in the same loader with one stage and sha256 `7889388ad4ce`.
- The referee's prompt leak scan returns no findings for the two new prompt files on the two
  planned seeds and on a sweep of 500 further seeds, and a positive control shows the scan fires
  when a prompt really does carry a dataset id and a golden-row line.
- `git status --porcelain -- fightnight teams data otari.yml docker-compose.yml tests fight.py`
  prints nothing: the referee, the stock team, the data directory, the gateway config, the tests
  and the entry point are untouched.
- Ollama 0.40.18 serves `qwen2.5:3b` on the official digest `357c53fb659c`, read by the referee's
  own `digests()`, and the card records the same digest.
- Docker 28.0.1 and Compose v2.33.1 run inside WSL, the Otari container reaches the Ollama
  instance in this distro, and the card records that every request was served locally.
- Three cards pass the organizer's own `check-card` with exit code 0, and the two that fail it
  fail only on the stock team's lost requests. With the insurance card there are four passing
  cards in `evidence/`, three of them for `team.yml` and one for the ablation.
- The test suite covers the referee, the grader, the pipeline and the team loader, but not the
  model behaviour.

## Remaining risks

1. Three seeds, three clean `team.yml` cards, and a stock band of 3.7 points on one of the three
   files. The submitted deltas are +25.9 points on seed 12345 and +14.5 on seed 67890, both
   measured with no failed request on either side. The insurance card on seed 31337 is +5.7
   points, also with no failed request on either side, and it is the smallest lead: the stock
   team's own score on that file was 69.0%, far above the 24.7% and 49.3% it got on the other
   two. The honest reading is "ahead on every seed tried, by between 5.7 and 25.9 points", and
   the stock against stock control on the seed 31337 file is what decides whether +5.7 is outside
   the noise there. The earlier +33.3 and +47.8 point cards are not submitted, because their stock
   sides did not finish.
2. The prompts are longer than the stock ones, because they carry the rule text, the vendor list
   and the synonym list. That costs prompt tokens and seconds, and seconds are scored: the three
   submitted cards show 48387, 46384 and 44448 prompt tokens against the stock team's 17570, 17575
   and 17144.
3. A conservative prompt can under-fix. The note column was the measured case and P4 fixed it, but
   on the seed 67890 card the note column sits at 60.0% for both teams, and the vendor column at
   23.1% against the stock team's 0.0%, so there is still room on both columns.
4. The model may still normalize a valid cell that it believes has a better form. The verbatim rule
   is the defence, and the measured runs say it mostly works: 7 and 0 clean cells broken against
   the stock team's 24 and 2, with 0 real rows dropped and 0 failed requests on all three submitted
   cards.
5. The scoring seed is unpublished and the organizers rerun on a 16 GB machine. A delta that holds
   on one seed may not hold on another, so E5 exists and three seeds are submitted, the third one
   as the insurance run in `evidence/`, fought after the two submission candidates were in place.
6. The stock team has a run to run spread, so a small delta means nothing on its own. E6 measures
   that spread, and the one-stage team's +3.7 point delta on seed 12345 is inside it. The same
   question is open for the insurance run's +5.7 points on seed 31337.
7. `docs/RUNBOOK.md` has still not been executed end to end by a human, because it was written for
   a machine that had neither Docker nor Ollama. Its commands come from the Makefile, the referee
   and `.env.example`, and the environment steps in section 0.2 were really executed, but the first
   human who runs it may hit a step that needs a word of explanation. The first thing to do is the
   step 2 smoke fight on 20 rows, not the scored run.
8. The prompts were not changed in the finalization round. The E7 ablation said the check stage
   earns its place, and the remaining prompt candidates stay as hypotheses in
   `docs/EXPERIMENTS.md` instead of being applied without a fight to measure them.

## The control runs, and the second kind of 502

Two stock-versus-stock fights on the seed 31337 file (sha256 `3af8414a628a`) ran on 2026-12-01 to
measure how far the stock team moves on its own. Run 1, `runs/20261201T050704889458Z`: stock side
58.6% with 0 failed requests, stock side as "yours" 58.6% with 2 failed requests. Run 2,
`runs/20261201T071803086823Z`: 59.8% and 62.1%, both clean. Both cards pass the organizer gate
from `evidence/`.

With the stock sample of the submitted seed 31337 fight (69.0%, clean), four clean samples of the
same stock configuration on that file scored 58.6%, 59.8%, 62.1% and 69.0%: a 10.4 point spread.
That is wider than the +5.7 point delta of the submitted seed 31337 card, so the entry reports that
card and does not claim it. The claim that survives the control is the +25.9 points on seed 12345,
where the stock team's own spread on that file is 3.7 points, plus the +14.5 on seed 67890, which
is one measured fight with no band measured on that file. [VERIFIED: local file
evidence/control-card-stock-vs-stock-seed-31337-run1.json] [VERIFIED: local file
evidence/control-card-stock-vs-stock-seed-31337-run2.json]

The two failed requests of control run 1 are worth a second look, because they carry the same 502
text as the battery sleep and they are not the same fault. The first died after 157.96 seconds
with `HTTP 502 from Otari for 'ollama:qwen2.5:3b': {"detail":"LLM provider error"}`, the second
after 20.10 seconds with `{"detail":"The gateway could not connect to the provider"}`, and that
second text is what a gateway answers when Ollama is not listening at all. At the time of writing
the machine was on battery again (BatteryStatus 1, 26% charge) and Ollama was not running, with
the AC and DC sleep timers both at 0, so the sleep explanation does not cover this pair: the
provider was simply not there. The two causes are the same symptom and different faults, and the
second one is why a fight does not survive a WSL restart. [VERIFIED: local file
runs/20261201T050704889458Z/fight-log.jsonl] [VERIFIED: local environment check, 2026-12-02]

## The demo video

The entrant recorded the demo on this machine and uploaded it to YouTube:
`https://youtu.be/pZm1WQtp7Gc`, title "Mozilla Otari fight night || Demo-Video", author VINCENT,
channel `@VINCENTDEV01`, length 171 seconds, public. The oEmbed record and the watch page both
answer, and the watch page reports `isPrivate: false`, `isUnlisted: false` and playability
`OK`. [VERIFIED: https://www.youtube.com/oembed?url=https://youtu.be/pZm1WQtp7Gc&format=json]

Two facts about it, one good and one that needed work.

The good one: it is a real screen recording of this machine. The thumbnail frame is a WSL terminal
showing this repo's `team.yml` and the `check-card` output, and the shot list it follows is
`docs/DEMO.md`, so every number on screen comes from a card in `evidence/` or from the fight
console output in `evidence/fight-stdout-seed-12345.log`. [VERIFIED: local file docs/DEMO.md]

The one that needed work: the first upload, `https://youtu.be/lYwxbG8yCKU`, ran 278 seconds, 4:38,
against the event rule of "up to 3 minutes" (180 seconds), which is also the "Show and tell"
criterion. YouTube cannot shorten a video after the upload, so the cut was re-edited and
re-uploaded, which produced a new URL, `https://youtu.be/pZm1WQtp7Gc` at 171 seconds. That URL is
the one in `SUBMISSION.md` section 4, in `README.md` and in the DoraHacks form. The way the
existing cut was brought down to length: the opening shot and the `team.yml` shot were cut to
five seconds, the pauses between shots were cut tight, the friction-log narration was halved, and
the fight output was added from `evidence/fight-stdout-seed-12345.log`, because the submission
asks for the fight running and `make` is not installed on this laptop, so the scored fights ran as
`uv run fight.py`. [VERIFIED: local file README.md] [VERIFIED: local file docs/DEMO.md]

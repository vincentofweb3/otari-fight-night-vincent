# EXPERIMENTS: the log

Every row below is planned, not measured. Docker is not available in the environment where this file
was written, so no fight has been run and no result has been invented. The Observed result column
reads `NOT RUN (Docker unavailable in this environment)` on every row until a human runs the
command on a machine with Docker and Ollama and replaces it with what the card actually says.

The commands in column four are the ones the fence file `AGENTS.md` gives for the loop:

```
ROWS=20 make fight
uv run fight.py compare runs/<before> runs/<after>
SEED=12345 ROWS=50 make fight
```

`docs/RUNBOOK.md` is the full version of that loop: it adds the prerequisites, the baseline stock
run, the second seed and the file-and-row map for every number. Run the loop from there, not from
this table. [VERIFIED: local file docs/RUNBOOK.md]

## Experiment log

| # | Hypothesis | Change | Expected effect | Command | Observed result |
|---|---|---|---|---|---|
| E1 | The stock team on the stock prompts is the reference point this project has to beat, and on this machine it scores some net repair of its own | Nothing. Run the stock team as your own team on a fixed seed and keep the run directory | A baseline number from this machine, on this file, that the later rows can be compared against | `TEAM=teams/stock.yml SEED=12345 ROWS=20 make fight` | NOT RUN as a separate run. The stock side of the E2 fight is the same baseline, measured in the same fight on the same file: net repair 50.0%, 20 of 36 dirty cells fixed, 2 clean cells broken, 4367.7 request seconds, 6 requests, 1.93 GB of weights, 0 duplicates kept, 0 rows dropped, 0 junk rows kept, 3 rows lost or garbled, per column date 75.0%, vendor 0.0%, amount 100.0%, category 40.0%, note 100.0% [VERIFIED: local file fight-card.md] |
| E2 | The conservative prompts break fewer clean cells than the stock prompts, so net repair goes up | Run the team in `team.yml`, which points both stages at `prompts/conservative-clean.md` and `prompts/conservative-check.md` | Fewer broken clean cells, so a higher net repair than E1 on the same seed and the same batches | `SEED=12345 ROWS=20 make fight` | RAN, on `SEED=12345 ROWS=20 PRESET=medium`, run directory `runs/20261127T111920839921Z`: net repair 63.9%, 24 of 36 dirty cells fixed, 1 clean cell broken, 4745.1 request seconds, 9 requests, 1.93 GB of weights, 0 duplicates kept, 0 rows dropped, 0 junk rows kept, 0 rows lost or garbled, per column date 75.0%, vendor 14.3%, amount 100.0%, category 80.0%, note 0.0%. Requests served locally 100%, model digest `357c53fb659c`, stock sha256 `13571dac3037`, answer-key check clean [VERIFIED: local file fight-card.md] |
| E3 | The delta between the two prompt sets is real and not just seed noise | Compare the two run directories from E1 and E2 | A non-zero net repair change, with broken clean cells down and dirty cells fixed roughly flat or up | `uv run fight.py compare runs/<before> runs/<after>` | PARTLY. The card of E2 compares both teams inside one fight on one file: conservative-local 63.9% against stock 50.0%, a difference of +13.9 points, with dirty cells fixed 24 against 20 and clean cells broken 1 against 2. The `compare` command itself has not been run, because it needs a second run with `TEAM=teams/stock.yml` on the same seed, and a noise band has not been measured yet [VERIFIED: local file fight-card.md] |
| E4 | The conservative prompts hold their edge on the scored dataset size | Run the scored configuration on a fixed seed | A delta on 50 rows at `PRESET=medium` that can be pasted into `SUBMISSION.md` | `SEED=12345 ROWS=50 make fight` | NOT RUN. The environment can run it now, but on this CPU one 20 row fight took 2.5 hours and a 50 row fight is about four times the work, so this row wants a faster machine [VERIFIED: local file fight-card.md] |
| E5 | The result is not specific to one seed | Repeat E4 on a second seed and compare the two deltas | Deltas of the same sign on both seeds, which is what the organizers' rerun on an unpublished seed needs | `SEED=67890 ROWS=50 make fight` | RAN, run directory `runs/20261128T155020358454Z`: this team net repair 59.4%, 44 of 69 dirty cells fixed, 3 clean cells broken, 23 requests, 10074.8 request seconds, 1 failed request, 0 real rows dropped, 0 junk rows kept, 5 rows lost or garbled, per column date 94.1%, vendor 15.4%, amount 100.0%, category 52.6%, note 60.0%. The stock side scored 11.6% but lost 8 of its 12 requests to the gateway timeouts, so the +47.8 point delta is mostly the machine. The number that answers the question is this team's own score across the two scored seeds, 56.8% and 59.4%, a spread of 2.6 points. The first attempt at this run died in the referee's preflight: a chat request to Ollama hung for 23 minutes, Ollama's only slot stayed busy for that time, and the preflight read timed out. The launcher now probes the model with a short timeout before every fight and restarts the Ollama service if it does not answer [VERIFIED: local file fight-card.md] |
| E6 | The stock team has a run to run spread, and only a delta larger than that spread means anything | Run the stock team against itself several times on one seed | A stock versus stock band, to compare every delta above against | `TEAM=teams/stock.yml make fight` | NOT RUN. Needed before the +13.9 point difference above can be called more than one run's worth of luck [VERIFIED: local file fight-card.md] |
| E7 | The `check` stage earns its seconds, so the two-stage architecture is justified | Temporarily remove the `check` stage from `team.yml`, keep a copy of the file, run again, then restore it | Without `check`, a higher broken-cell count and a lower net repair, at a lower request count and fewer seconds | `ROWS=20 make fight` | NOT RUN. The card shows what the stage cost, not what it earned: `clean` 5 requests 2699.9 seconds, `check` 4 requests 2045.1 seconds, 43.1% of the request time and 45.7% of the tokens [VERIFIED: local file fight-card.md] |
| E8 | The duplicate-drop clause in the prompts recovers repairs on duplicated ids | Temporarily delete the "second copy of an id" sentence from `prompts/conservative-clean.md`, run again, then restore it | Without the clause, `dup kept` goes above zero and net repair drops, because a duplicated id scores none of its repairs | `ROWS=20 make fight` | ANSWERED BY READING THE FILE, NOT BY AN ABLATION. The scored file has 5 duplicated ids, and every pair of copies sits in two different batches, so the model never sees both copies in one request and the clause cannot fire. The referee counts a kept duplicate as a row whose repairs score nothing: the 4 duplicates this team kept hid about 8 dirty cells, roughly 10 points of net repair. The stock team happened to flag 4 of the 5 copies for dropping and the referee honoured them, because it drops a row whose id really does appear twice in the file and refuses a drop of a unique row with no penalty. So the cost is real and it is luck, not a rule [VERIFIED: local file fightnight/pipeline.py] |
| E9 | The longer prompts cost prompt tokens and seconds, and that cost is worth paying | Compare the prompt token counts and seconds of the stock prompts against the conservative prompts in the same fight | More prompt tokens per request and slightly more wall clock, against a higher net repair | `uv run fight.py compare runs/<before> runs/<after>` | RAN, from the same card: the conservative prompts used 17184 prompt tokens and 7597 prompt bytes against the stock prompts' 8008 tokens and 1746 bytes, and took 4745.1 request seconds against 4367.7. The cost is real and it is paid for a net repair difference of +13.9 points [VERIFIED: local file fight-card.md] |
| E10 | A column is being under-fixed because the wording for that column is too timid | Read the per-column repair rates on the card, then tighten only that column's rule in both prompts | A higher repair rate for that column and no new broken cells in the other columns | `SEED=12345 ROWS=20 make fight` | IDENTIFIED, not yet fixed. The note column is the one: the conservative team repaired 0.0% of the note cells while the stock team repaired 100.0%, and the conservative team repaired 14.3% of the vendor cells while the stock team repaired 0.0%. Only 1 clean cell was broken in total, so the note column is missed repairs and not broken cells. The note rule in both prompts says to trim the ends and remove curly quotation marks and to keep the wording as it is, and the sample rows show plain notes, so the model had no example of a note that needed fixing. A targeted rewrite of the note rule, with one worked example, is the change to test [VERIFIED: local file fight-card.md] |
| E11 | The note rule is too timid, and saying exactly what a dirty note is, with one worked example, makes the model repair the note column without touching anything else | Apply P4: rewrite the note rule in `prompts/conservative-clean.md` and `prompts/conservative-check.md` so it names the two dirty shapes, says that a quoted note is malformed even when the words inside are right, and shows the quoted note “auto-pay” becoming auto-pay. Nothing else in either prompt changes | A note repair rate above 0.0%, the same or fewer clean cells broken, and a net repair at or above 63.9%; the risk is a model that now edits notes that were already fine | `SEED=12345 ROWS=20 make fight`, then `uv run fight.py compare runs/20261127T111920839921Z runs/<new-run>` | RAN, run directory `runs/20261127T174758009242Z`: the note column went from 0.0% to 100.0% repair, clean cells broken from 1 to 0, dirty cells fixed from 24 of 36 to 25 of 36, net repair from 63.9% to 69.4%, cells exactly right from 87.0% to 89.0%. The stock side of the same fight scored 55.6%, so the delta was +13.8 points against +13.9 before. The caveat is that this fight lost two requests: one clean request died with a gateway 502 after 298.4 seconds and one check request with the referee's own 1800 second read timeout after 1808.7 seconds, which left 10 rows as they were. The team sha256 is now `00d1b212c177` and the prompt bytes 8521, so this card does not match the files of the previous run [VERIFIED: local file fight-card.md] |
| E12 | The two lost requests in E11 are a machine problem rather than a prompt problem, and raising the referee's timeout removes one of them | Raise `TIMEOUT_SECONDS` in `.env` from 1800 to 3600, change nothing else, and run the scored configuration `SEED=12345 ROWS=50 PRESET=medium` | A card with no failed requests, and a delta against the stock team at the scored 50 rows; the risk is a second kind of timeout, the gateway's own provider timeout, which cannot be changed from inside the fence because `otari.yml` and `docker-compose.yml` are off limits | `SEED=12345 ROWS=50 PRESET=medium make fight` | RAN, run directory `runs/20261128T052128777857Z`: this team net repair 56.8%, 50 of 81 dirty cells fixed, 4 clean cells broken, 24 requests, 13924.4 request seconds, 0 failed requests, 0 real rows dropped, 0 junk rows kept, 1 row lost or garbled, per column date 75.0%, vendor 47.1%, amount 76.9%, category 50.0%, note 100.0%. The stock side of the same fight scored 23.5% with 22 clean cells broken, 29 rows lost or garbled, 3 junk rows kept and 2 failed requests, so the delta is +33.3 points, but most of the stock's damage is the two requests it lost to gateway timeouts, not the prompts. The first attempt at this run died when WSL was restarted under the machine [VERIFIED: local file fight-card.md] |
| E13 | The amount column is the one column where this team is behind the stock team, and the rule leaves the model guessing about a trailing unit, a missing second decimal and a dropped trailing zero | Rewrite the amount rule in both prompts as three mechanical steps: strip every currency symbol and unit, keep exactly two digits after the decimal point by adding a zero to one digit and dropping the third of three, remove thousands separators, and never touch the digits themselves | An amount repair rate above 76.9% and at least as high as the stock team's 84.6%, with no new broken cells; the risk is a model that now edits an amount that was already right | `SEED=12345 ROWS=20 make fight`, then `uv run fight.py compare runs/20261128T052128777857Z runs/<new-run>` | NOT RUN. The four cells it would chase are named: the amount 1817.65 USD was left as it was, 134.5 was left as it was, 232.4 lost its trailing zero, and 35.35 kept its dollar sign. The stock team got three of those four and missed the fourth [VERIFIED: local file runs/20261128T052128777857Z/fight-card.md] |

## E0, the bring-up before any experiment

| # | Hypothesis | Change | Expected effect | Command | Observed result |
|---|---|---|---|---|---|
| E0 | The environment can run a fight at all | Install Ollama, pull `qwen2.5:3b`, turn on Docker Desktop's WSL integration, start the Otari container | The preflight answers, so a fight can start | `ROWS=20 SEED=12345 uv run fight.py` | FAILED, and the failure is the point: Ollama 0.40.18 served `qwen2.5:3b` on the official digest `357c53fb659c`, the Otari container found the model on the gateway, and then the model load was OOM killed under the 6 GB WSL memory cap. `dmesg`: "Out of memory: Killed process 71803 (llama-server)". The fight stopped at "preflight for model 'qwen2.5:3b' failed: timed out". The cap was raised to 9 GB with 8 GB swap in `%USERPROFILE%\.wslconfig` and the fight has to be rerun after `wsl --shutdown` [VERIFIED: local environment check, 2026-11-26] |

## Prompt changes considered, and the one that was applied

One prompt change has been made and measured: P4, the note rule, which is experiment E11 above. It
was made because a card showed the note column at 0.0% repair for this team against 100.0% for the
stock team, and it moved that column to 100.0% with no new broken cells.

The candidates below have not been applied. Without a measured run, a prompt edit is a guess dressed
as an improvement, so they are recorded as hypotheses with the command that would measure each one.
Every one of them is [ASSUMPTION] until the Observed result column says otherwise, and every one of
them is a change to a file the fence allows, so they can be applied by the human once there is a
card to compare against.

There is a second reason to try P1, P2 and P3 now, and it came out of the scored run rather than out
of the cards. On this machine the gateway gives up on a provider call that takes too long, and the
requests that die are the ones whose prompt took the longest to process. Our prompts are about 2000
tokens against the stock prompts' 1400 to 1600, and prefill on this CPU runs at 2.6 tokens per
second. Cutting the prompt text is therefore both a seconds argument and a reliability argument.
[VERIFIED: local environment check, 2026-11-28]

| # | Hypothesis | Change | Expected effect | Command | Observed result |
|---|---|---|---|---|---|
| P1 | The check prompt does not need the vendor to category list, because the verify stage is handed the clean sample and can read the mapping off it | Delete the "A blank category can be filled from the vendor, using this list: ..." sentence from `prompts/conservative-check.md` | Fewer prompt tokens and slightly less wall clock for the `check` stage, with the same number of clean cells broken; the risk is a blank category that stays blank, which is a missed repair and not a broken cell | `SEED=12345 ROWS=20 make fight`, then `uv run fight.py compare runs/<before> runs/<after>` | NOT RUN. The environment can run it now: the E2 fight used 7792 prompt tokens for the `check` stage, 45.7% of the team's tokens, at 2045.1 seconds [VERIFIED: local file fight-card.md] |
| P2 | The long list of input date formats costs prompt tokens without adding accuracy, because the rule that matters is "output YYYY-MM-DD, year 2026" | Replace the list of six input formats in both prompts with the one-line rule, keeping the day-first form as the one exception | Fewer prompt tokens in both stages; the risk is a date left unfixed, which shows up as a lower date repair rate in the card's per-column line | `SEED=12345 ROWS=20 make fight`, then `uv run fight.py compare runs/<before> runs/<after>` | NOT RUN. The date column is not where this team loses, at 75.0% for both teams, so this one trades seconds for a column that is already working [VERIFIED: local file fight-card.md] |
| P3 | The rubric counts seconds, and the stock prompt does less text work, so a shorter conservative prompt with the same rules scores better on pound for pound | Cut the restated preamble and the repeated "same count, same order" line, keeping the four repair rules and the per-column rules intact | Same net repair and same broken-cell count, fewer prompt tokens and fewer seconds; the risk is a reply that is not a clean JSON array, which shows up as rows lost or garbled | `SEED=12345 ROWS=20 make fight`, then `uv run fight.py compare runs/<before> runs/<after>` | NOT RUN. The measured cost to beat is 17184 prompt tokens and 7597 prompt bytes against the stock prompts' 8008 and 1746, and 4745.1 request seconds against 4367.7 [VERIFIED: local file fight-card.md] |
| P4 | The note column is left alone because both prompts tell the model to keep the wording as it is, and the sample rows it is shown carry no note that needs fixing | Rewrite the note rule in `prompts/conservative-clean.md` and `prompts/conservative-check.md` so it says plainly that a note wrapped in curly quotation marks, or padded with spaces, must come back without the quotation marks and without the padding, with one worked example | A note repair rate above 0.0%, with no new broken cells, and a higher net repair, since the note column held dirty cells that this run did not repair; the risk is a model that rewrites note wording, which the stock team's 100.0% note repair rate shows is easy to get wrong [VERIFIED: local file fight-card.md] | `SEED=12345 ROWS=20 make fight`, then `uv run fight.py compare runs/<before> runs/<after>` | RAN as experiment E11. The note column went from 0.0% to 100.0% repair, clean cells broken from 1 to 0, net repair from 63.9% to 69.4% [VERIFIED: local file fight-card.md] |

The order to try them is P4, then P1, then P3, then P2. P4 comes first because the card measured
the gap: this team's note column scored 0.0% repair while the stock team's scored 100.0%, so there
are dirty cells on the table that no rule of ours is reaching. P1 is next, because it removes
reference text from the stage that already sees the clean sample. P2 comes last, because it is the
only one that touches a rule a dirty cell depends on, and the date column is at 75.0% for both
teams already. [VERIFIED: local file fightnight/pipeline.py] The verify stage is the one that gets
the clean sample appended to its system prompt, and the map stage is the one that gets `{sample}`
replaced in its prompt file.

What makes these worth trying is a measurement, not a hunch. The prompt files are 3740 and 3855
characters, against 1140 and 604 for the stock prompts, and the referee's clean sample adds 1097
characters to every request. [VERIFIED: local file prompts/conservative-clean.md] On a CPU-only
machine, where this one measured 2.6 tokens per second of prefill, that difference is several
minutes of wall clock on every single request, and the rubric counts seconds. The card's "Where the
work went" table gives the prompt tokens per stage, so the token side of this is measurable too.
[VERIFIED: local environment check, 2026-11-27]

## How to fill this in

1. Run the command in column four from the project root.
2. Open `fight-card.md` in the project root and read the stage table and the per-column repair
   rates.
3. Copy the exact numbers into the Observed result column, including the seed and the row count.
4. Never write an expected number into the Observed result column. If a run fails, write what
   failed.

The run directories live in `runs/<timestamp>/`, so the before and after directories for the
compare command are the ones the previous runs wrote.

E1 and E2 have to use the same seed, row count and preset, or the compare command stops with
"Datasets differ; rerun with the same SEED, PRESET and ROWS before comparing." The starter team
that shipped with the kit is still in the git history as `git show HEAD:team.yml`, in case a run
against the shipped starter on the stock prompts is wanted as well. [VERIFIED: local file
fightnight/runs.py]

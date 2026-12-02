# DEMO: the three-minute recording script

One screen recording, at most three minutes, your own voice, no AI-generated video. Every shot
below has the exact command to run on screen, what to say, and where each number comes from. The
numbers are already on the cards in `evidence/`, so nothing has to be re-run to record this, and
the fight does not have to be running while you record.

`make` is not installed on this laptop, so every command here is `uv run fight.py` or a plain
shell command. [VERIFIED: local environment check, 2026-11-30]

Total length 3:00. The cut points are below. Record the shots in order; if you are short on time,
drop shot 2 (the team file) and shot 8 (the close), never shot 3, 4 or 5, which carry the result.

## If you are trimming the 4:38 upload instead of re-recording

The uploaded cut runs 4:38 and the rule is "up to 3 minutes", so 98 seconds have to come out. The
submission asks for `make fight` running; `make` is not installed on this laptop, so the scored
fights were run as `TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 uv run fight.py`, the same
script the Makefile calls. The console output of the three scored fights is in
`evidence/fight-stdout-seed-12345.log`, `evidence/fight-stdout-seed-67890.log` and
`evidence/fight-stdout-seed-31337.log`, so the fight can be shown as its own output, which is what
the requirement asks for:

```
head -8 evidence/fight-stdout-seed-12345.log
grep -E "net repair|saved run" evidence/fight-stdout-seed-12345.log
```

Cut list for the existing upload, in this order, until the running time is 3:00 or less:

| what | how much | why |
|---|---|---|
| the opening shot (`ls`) | 15 s | the repo and the entry are already in the README |
| the `team.yml` shot | 25 s | keep 5 s of it and point at `model`, `batch: 5` and the two stage names |
| the pauses and the typing waits | 30-40 s | cut them tight |
| the friction-log narration | 15 s | keep the 502 line and the battery sentence, drop the walk-through |
| the close | 10 s | keep the two other seed cards and the range sentence |

Keep, in this order: the fight output above (10 s), the seed 12345 card and the +25.9 (25 s), the
two per-column tables (20 s), the ablation, one stage against two (25 s), `check-card` printing
PASS (15 s), the friction log with the 502 and the power fix (25 s), and the close (10 s). That is
about 2:55, and it shows everything the submission asks the video to show.

| Shot | Time | What is on screen | Where the numbers come from |
|---|---|---|---|
| 1 | 0:00-0:15 | the repo root, `ls` | - |
| 2 | 0:15-0:40 | `team.yml` and the two prompt files | `team.yml`, `prompts/conservative-clean.md` |
| 3 | 0:40-1:05 | the headline of the seed 12345 card | `evidence/fight-card-seed-12345-2stage.md` |
| 4 | 1:05-1:30 | the two per-column repair tables | the same two cards, "Repair rate per column" lines |
| 5 | 1:30-1:55 | the E7 ablation card and the two-stage card side by side | `evidence/fight-card-seed-12345-1stage-ablation.md` and `evidence/fight-card-seed-12345-2stage.md` |
| 6 | 1:55-2:10 | `uv run fight.py check-card` printing PASS | `evidence/*.json` |
| 7 | 2:10-2:40 | the friction log: the 502 lines and the power fix | `docs/AUDIT.md`, and the local `runs/` logs |
| 8 | 2:40-3:00 | the second seed card, the third seed card and the close | `evidence/fight-card-seed-67890-2stage.md`, `evidence/fight-card-seed-31337-2stage-insurance.md` |

---

## Shot 1, 0:00 to 0:15: what this is

On screen:

```
ls
```

Narration: "This is the Otari Fight Night entry. Two teams of local models, one deliberately
messed-up CSV, one gateway. The stock team is the baseline everybody is measured against, and this
is mine: same model, same architecture, different prompts. I am going to show you the card, the
per-column numbers, the ablation that proves the second stage earns its place, and the one thing
that broke two of my cards before I found it."

## Shot 2, 0:15 to 0:40: the team file and the prompt idea

On screen:

```
cat team.yml
```

Then, briefly, the first eight lines of `prompts/conservative-clean.md`.

Narration: "The architecture is the starter's, unchanged: one local model, a map stage named
`clean`, a verify stage named `check`, batches of 5. I did not add a second model and I did not add
a vote, because a vote triples the clock and the rubric counts seconds. The change is the prompt.
The stock prompt says clean the rows. Mine says repair them minimally: copy every cell that is
already valid verbatim, rewrite only what is clearly malformed, and if you are not sure, leave it
alone, because a broken clean cell cancels a dirty cell you fixed, one for one."

Point at `model: qwen2.5:3b`, `batch: 5` and the two stage names while you say it.

## Shot 3, 0:40 to 1:05: the headline card

On screen:

```
head -3 evidence/fight-card-seed-12345-2stage.md
```

Then scroll to the "Stock vs your team" table so the `Net repair`, `Problems fixed`,
`Clean cells broken`, `Failed requests` and `Requests served locally` rows are visible.

Narration: "This is the card for the scored configuration, 50 rows, preset medium, seed 12345. My
team: 50.6% net repair, 48 of 81 dirty cells fixed, 7 clean cells broken, 24 requests, zero failed
requests. The stock team on the same file, in the same fight: 24.7%, 24 clean cells broken. That is
+25.9 points. And the row that matters most for eligibility is at the bottom of that table:
requests served locally, 100%."

## Shot 4, 1:05 to 1:30: the two per-column tables

On screen:

```
grep "Repair rate per column" evidence/fight-card-seed-12345-2stage.md evidence/fight-card-seed-67890-2stage.md
```

Narration: "Repair rate per column, so you can see where the work is. Seed 12345, stock against
mine: date 80.0% against 75.0%, vendor 29.4% against 41.2%, amount 53.8% against 69.2%, category
46.4% against 50.0%, note 100.0% against 100.0%. Seed 67890: date 88.2% against 88.2%, vendor 0.0%
against 23.1%, amount 90.0% against 100.0%, category 31.6% against 52.6%, note 60.0% against 60.0%.
The pattern is the same on both seeds: the conservative prompts win on vendor and category, the
stock prompts win on date, and the note column needed one rule rewritten."

## Shot 5, 1:30 to 1:55: the ablation, what the check stage bought

On screen, two windows or two commands:

```
head -3 evidence/fight-card-seed-12345-1stage-ablation.md
head -3 evidence/fight-card-seed-12345-2stage.md
```

Narration: "I did not assume the second stage earns its place, so I removed it and ran the same
seed and the same file again. `team-ablation.yml` is the team without the `check` stage. One
stage: 32.1% net repair, 33 of 81 fixed, 7 broken, 12 requests, 2611.8 seconds, and the stock
team on that fight was 28.4%, so +3.7 points, which is the size of the stock team's own run to run
spread. Two stages: 50.6%, 48 of 81 fixed, 7 broken, 24 requests, 6466.4 seconds, +25.9 points.
So the check stage buys 15 more fixed cells and no more broken cells, for two and a half times the
seconds and the same 1.93 GB of weights. That is the receipt for the architecture."

## Shot 6, 1:55 to 2:10: the receipt that the card is legitimate

On screen:

```
uv run fight.py check-card evidence/fight-card-seed-12345-2stage.json
uv run fight.py check-card evidence/fight-card-seed-67890-2stage.json
```

Narration: "And this is the organizers' own check, on both submitted cards. It verifies the referee
commit is on main, that the hashes match, that every request was local, that the dataset is the
scored size, and that no prompt carries the answer key. Exit code 0, PASS. It is not a score:
they rerun the team themselves on a 16 GB machine on a seed they roll when submissions close."

## Shot 7, 2:10 to 2:40: the friction log

On screen, first the error line out of the local fight log, if you still have the run directory:

```
grep -m2 "502 from Otari" runs/20261128T155020358454Z/fight-log.jsonl
```

If that directory is gone, open `docs/AUDIT.md` at "The organizer gate" instead, where the same
lines are quoted.

Then on screen:

```
powershell.exe -NoProfile -Command "powercfg /query SCHEME_CURRENT SUB_SLEEP STANDBYIDLE"
```

Narration: "The part that cost me two cards. The gateway answers `HTTP 502 from Otari for
'ollama:qwen2.5:3b': {\"detail\":\"LLM provider error\"}`, once
`{\"detail\":\"The gateway could not connect to the provider\"}`, after 53 to 2472 seconds per
request, and I assumed it was the gateway's timeout. It was the laptop: the AC power plan already
had every timer at zero, but the battery plan slept after 900 seconds and the machine was on
battery. When the host sleeps, the gateway loses the provider connection. Twelve requests died that
way across three fights, ten of them stock-team requests with 10 rows per batch, which is why the
stock team looked so bad on my first two cards. The fix was `powercfg`, not a prompt: the battery
timers to zero, the charger in, and three fights in a row ran with zero failed requests on either
side."

## Shot 8, 2:40 to 3:00: the second seed, the third seed, and the close

On screen:

```
head -3 evidence/fight-card-seed-67890-2stage.md
head -3 evidence/fight-card-seed-31337-2stage-insurance.md
```

Narration: "The second seed, 67890, same configuration: 63.8% against the stock team's 49.3%, so
+14.5 points, zero failed requests, 100% local. And a third seed, 31337, which I fought after the
two submission cards were already in place: 74.7% against 69.0%, +5.7 points. That third one is the
least flattering, because the stock team is much stronger on that file, so the honest number is a
range: ahead on every seed I tried, by between 5.7 and 25.9 points. Three cards, all passing the
organizers' own check. The repo has the cards, the request logs and the full experiment log, and
the team file on main hashes to the sha256 printed on every card, so they can rerun exactly this.
The video link, the repo link and my email go in the DoraHacks form. Thanks."

---

## Checklist before you record

- The card on screen is from a real run, with the seed and row count visible.
- The voice says the numbers that are on screen. Do not claim a delta you cannot show, and do not
  say you won anything: the organizers rerun on their own seed and their own machine.
- The video is under 3 minutes, has audio, and is a screen recording without AI-generated content.
- The link goes in `SUBMISSION.md` section 4, and the repo link and the filled in `SUBMISSION.md`
  go to the DoraHacks form.

## If you want a live fight in the video instead of the cards

It is optional and it is slow: a 20-row fight took about two and a half hours on this CPU-only
laptop, and the machine has to be on AC the whole time. If you do it, this is the command, and it
has to run in a second window while you talk over the cards:

```
ROWS=20 SEED=12345 uv run fight.py
```

The fight prints two lines that matter: the net repair for each team, and the clean cells each one
broke. [VERIFIED: local environment check, 2026-11-30]

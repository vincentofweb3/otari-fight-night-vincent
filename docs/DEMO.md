# DEMO: 3-minute script

The official submission requires a demo video: a link to a screen recording of up to 3 minutes,
with your voice, showing `make fight` running, the fight card, and what you changed in `team.yml`
and why. The DoraHacks event page also says the video cannot use AI, so this is a screen recording
of your own terminal and editor with your own voice. Record it on the same machine as the run, so
the card on screen is the card you are talking about.

Setup before you press record: one terminal at the project root, one editor window with
`team.yml` and the two prompt files open, screen recording at 1920x1080, microphone on. Keep the
fight visible, do not cut to a finished card.

Total length 3:00. The timings below are the cut points.

## 0:00 to 0:20, what this is

On screen: the terminal at the project root, `README.md` scrolled to the challenge paragraph.

Commands, typed live:

```
make fight
```

Narration: "This is Mozilla's Otari Fight Night. The referee generates one deliberately awful
CSV, runs the fixed stock team on it, then runs my team on the same file on the same machine, and
grades both. The score is net repair: dirty cells fixed minus clean cells broken, over the dirty
cells. So the cheapest way to win is not to rewrite the file. It is to not break the cells that
were already right. My team is called conservative-local, and that is the entire idea."

## 0:20 to 0:50, the team file

On screen: `team.yml`, then the diff against the starter.

Commands:

```
git diff -- team.yml
```

Narration: "The architecture is the starter's, unchanged: one local model, a map stage named
`clean`, a verify stage named `check`, batches of 5. I did not add a second model and I did not
add a vote, because a vote triples the clock and the rubric counts seconds. The only change in
this file is the name and the two prompt paths. The stock prompts are still in the repo, untouched,
so the baseline stays readable."

Point at the two stages while you say it: `qwen2.5:3b`, batch 5, both stages.

## 0:50 to 1:25, the prompt idea

On screen: `prompts/conservative-clean.md` open, then `prompts/clean.md` side by side.

Commands:

```
git status --short
```

Narration: "Here is the actual change. The old prompt says clean the rows. The new prompt says
repair them, minimally. Four rules do the work. One: copy every cell that is already valid
verbatim, character for character. Two: rewrite a cell only when it is clearly malformed. Three:
if you are not sure, leave it alone, because leaving a questionable cell unchanged is better than
guessing. Four: never change an id, never invent a row, never reorder. The rules are spelled out
for each column: the date formats and the fixed year, amounts as plain numbers with two decimals,
the eight categories with their synonyms, the vendor to category list, note trimming, and the
amount and category swap. The verify stage uses the same contract, with one addition: flag a
cell you cannot fix with confidence instead of guessing at it."

The one rule that was rewritten after measuring: the note rule. The first card showed the note
column at zero percent repair for my team while the stock team had it at a hundred percent, because
the rule read like permission to leave a note alone. It now names the two dirty shapes and shows one
worked example, and the note column came back at a hundred percent. [VERIFIED: local file
fight-card.md]

## 1:25 to 2:15, the fight

On screen: the terminal, the fight running. Let the output scroll. Point at the two stage lines.

Commands:

```
ROWS=20 make fight
```

Narration: "Here is the fight. The stock team runs first, then mine, on the same generated file.
Two lines matter: the net repair for each team, and the clean cells each one broke. Watch the
second number. On the two seeds I submitted, my team scored 50.6% and 63.8% and broke seven and
zero clean cells, against the stock team's 24.7% and 49.3% with 24 and two broken. Neither side
lost a request on those two cards, so the delta is the prompts and not a machine that fell over.
The stage table further down the card shows how the time split between the two stages, and the
`clean` and `check` rows show whether the verify stage did anything at all."

## 2:15 to 2:45, the card

On screen: `fight-card.md`, scrolled to the stock versus yours table.

Commands:

```
uv run fight.py compare runs/<before> runs/<after>
```

Narration: "This is the card. Net repair for stock against net repair for mine, with the delta in
bold. Then problems fixed, clean cells broken, seconds, requests, model weights loaded, net repair
per GB. Then requests served locally, 100 percent: every request went to the local Ollama behind
Otari. The integrity section shows the official stock sha256, 13571dac3037, and a clean
answer-key check. And here is the compare command, which puts two runs side by side: change in
net repair, broken cells, time, requests and tokens."

## 2:45 to 3:00, what changed and what is next

On screen: `team-ablation.yml` next to `team.yml`, then back to the card.

Commands:

```
SEED=12345 ROWS=50 make fight
```

Narration: "To recap: same models, same batch size, new prompts that ask for the smallest possible
edit, and one rule rewritten after the first card showed a column that was never being repaired.
The scored runs are 50 rows on two seeds, because the organizers rerun on a seed nobody has seen.
And I did not assume the second stage earns its place: this file is the team without the verify
stage, and on the same seed and the same file it scored 32.1% against the stock team's 28.4%, so
one stage is worth about three points while two stages are worth twenty-six. The experiments log
in `docs` has the rest: the amount rule made mechanical and the prompt trims. Thanks."

## Checklist before you submit the video

- The card on screen is from a real run, with the seed and row count visible.
- The voice says the numbers that are on screen. Do not claim a delta you cannot show.
- The video is under 3 minutes, has audio, and is a screen recording without AI-generated content.
- The link goes in `SUBMISSION.md` section 4, and the repo link and the filled in `SUBMISSION.md`
  go to the DoraHacks form.

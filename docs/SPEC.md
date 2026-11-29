# SPEC: conservative-local

## Goal

Beat the stock team on net repair, with a pipeline that is 100% local, uses one model, and never
trades a broken clean cell for a fixed dirty cell.

Net repair is `(dirty cells fixed - clean cells broken) / dirty cells`. Both terms come from the
same denominator, so one broken clean cell cancels one fixed dirty cell. The design target is
therefore not "cleanest output" but "most dirty cells fixed, fewest clean cells broken".

## Pipeline

Same architecture as the starter, same model, same batch size, new prompts.

| Stage | Type | Model | Batch | Prompt |
|---|---|---|---|---|
| `clean` | map | `qwen2.5:3b` | 5 | `prompts/conservative-clean.md` |
| `check` | verify | `qwen2.5:3b` | 5 | `prompts/conservative-check.md` |

One local model, one pair of stage types, no vote, no route, no new weights, no second model. The
team loads the same 1.93 GB of weights as the stock team, so it fits in 16 GB with room to spare
(the stock team and this team load the same single model).

Rows flow through `clean` in batches of 5, then through `check` in batches of 5. The referee reads
the last JSON array in each reply, matches rows to the rows it sent by id, and applies each
answer to the matching row. A row the model does not answer, or answers in a way that cannot be
matched, stays exactly as it was and counts as unparsed.

## Stage-by-stage behavior

### `clean` (map, `prompts/conservative-clean.md`)

- Receives 5 rows at a time as JSON objects with the keys `id`, `date`, `vendor`, `amount`,
  `category`, `note`, plus 20 clean reference rows in the system prompt.
- The prompt asks for minimal repair. A cell that already satisfies its rule is copied verbatim;
  only a cell that is clearly malformed is rewritten. A cell the model is unsure about is left
  unchanged, because guessing breaks a clean cell and an unchanged dirty cell only costs the same
  repair credit it was never going to earn.
- Canonical forms given to the model: dates as `YYYY-MM-DD` in the fixed year 2026, with the seven
  input formats listed; amounts as a plain number with two decimals; categories as exactly one of
  the eight allowed values, with the full synonym list and the vendor to category list; vendors in
  Title Case with single spaces; notes trimmed of edge spaces and curly quotes but otherwise
  unchanged.
- Amount and category swapped in a row are swapped back and then checked against their rules.
- The prompt states that leaving a questionable cell unchanged is better than guessing.
- Junk rows, meaning rows whose id is empty, and redundant second copies of an id already in the
  same batch, may be marked `"drop": true`. Every other row is returned.

### `check` (verify, `prompts/conservative-check.md`)

- Receives the rows the `clean` stage returned, in batches of 5, with the referee's clean
  reference sample appended to the system prompt by the verify stage itself.
- Applies the same minimal-repair contract: valid cells verbatim, clearly malformed cells
  rewritten, questionable cells left alone.
- Adds a `flag` key for a cell that is still clearly malformed and cannot be fixed with confidence.
  The team file sets no `retry`, so a flagged row is recorded and stripped, not re-sent; this keeps
  the second pass from re-editing rows that the first pass already handled.
- The same drop rules apply: empty-id junk and a redundant second copy of an id already in the
  batch.

## Invariants

These hold for every run and are the reason the team cannot score below the stock baseline by much:

1. One model, `qwen2.5:3b`, on its stock Ollama digest. No retagging, no new weights, no vote, no
   second model. The model weights loaded are the same as the stock team's.
2. 100% of requests are served by the local Ollama behind Otari. The team file names no hosted
   model, and no model name contains `cloud`.
3. The referee never lets a model change an id. Even a reply that renames an id is applied to the
   row it was sent, with the id restored.
4. The referee honors a `"drop": true` only for an empty-id junk row or for a duplicate id whose
   other copy is still present. A drop of a real row is refused and counted on the card. The
   prompts therefore never depend on the model being able to delete real data.
5. Both prompts return the same number of rows in the same order, as a JSON array with the same
   keys and no extra keys. A reply that cannot be parsed or matched leaves the rows untouched, so a
   bad reply costs time, not correctness.
6. No prompt carries a golden row or a dataset id. The prompts carry public schema knowledge only:
   the vendor list, the vendor to category map, the category synonyms, the date formats and the
   fixed year.
7. The stock baseline stays readable: `prompts/clean.md` and `prompts/check.md` are untouched, and
   `teams/stock.yml` and `teams/stock/` are untouched.

## How net repair is affected

- Each dirty cell fixed adds `1 / dirty cells` to the score. Each clean cell broken subtracts the
  same. The conservative wording is aimed squarely at the second term: "copy valid cells
  verbatim", "rewrite only what is clearly malformed", "leaving a questionable cell unchanged is
  better than guessing".
- A dropped real row is charged a full row of broken cells, and a junk row that is kept is charged
  the same. So the pipeline drops empty-id junk, which is free upside, and never drops a row with
  an id.
- A duplicated id left in the output scores none of that row's repairs: the grader compares only a
  single copy per id. Dropping the redundant second copy of a duplicated id therefore cannot break
  a clean cell and can recover the repairs of that row, which is why the prompts allow exactly that
  one drop besides empty-id junk.
- The two stages are not redundant. `clean` does the bulk repair on raw corruptions; `check` reads
  the rows with the clean sample in view and catches what the first pass left, for example a
  category that is still a synonym. The card's stage table shows how much work each stage did, and
  the experiments below measure whether the second stage earns its seconds.

## Out of scope

- No new model, no second model, no vote, no route, no custom stage type. The fence says votes
  triple the clock, and the rubric counts seconds.
- No retagged weights, no custom Modelfile, no hosted model, no request outside the local gateway.
- No edits to the referee, the grader, the stock team, `otari.yml`, `docker-compose.yml`, `tests/`
  or `data/`.
- No prompt that carries a golden row or a dataset id, and no prompt file under `data/`.
- No claim in `SUBMISSION.md` that a number was measured. Every measured number belongs on the
  fight card the human pastes in.

## Risks

1. The prompts are longer than the stock ones, because they carry the vendor list, the synonym
   list and the rule text. Longer prompts cost prompt tokens and seconds, and the rubric counts
   seconds. Measure with the card's stage table before and after.
2. A conservative prompt can under-fix. A cell the model calls "questionable" stays dirty, which is
   the same cost as a wrong guess only if the guess would have broken a clean cell. If a column's
   repair rate collapses, the wording for that column is too timid.
3. The model may still normalize a valid cell that it believes has a better form, for example
   rewriting a note in its own words. The "verbatim" rule and the "do not rewrite a valid note in
   your own words" rule are the defence, but only a measured run shows whether a 3B model obeys
   them.
4. The duplicate-drop rule keeps whichever copy the model decides to keep. For a near-duplicate
   with a typo in the vendor, the wrong copy may survive. The cost is a missed repair, never a
   broken clean cell.
5. The scoring seed is never published. The top entries are rerun by the organizers on a 16 GB
   machine, so a delta measured on one seed may not hold on another.
6. Docker and Ollama are not available in the environment where this file was written, so none of
   these claims is measured yet. The experiments in `docs/EXPERIMENTS.md` are the plan to measure
   them; `docs/AUDIT.md` lists what is still unverified.

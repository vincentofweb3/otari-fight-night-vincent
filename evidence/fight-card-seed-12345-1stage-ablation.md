# Fight card: Otari Fight Night

**conservative-local-clean-only** beat the stock team by **+3.7 points**: net repair 32.1% vs 28.4% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-11-29T23:56:16+00:00.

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
| Team file | `teams/stock.yml` | `team-ablation.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 28.4% | **32.1%** (+3.7) |
| Problems fixed | 44 / 81 | 33 / 81 |
| Clean cells broken | 21 | 7 |
| Cells exactly right (reference) | 78.1% | 72.9% |
| Duplicates kept | 0 | 5 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 1 |
| Rows a model lost or garbled (kept as-is) | 8 | 1 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 35 | 18 |
| Request seconds (including failures) | 5833.7 | 2611.8 |
| Requests | 12 | 12 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 14.7 | 16.6 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 70.0%, vendor 35.3%, amount 92.3%, category 39.3%, note 33.3%

Repair rate per column, yours: date 50.0%, vendor 17.6%, amount 46.2%, category 39.3%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 12 |
| Errors | 0 | 0 |
| Prompt tokens | 17575 | 24037 |
| Completion tokens | 6597 | 3489 |
| Avg gateway latency (ms) | 484632 | 215794 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 12 | 58 | 2611.8 | 1 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 24037 | 3489 | 100.0% | 100.0% | ollama: 12 |

Most request time: **clean** (100.0%). Most tokens: **clean** (100.0%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.24.20.19:11434`
- Prompt bytes: stock 1746, yours 4203
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team-ablation.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `7889388ad4ce`, stock `13571dac3037`.

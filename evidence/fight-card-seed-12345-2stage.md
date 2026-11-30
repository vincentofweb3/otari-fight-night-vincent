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

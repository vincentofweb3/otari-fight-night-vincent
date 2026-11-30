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

# Fight card: Otari Fight Night

A **draw**: net repair 58.6% vs 58.6% on 50 rows (54 messy, 87 problems), preset `medium`. Generated 2026-12-01T07:17:54+00:00.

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
| Team file | `teams/stock.yml` | `teams/stock.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 58.6% | **58.6%** (+0.0) |
| Problems fixed | 53 / 87 | 52 / 87 |
| Clean cells broken | 2 | 1 |
| Cells exactly right (reference) | 85.6% | 85.6% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 6 | 21 |
| Failed requests (timeouts, gateway errors) | 0 | 2 |
| Real rows a model tried to delete (refused) | 43 | 43 |
| Request seconds (including failures) | 3510.0 | 3534.1 |
| Requests | 12 | 12 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 30.4 | 30.4 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 81.8%, vendor 38.1%, amount 81.2%, category 41.7%, note 100.0%

Repair rate per column, yours: date 59.1%, vendor 38.1%, amount 93.8%, category 54.2%, note 75.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 12 |
| Errors | 0 | 2 |
| Prompt tokens | 17118 | 14035 |
| Completion tokens | 6020 | 5172 |
| Avg gateway latency (ms) | 292308 | 293666 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 6 | 54 | 1269.6 | 20 | 2 |
| check | qwen2.5:3b | 6 | 53 | 2264.5 | 1 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 5898 | 1932 | 40.8% | 35.9% | ollama: 4, unknown: 2 |
| check | 8137 | 3240 | 59.2% | 64.1% | ollama: 6 |

Most request time: **check** (64.1%). Most tokens: **check** (59.2%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.24.20.19:11434`
- Prompt bytes: stock 1746, yours 1746
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=teams/stock.yml SEED=31337 PRESET=medium ROWS=50 make fight`. Messy file sha256 `3af8414a628a`. Team file sha256 `13571dac3037`, stock `13571dac3037`.

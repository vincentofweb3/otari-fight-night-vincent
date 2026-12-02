# Fight card: Otari Fight Night

**stock** beat the stock team by **+2.3 points**: net repair 62.1% vs 59.8% on 50 rows (54 messy, 87 problems), preset `medium`. Generated 2026-12-01T09:19:24+00:00.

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
| Team file | `teams/stock.yml` | `teams/stock.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 59.8% | **62.1%** (+2.3) |
| Problems fixed | 54 / 87 | 55 / 87 |
| Clean cells broken | 2 | 1 |
| Cells exactly right (reference) | 86.0% | 86.8% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 10 | 3 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 45 | 43 |
| Request seconds (including failures) | 3380.0 | 3155.2 |
| Requests | 12 | 12 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 31.0 | 32.2 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 77.3%, vendor 33.3%, amount 93.8%, category 50.0%, note 75.0%

Repair rate per column, yours: date 77.3%, vendor 38.1%, amount 93.8%, category 50.0%, note 75.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 12 |
| Errors | 0 | 0 |
| Prompt tokens | 17117 | 17115 |
| Completion tokens | 6400 | 6186 |
| Avg gateway latency (ms) | 281328 | 262792 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 6 | 54 | 1517.3 | 0 | 0 |
| check | qwen2.5:3b | 6 | 52 | 1637.9 | 3 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 9043 | 3112 | 52.2% | 48.1% | ollama: 6 |
| check | 8072 | 3074 | 47.8% | 51.9% | ollama: 6 |

Most request time: **check** (51.9%). Most tokens: **clean** (52.2%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.24.20.19:11434`
- Prompt bytes: stock 1746, yours 1746
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=teams/stock.yml SEED=31337 PRESET=medium ROWS=50 make fight`. Messy file sha256 `3af8414a628a`. Team file sha256 `13571dac3037`, stock `13571dac3037`.

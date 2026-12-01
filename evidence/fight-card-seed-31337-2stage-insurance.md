# Fight card: Otari Fight Night

**conservative-local** beat the stock team by **+5.7 points**: net repair 74.7% vs 69.0% on 50 rows (54 messy, 87 problems), preset `medium`. Generated 2026-12-01T04:33:28+00:00.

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
| Net repair | 69.0% | **74.7%** (+5.7) |
| Problems fixed | 61 / 87 | 68 / 87 |
| Clean cells broken | 1 | 3 |
| Cells exactly right (reference) | 89.2% | 91.2% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 1 | 1 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 44 | 40 |
| Request seconds (including failures) | 14454.4 | 10098.7 |
| Requests | 12 | 22 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 35.8 | 38.7 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 77.3%, vendor 52.4%, amount 93.8%, category 58.3%, note 100.0%

Repair rate per column, yours: date 86.4%, vendor 61.9%, amount 81.2%, category 79.2%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 22 |
| Errors | 0 | 0 |
| Prompt tokens | 17144 | 44448 |
| Completion tokens | 6453 | 6401 |
| Avg gateway latency (ms) | 1201465 | 458458 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 11 | 54 | 5417.8 | 0 | 0 |
| check | qwen2.5:3b | 11 | 51 | 4680.9 | 1 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 22129 | 3343 | 50.1% | 53.6% | ollama: 11 |
| check | 22319 | 3058 | 49.9% | 46.4% | ollama: 11 |

Most request time: **clean** (53.6%). Most tokens: **clean** (50.1%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.24.20.19:11434`
- Prompt bytes: stock 1746, yours 8521
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=31337 PRESET=medium ROWS=50 make fight`. Messy file sha256 `3af8414a628a`. Team file sha256 `00d1b212c177`, stock `13571dac3037`.

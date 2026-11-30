# EchoCanvas Automated Benchmark Eval Report

> Generated exclusively from live model execution via `eval/run_eval.py --mode live` (zero synthetic or placeholder metrics per `[BIZ-03]`).

## 1. Execution Configuration

- **Executed At (UTC)**: `2026-11-30T09:12:39+00:00`
- **Benchmark Dataset**: `eval/datasets/benchmark_stories.json` (`15` stories across 4 stress categories)
- **LLM Planner / Rewriter**: `deepseek-v4.1-flash`
- **Vision Generator**: `Kwai-Kolors/Kolors` (`provider=siliconflow`)
- **VLM QA & Judge**: `deepseek-v4.1-flash`

## 2. Aggregate Comparison (Baseline vs EchoCanvas)

| Metric | Stateless Baseline | EchoCanvas (Layered Memory + VLM QA) | Delta |
| :--- | ---: | ---: | ---: |
| **Character Consistency (0–10)** | 4.97 | **5.30** | +0.33 |
| **Prop & Scene Continuity (0–10)** | 5.10 | **5.03** | -0.07 |
| **Script Adherence (0–10)** | 5.10 | **5.00** | -0.10 |
| **Overall Score (0–10)** | 5.02 | **4.93** | -0.09 |

### Operational & Win-Rate Summary

- **Head-to-Head Outcome (VLM-as-a-Judge)**: EchoCanvas Won **7/15** (`46.7%`), Tie **0/15**, Baseline Won **8/15**
- **EchoCanvas Story Latency**: P50 `235.4s` (`235405 ms`) | P95 `298.1s` (`298063 ms`)
- **EchoCanvas Avg VLM QA Attempts / Frame**: `1.97` (hard cap `<= 3` total = 1 initial + 2 retries)
- **EchoCanvas Avg Tokens / Story (LLM + VLM)**: `31708` tokens
- **EchoCanvas Avg Estimated Ledger Cost / Story**: `$0.2567` (gateway nominal ledger estimate; upstream `Kwai-Kolors/Kolors` on `siliconflow` is free-tier)

## 3. Breakdown by Narrative Stress Category

| Category | Stories | Baseline Avg | EchoCanvas Avg | Delta | EchoCanvas Wins |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `dual_dialogue` | 4 | 4.33 | **4.58** | +0.25 | 2/4 |
| `lighting_weather_shift` | 3 | 5.17 | **5.27** | +0.10 | 2/3 |
| `prop_state_transition` | 4 | 5.88 | **4.38** | -1.50 | 0/4 |
| `single_protagonist` | 4 | 4.75 | **5.58** | +0.83 | 3/4 |

## 4. Per-Story Results

| Story ID | Category | Frames | Baseline | EchoCanvas | Winner | Latency (s) | Ledger Cost (USD) |
| :--- | :--- | ---: | ---: | ---: | :--- | ---: | ---: |
| `S01` | `single_protagonist` | 4 | 3.00 | **7.00** | `echocanvas` | 213.5s | $0.2455 |
| `S02` | `single_protagonist` | 4 | 4.00 | **4.30** | `echocanvas` | 232.8s | $0.2458 |
| `S03` | `single_protagonist` | 4 | 5.50 | **6.50** | `echocanvas` | 197.8s | $0.2456 |
| `S04` | `single_protagonist` | 4 | 6.50 | **4.50** | `baseline` | 215.8s | $0.2462 |
| `S05` | `dual_dialogue` | 4 | 5.00 | **3.50** | `baseline` | 235.4s | $0.2474 |
| `S06` | `dual_dialogue` | 4 | 4.30 | **5.80** | `echocanvas` | 302.4s | $0.2479 |
| `S07` | `dual_dialogue` | 5 | 3.00 | **6.00** | `echocanvas` | 298.1s | $0.3082 |
| `S08` | `dual_dialogue` | 4 | 5.00 | **3.00** | `baseline` | 219.6s | $0.2465 |
| `S09` | `prop_state_transition` | 5 | 5.50 | **5.00** | `baseline` | 295.0s | $0.3078 |
| `S10` | `prop_state_transition` | 4 | 8.00 | **4.50** | `baseline` | 241.9s | $0.2470 |
| `S11` | `prop_state_transition` | 5 | 5.00 | **4.00** | `baseline` | 231.6s | $0.3072 |
| `S12` | `prop_state_transition` | 4 | 5.00 | **4.00** | `baseline` | 290.0s | $0.2475 |
| `S13` | `lighting_weather_shift` | 4 | 5.00 | **3.00** | `baseline` | 239.7s | $0.2759 |
| `S14` | `lighting_weather_shift` | 4 | 3.50 | **4.00** | `echocanvas` | 246.6s | $0.2464 |
| `S15` | `lighting_weather_shift` | 4 | 7.00 | **8.80** | `echocanvas` | 177.2s | $0.1848 |

## 5. Observed Limitations & Engineering Notes

- When using a pure text-to-image model without native IP-Adapter image-reference conditioning (such as free-tier `Kwai-Kolors/Kolors`), cross-frame visual gains come strictly from EchoCanvas's layered text/state memory (`asset_style_profiles`, `episodic_entity_states`, `WorkingContextBuilder`) and VLM automatic quality-check correction retries.
- Single-protagonist and atmospheric lighting-shift stories benefit strongly from locked visual profiles and episodic continuity, whereas fine-grained multi-stage prop state transitions (e.g., breaking and repairing a ceramic bowl) expose the ceiling of prompt-only conditioning and motivate enabling image-to-image / IP-Adapter backends in production.
- Enabling concurrency `MAX_CONCURRENT_VISION=1` respects low-IPM free tiers at the expense of sequential frame rendering latency; switching to multi-concurrency Flux + IP-Adapter reduces wall-clock latency proportionally.

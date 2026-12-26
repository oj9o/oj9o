# Mouza AlDarmaki, PMP® | Applied AI

**Project Management Professional (PMP®)** — Project Management Institute (PMI), certified December 2026.

I work on computer vision, aviation operations and AI evaluation. I’m studying applied AI at MBZUAI.

## Featured contribution — NVIDIA CUDA-Q Pulse | Quantum simulation reliability

**Adopted into NVIDIA CUDA-Q Pulse · Merged upstream on 26 December 2026**

I proposed and experimentally validated two regression scenarios to prevent incorrect results when a quantum simulator combines measurement paths. My experiments showed why equal duration alone is not enough to safely merge paths and why a measurement result must be retained until its final use.

| Regression scenario | Incorrect shortcut: maximum absolute entry error | Reference-consistent approach |
| --- | ---: | ---: |
| Equal-duration intervals with different drives (12 CPU cases) | 0.25 | < 6 × 10⁻¹⁴ |
| Delayed measurement feedback (4 CPU cases) | ~0.32 | < 6 × 10⁻¹⁶ |

Both proposed scenarios were incorporated as regression tests in the upstream implementation by another contributor. NVIDIA maintainer Anthony Santana publicly acknowledged my cases and merged the PR after **28 successful GitHub checks** (9 skipped, none failed). This is a credited technical contribution to the correctness of quantum process-map simulation, distinct from my separately authored merged PRs.

[Original numerical experiments](https://github.com/NVIDIA/cudaq-pulse/issues/874#issuecomment-7706319437) · [Maintainer acknowledgement](https://github.com/NVIDIA/cudaq-pulse/pull/1133#issuecomment-7892173943) · [Merged implementation #1133](https://github.com/NVIDIA/cudaq-pulse/pull/1133) · [Regression tests in the merged change](https://github.com/NVIDIA/cudaq-pulse/pull/1133/files)

## Merged open-source contributions

### Microsoft — Data Formulator

I contributed Arabic localization to Microsoft’s AI-powered data exploration tool, covering ten UI translation bundles and 23 connector setup guides. The work includes Arabic plural forms and mixed Arabic–English field names, while preserving the original interface layout. Verification covered **2,839 source strings** and **1,722 passing frontend tests**, plus a successful production build. [Merged PR #543](https://github.com/microsoft/data-formulator/pull/543)

### Google — XR Blocks

Added English-to-Arabic translation to the offline captions demo with verified model assets and mixed-direction text handling. All 120 offline caption tests passed; desktop offline translation was verified. [Merged PR #881](https://github.com/google/xrblocks/pull/881)

### NVIDIA NeMo AutoModel

I added a typed contract for diffusion resolution-bucket records, enabled strict type checking, and added a regression test for bucket lookup identity without changing selection or crop behavior. NVIDIA’s maintainer approved and merged the contribution after all 82 GitHub checks passed. [Merged PR #5368](https://github.com/NVIDIA-NeMo/Automodel/pull/5368)

### AWS Labs — Keys & Values

I added a CPU regression test that compares trainable-parameter gradients against full-sequence PyTorch autograd. It checks how checkpoint precision affects gradient error while keeping the reference weights, tokens and loss fixed. The contribution was approved and merged after all three GitHub checks passed. [Merged PR #213](https://github.com/awslabs/keys_values/pull/213)

### NVIDIA CUDA-Q Pulse

I added six runnable examples to the Python API documentation. They show how to compile, schedule and reload a quantum pulse program. I verified that the reloaded program produced the same schedule and simulated level-1 population as the original. [Merged PR #939](https://github.com/NVIDIA/cudaq-pulse/pull/939)

### IBM Granite

I fixed a bug in FlowState that made forecast intervals too narrow. The code was calculating quantiles twice. My fix preserves the model’s original predictions, and I added two regression tests to catch the issue.

The maintainers [merged my fix](https://github.com/ibm-granite/granite-tsfm/pull/566) and [reported an improvement on GIFT-Eval](https://github.com/ibm-granite/granite-tsfm/pull/566#pullrequestreview-6241540593), with CRPS dropping from **0.487 to 0.481**.

### Canonical

- **Inference Snaps:** I updated the CLI guide to cover engine and model selection, output formats, and snap service commands. I validated 15 commands against the CLI help. [Merged PR #459](https://github.com/canonical/inference-snaps/pull/459)
- **Charmed HPC:** I standardized table header capitalization across HPC documentation. [Merged PR #214](https://github.com/canonical/charmed-hpc-docs/pull/214)

## 🚀 Featured Projects

Here are three projects you can run and the decisions behind them.

### Will a late departure become a late arrival?

I compared two ways to estimate arrival delay at the moment a flight leaves the gate. On 53,991 held-out NYC flights, adding route history produced 136 fewer false alerts and missed 180 more late arrivals at the same threshold. The trained model runs locally with Python. [Try a forecast and inspect the trade-off](https://github.com/oj9o/arrival-delay-at-departure)

### Can a flight briefing support its claims?

A gate change can be observed before anyone publishes it. This benchmark checks which gate a briefing could have reported at a particular time and which source supports that answer. Using the latest record regardless of time passed 5 of 14 synthetic cases. The cutoff-aware reference passed all 14. [Run the cases or score another system](https://github.com/oj9o/airport-ai-operations-agent)

### 🛫 Runway Risk Detection Prototype

A synthetic clip shows how YOLOv8n detections become runway alerts. Eight tests cover scoring and include an end-to-end check across 24 frames. The repository also describes what would need measuring on real footage before a field trial. [Watch the demo and inspect the tests](https://github.com/oj9o/runway-ai-system)

## Selected open-source work in review

- **M42 — HealthBench:** A proposed fix prevents malformed AI judge responses from silently becoming medical benchmark scores. Six regression tests pass with mocked judge responses; no clinical performance claim is made. [Open PR #1](https://github.com/m42-health/healthbench/pull/1)
- **Technology Innovation Institute (TII) — QIMMA:** Reported three reproducible Arabic benchmark aggregation problems involving metric validity and model identity. A local candidate fix passes nine synthetic regression tests; maintainer guidance is pending. [Open issue #3](https://github.com/tiiuae/QIMMA-leaderboard/issues/3)

- **IBM AssetOpsBench** — Designed a benchmark scenario that tests whether an AI agent uses only sensor readings available at the time of a maintenance decision. [Pull request #741](https://github.com/IBM/AssetOpsBench/pull/741)
- **AWS Labs GluonTS** — Wrote a regression test that checks whether saving and reloading a TiDE forecasting model preserves its quantile predictions. [Pull request #3376](https://github.com/awslabs/gluonts/pull/3376)
- **Microsoft VS Code Python** — Proposed a fix that preserves test IDs when the Python extension rediscovers nested tests. [Pull request #26330](https://github.com/microsoft/vscode-python/pull/26330)

### Case study: what did the planner know at the time?

When a maintenance planner filed a work order about a suspected chiller fault, were there any recent sensor readings they could have checked? I traced the order to the sensor named in its description. Its previous 24 hours contained **zero readings** when the report was filed and **96** at a later review.

I checked the scoring rule with an intentionally wrong answer that reused those 96 readings at the earlier date. The evaluator rejected it. The scenario tests whether an agent respects the evidence available at the time of a decision. [Scenario and regression test](https://github.com/IBM/AssetOpsBench/pull/741/files)

## Other projects

- [Airport operations intelligence platform](https://github.com/oj9o/airport-operations-intelligence-platform)
- [Insurance cost prediction and model comparison](https://github.com/oj9o/insurance-cost-prediction-ml-comparison)
- [Smart data protection and risk analysis](https://github.com/oj9o/smart-data-protection-risk-analysis-pro)
- [Data analysis with Python](https://github.com/oj9o/ai-data-analysis-project)

## Tools I Use

Python · OpenAI API · Streamlit · LangChain · ChromaDB · YOLOv8 · OpenCV · Pandas · NumPy · Plotly · Git & GitHub

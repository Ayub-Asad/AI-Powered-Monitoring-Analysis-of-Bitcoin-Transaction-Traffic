# Bitcoin Transaction Intelligence Platform

Offline-first anomaly detection, graph investigation and temporal analysis for Bitcoin transaction intelligence.

**Smart India Hackathon 2026 | PS SIH26146 | Team Covenant**<br>
**National Technical Research Organisation (NTRO)**<br>
AI-Powered Monitoring & Analysis of Bitcoin Transaction Traffic<br>
Theme: Blockchain & Cybersecurity | Category: Software

## Quick Access

**[Live Working Prototype](https://ai-powered-monitoring-analysis-of.onrender.com/)**

[Demo Video / YouTube Playlist](https://youtube.com/playlist?list=PLG1WW6qNS-tQ&si=KvQLKKNafkNvmgGa) | [Docker / GHCR Deployment](#reproducible-deployment) | [Technical Documentation](#technical-documentation) | [Source](https://github.com/Ayub-Asad/AI-Powered-Monitoring-Analysis-of-Bitcoin-Transaction-Traffic)

The public HTTPS demo provides read-only SIH evaluation. The playlist is the submitted video destination; final video availability is not confirmed here.

## Project Overview

The platform turns large volumes of Bitcoin transaction observations into ranked, navigable investigative leads. Investigators can review unusual transactions, connect address-linked activity and examine graph, timeline and network context in one workspace.

**ML ranks -> Graph connects -> Timeline contextualises -> Investigator evaluates.**

## Prototype Scale

| Transactions | Observed Addresses | Directed Graph Relationships | Flagged Investigative Leads |
|---:|---:|---:|---:|
| 18,000 | 7,059 | 60,836 | 6,153 |

These are synthetic Bitcoin-like observations. Flags use the frozen tuned seed-42 model and threshold; they do not establish illicit activity.

## Working Prototype

<a href="https://ai-powered-monitoring-analysis-of.onrender.com/"><img src="docs/images/dashboard/01-platform-overview.png" alt="Synthetic prototype showing dataset metrics, ranked leads, an address-linked chronological trace and selected transaction evidence" width="900"></a>

*Platform overview: ranked investigative leads, dataset metrics and graph workspace with a completed chronological trace. Amber transaction nodes are flagged leads. All observations are synthetic.*

## How It Works

`Ingestion -> Validation -> Feature Engineering -> Isolation Forest Scoring -> Address-Transaction Graph -> Investigation API -> Dashboard`

| Stage | Implemented capability |
|---|---|
| Dataset | Deterministic synthetic activity with seven controlled anomaly scenarios |
| Ingestion & validation | CSV/JSON/JSONL parsing, schema checks, deduplication and canonical records |
| Feature engineering | 10 numerical transaction-level behavioural features |
| Isolation Forest | Frozen tuned model scores and ranks unusual activity |
| Graph engine | Address-transaction relationships, bounded 1-3 hop exploration and temporal investigation |
| Investigation API | Search, ranked alerts, transaction/address details, graph, timeline and tracing |
| Dashboard | Local HTML/CSS/JavaScript/SVG served by the FastAPI application |

## ML Methodology

Isolation Forest is the unsupervised baseline/tuned detector. Evaluation labels are excluded from its 10 numerical transaction inputs. Preprocessing is fitted on training data only; validation selects settings and thresholds; final evaluation uses a separate corpus after freezing. The investigation prototype uses the frozen model and threshold. Higher scores indicate greater unusualness and investigative priority, **not probability of crime**.

On the frozen synthetic final benchmark, mean top-1% precision improved from **27.59% to 30.19%**, with **2.01% recall** for the tuned model. Mean F1 is **0.2967**, below the heuristic's **0.3347**. Tuned seed-42 rapid-layering/peeling recall remains **11.11%/19.75%**. See [methodology](docs/ml_anomaly_detection.md) and [complete results](docs/ml_tuning_results.md).

## Graph, Temporal & Network Investigation

The bipartite graph contains **18,000 transaction nodes + 7,059 observed address nodes = 25,059 nodes**, with 60,836 directed relationships. Transaction/address lookup, a ranked queue, 1-3 hop neighbourhood exploration, graph expansion, selected-entity evidence, chronological activity and temporal path tracing support investigation. Search limits and truncation are visible; chronological paths require strictly increasing transaction times.

Source/destination IPs and ports, country, ASN and organisation appear as separate network observations. They are **not blockchain-native fields or current Isolation Forest inputs**, and do not establish identity or ownership. Address-linked paths do not prove exact UTXO spends. Try the [guided walkthrough](docs/demo_walkthrough.md); its demonstration sequence is evaluation-selected, not a model discovery.

## Technology Stack

| Area | Technology |
|---|---|
| Backend / API | Python 3.13, FastAPI, Uvicorn |
| Data / ML | pandas, NumPy, scikit-learn, Isolation Forest, joblib |
| Graph | Custom Python graph engine |
| Frontend | HTML, CSS, JavaScript, SVG |
| Deployment | Docker, GHCR, public HTTPS demo, offline-capable runtime |
| Testing / integrity | pytest, SHA-256 verification |

## Reproducible Deployment

The [Render prototype](https://ai-powered-monitoring-analysis-of.onrender.com/) is the one-click evaluation deployment. Core inference, graph investigation and the dashboard can run locally without external runtime services.

One Linux/amd64 image also runs through Docker Desktop on supported Windows systems. Download the image with:

```bash
docker pull ghcr.io/ayub-asad/ai-powered-monitoring-analysis-of-bitcoin-transaction-traffic:sih-2026
```

Pulling downloads the image; it does not start the application. See [Docker run instructions](docs/PUBLIC_DEMO.md) for read-only operation with `PUBLIC_DEMO=true`.

For the prepared Windows environment, run from the repository root:

```powershell
.\venv\Scripts\python.exe -B scripts/build_dashboard.py
.\venv\Scripts\python.exe -B -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000
```

Open **http://127.0.0.1:8000** locally and allow initialization time. A source checkout requires the trusted model and pinned environment; exact CPython **3.13.14** is required for the frozen artifact. See [developer setup](docs/development_guide.md) and [offline packaging](README_OFFLINE.md). Clean-machine, network-disabled Linux installation remains pending.

## Testing & Verification

Backend regression on **2026-10-04: 277 tests + 75 subtests passed in 95.26s**, zero failures/skips and one known Starlette/httpx warning. Focused release, public-mode, API, graph and model checks: **84 passed in 98.13s**. All **253 protected files** were unchanged and **65 release files/checksums** verified.

[Recorded deployment verification](docs/deployment_verification.md) documents prior Docker build, health/restart and Windows checks. It is separate from the regression run and does not claim a new Docker execution during this documentation pass.

## Scope & Limitations

- Evaluation data are synthetic; results are not real-world law-enforcement accuracy.
- Unsupervised anomaly detection produces false positives and is weaker on sequential layering/peeling patterns.
- Scores are investigative indicators, not proof of illicit activity. Graph/network context does not establish ownership or identity.
- Graph searches are bounded; legacy allocations can be unknown. Clean-machine offline Linux installation remains unverified.

## Repository Structure

`backend/` API, ML, graph and tests | `frontend/` dashboard | `data/` preserved synthetic datasets | `configs/` experiments | `deploy/` and `.github/` container/workflow | `scripts/` reproduction and packaging | `docs/` technical guides | `reports/` evaluation and verification evidence.

## Technical Documentation

SIH submission documents, in implementation order:

1. [Synthetic Dataset Generation](https://docs.google.com/document/d/1xVy0xw3PYnGWiYDobX9PCyhFyl2WDHbYmqOWZlJP3Ks/edit?tab=t.0)
2. [Data Ingestion & Validation](https://docs.google.com/document/d/1yOLR_O7_oPTHIuncwyXtcolWVRtakQistkTUIzsdLcA/edit?tab=t.0)
3. [Feature Engineering](https://docs.google.com/document/d/1lnWg9UJ18-u7o35Gu_5vSqh9rkWwlZyFAf6SvrqPEsc/edit?tab=t.0)
4. [Isolation Forest & First ML Baseline](https://docs.google.com/document/d/149S5eh7necL8iTdYfQqVAzUo2xz-UcJh_6l4eIEyVUU/edit?tab=t.0)
5. [Hyperparameter Tuning & False-Positive Analysis](https://docs.google.com/document/d/1SbwkI2e5ICYxZlcax15N1gAkp6dSrz5TDzS3Fa3IKB0/edit?tab=t.0)
6. [Graph-Based Bitcoin Investigation](https://docs.google.com/document/d/1oQaq_3ByD-PdTv4db3a4hGLve8St92zdxlSmncVXU40/edit?tab=t.0)
7. [Investigation API & Interactive Dashboard](https://docs.google.com/document/d/1moewjHnOCjFoaJFfESw-npGiSmwmiDhudSkdeubYCzk/edit?tab=t.0)
8. [Offline Architecture, Linux Packaging & Deployment](https://docs.google.com/document/d/1ecsRC1dWqjGanUjZEDbyfvyIfFzmWAubQVITQZ3eHxY/edit?tab=t.0)
9. [Complete System Architecture, Testing & Final Prototype](https://docs.google.com/document/d/1p98Bje0TAScZ06VSBPnBj-VVkCjCMnEhI-oCJcuXC0s/edit?tab=t.0)

Repository guides: [Dataset](docs/dataset_v2.md) | [Features](docs/features.md) | [Graph semantics](docs/graph_investigation.md) | [Dashboard/API](docs/dashboard.md) | [Development](docs/development_guide.md).

## Research & Technical References

These sources informed methodology and research direction; they do not validate this project's synthetic benchmark results.

- [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)
- [Isolation-Based Anomaly Detection](https://dl.acm.org/doi/pdf/10.1145/2896384)
- [Weber et al. - Anti-Money Laundering in Bitcoin / Elliptic](https://arxiv.org/pdf/1908.02591)
- [FATF - Virtual Assets Red Flag Indicators](https://www.fatf-gafi.org/content/dam/fatf-gafi/reports/Virtual-Assets-Red-Flag-Indicators.pdf)
- [BlockSci - USENIX Security](https://www.usenix.org/system/files/sec20-kalodner.pdf)

## Future Work

Authorised blockchain/node data integration; graph-derived ML features and dedicated sequential-pattern detection; entity clustering with explicit confidence/provenance; persistent case management and reporting/export improvements.

## Team Covenant

**Mirza Alkash Baig - Team Leader** | Ayub Asad | Ayan Khan | Aqsa Tanzim | Intakhab Nasir | Vakas Ariz

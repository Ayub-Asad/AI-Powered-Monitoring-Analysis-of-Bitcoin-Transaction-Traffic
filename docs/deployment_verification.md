# Deployment verification evidence

The retained execution summary in `reports/deployment/verification.json` records
prior container and Windows verification. Source hashes identify the original
local logs. These measurements are historical, not a new Docker execution.

- Docker Linux/amd64 build completed for the local demo image (the build log records Linux x86_64 wheels). Recorded size: 678,346,451 bytes.
- Container health and public-mode smoke passed; startup to healthy took 37.03s.
- Restart passed in 27.314s with the same image and repeated smoke checks.
- Model/manifest/threshold checksum verification passed inside the container.
- Windows smoke passed; local ingestion returned HTTP 200.
- Historical deployment regression: 277 tests and 75 subtests passed in 548.69s,
  zero failures/skips and one known Starlette/httpx deprecation warning.
- Historical integrity check: 253 protected files unchanged; demonstration score,
  threshold and counts equal to the prior values.

Measurements describe those runs, not performance guarantees. The image ID is
recorded for traceability; it is not a published GHCR address or pull digest.

## Public deployment and offline scope

The submission uses the [Render prototype](https://ai-powered-monitoring-analysis-of.onrender.com/)
and the published image
`ghcr.io/ayub-asad/ai-powered-monitoring-analysis-of-bitcoin-transaction-traffic:sih-2026`.
These deployment destinations were supplied by the project team for the final
submission. The historical local execution records do not independently establish
current public endpoint availability or registry access.

A clean-machine, network-disabled Linux installation remains pending. Follow
[offline setup](../README_OFFLINE.md) and the [release checklist](release_checklist.md).

## Backend regression verification

Regression verification on 2026-09-30 passed 277 tests and 75 subtests in 134.80s; focused checks passed 84 tests in 126.65s. Both had zero failures/skips and one known warning. These checks did not execute Docker.

Verification on 2026-10-04: the full backend regression passed 277 tests and 75 subtests in 95.26s; focused release, deployment/public-mode, investigation API, graph and model checks passed 84 tests in 98.13s. Both had zero failures/skips and the same known Starlette/httpx warning. Dependency checks, dashboard build, 65-file release integrity, frozen model checksums and all 253 protected-file hashes passed. No Docker test was executed.

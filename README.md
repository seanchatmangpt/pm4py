# pm4py (seanchatmangpt fork)

pm4py is a Python process-mining library: `pm4py/meta.py` declares `__doc__ = "Process mining for Python"`,
`VERSION = "2.7.22.1"` and `__author__ = "Process Intelligence Solutions (PIS)"`. This repository is
Sean Chatman's fork of `process-intelligence-solutions/pm4py` (remote `origin` is
`https://github.com/seanchatmangpt/pm4py`; remote `upstream` is
`https://github.com/process-intelligence-solutions/pm4py.git`). On top of the upstream library the fork
carries a Rust/WebAssembly port (`pm4wasm/`), a governed PaaS contract set (`ggen/paas/`), deployment
manifests (`deploy/`), an ontology-driven MCP server scaffold (`ontology/`, `templates/`, `pm4py_mcp/`),
and LLM/SaaS modules inside the Python package.

## Provenance

- `git -C /Users/sac/chatmangpt/pm4py merge-base 570ac68d5e upstream/release` returns `d19f78df6`
  ("updated license header", 2026-03-24); `git -C /Users/sac/chatmangpt/pm4py rev-list --count d19f78df6..570ac68d5e`
  returns 102 commits that exist only in this fork.
- The fork is behind its upstream: `upstream/release` is at `24a3bf610` (2026-09-01), later than this tip.
- History before the fork point is the upstream project (first commit 2018-07-03, S.J. van Zelst).
- `CLAUDE.md` at the root is the fork's own contributor guide and the source for several commands below.

## What the fork adds (paths at the tip)

| Path | What it is |
|---|---|
| `pm4wasm/` | Rust crate; `Cargo.toml` description "POWL v2 (Partially Ordered Workflow Language) compiled to WebAssembly" |
| `pm4wasm/js/` | TypeScript/Vite browser client (`package.json` name `pm4wasm`, version 26.4.7) |
| `pm4wasm/js/saas-sdk/` | `@pm4wasm/saas-sdk`, "Browser SDK for pm4wasm SaaS platform" |
| `pm4wasm/server/` | `@pm4wasm/server`, Express/Prisma SaaS server (auth, tenant management, billing, collaboration) |
| `pm4wasm/drift-server/` | Second Rust binary (`alerting.rs`, `drift.rs`, `metrics.rs`, `telemetry.rs`) |
| `ggen/paas/` | 11 Turtle contracts and 59 SPARQL guard queries declaring pm4py as a governed analysis capability |
| `deploy/` | Docker Compose, `k8s/` manifests, Prometheus, Grafana and OTEL collector configuration |
| `pm4py/api/`, `pm4py/web/`, `pm4py/billing/`, `pm4py/monitoring/`, `pm4py/alerts/`, `pm4py/verticals/` | LLM-native discovery API, demo UI, SaaS billing/metering, monitoring, finance/healthcare/manufacturing verticals |
| `ontology/pm4py_mcp.nt`, `templates/fastmcp-server.njk`, `scripts/generate-pm4py-mcp.mjs`, `.unrdf.toml` | Ontology-driven generation of a FastMCP server; `pm4py_mcp/` holds only `__init__.py` at the tip (generated `server.py` is not committed) |
| `docs/blue_ocean_thesis.md`, `docs/powl_v2_thesis.md`, `docs/yawl-patterns-book/`, `docs/diataxis/` | Fork-authored strategy, thesis and YAWL pattern documentation |
| `PM4PY_GROQ_LLM_GUIDE.md`, `GROQ_DSPY_QUICKSTART.md`, `MICRO_ML_LOSS_DOCUMENTATION.md` | Groq/DSPy integration guides and a record of lost vendored work |

Counts in the table: `git -C /Users/sac/chatmangpt/pm4py ls-tree -r --name-only 570ac68d5e ggen/paas | grep -c '\.rq$'`
gives 59 and the same command with `grep -c '\.ttl$'` gives 11.

## Installation (Python package)

`setup.py` installs from `requirements.txt` and exposes extras `powl` (`powl>=2.3.3`), `healthcare`,
`finance`, `manufacturing` and `verticals` (the vertical extras add no dependencies). Shell blocks below
show the `$` prompt of an activated virtual environment.

```bash
$ python3 -m venv .venv && source .venv/bin/activate
$ pip install -e .                                   # editable install of the package in this checkout
$ pip install -r requirements.txt                    # runtime dependencies only
$ pip install openai dspy-ai litellm groq            # LLM features used by pm4py.llm (per CLAUDE.md)
$ brew install graphviz                              # macOS; visualization needs the Graphviz binaries
```

- The `README.md` committed at the tip (line 36) gives `pip install -U pm4py` as its install command, and
  `setup.py` keeps the upstream package name (`name=meta['__name__']`, which is `pm4py`) and
  `url='https://processintelligence.solutions/'`. Nothing in the tree says whether that command resolves to
  this fork or to the upstream release; for the code in this repository use `pip install -e .`.
- Supported interpreters, from the CI matrix in `.github/workflows/ci.yml`: Python 3.9, 3.10, 3.11, 3.12, 3.13, 3.14.
- Pinned and unpinned full dependency sets live in `requirements_stable.txt` and `requirements_complete.txt`.
- `third_party/old_python_deps/requirements_py38.txt` and `optional_py38.txt` cover Python 3.8.
- The root `Dockerfile` builds a `python:3.13.0-bookworm` image with pinned dependencies and `pip3 install --no-deps .`.

## First example

```python
import pm4py

if __name__ == "__main__":
    log = pm4py.read_xes('<path-to-xes-log-file.xes>')
    net, initial_marking, final_marking = pm4py.discover_petri_net_inductive(log)
    pm4py.view_petri_net(net, initial_marking, final_marking, format="svg")
```

## Command line

`pm4py/cli.py` is runnable as a module and dispatches on a method name (`cli_interface`, guarded by
`if __name__ == "__main__"`). Methods include `Doctor`, `DiscoverPOWL`, `DiscoverPOWLFromText`,
`DiscoverPOWLToBPMN`, `DiscoverPOWLToYAWL`, `DiscoverBPMNInductive`, `DiscoverDFG`,
`DiscoverPetriNetAlpha`, `DiscoverPetriNetInductive`, `DiscoverProcessTreeInductive`,
`ConformanceDiagnosticsAlignments`, `FitnessTBR`, `ConvertToXES`, `ConvertToCSV`, the
`Convert*BPMN/PNML/PTML*` converters, the `Filter*` filters and the `SaveVis*` visualizers.

```bash
$ python -m pm4py.cli Doctor                                          # installation health check
$ python -m pm4py.cli DiscoverPOWLToBPMN "description..." output.bpmn  # natural language -> verified BPMN
```

## pm4wasm (Rust/WASM)

`pm4wasm/Cargo.toml`: package `pm4wasm` 0.1.0, edition 2021, `crate-type = ["cdylib", "rlib"]`,
license Apache-2.0. Browser-callable functions are `#[wasm_bindgen]` wrappers in `pm4wasm/src/lib.rs`.
Module docs: `pm4wasm/README.md`, `pm4wasm/docs/INDEX.md`, `pm4wasm/docs/architecture.md`.

Commands run from `pm4wasm/`; the first three are what `.github/workflows/wasm-ci.yml` runs:

```bash
$ cargo test --verbose
$ cargo clippy -- -D warnings
$ cargo fmt -- --check
$ wasm-pack build --target web --release      # per CLAUDE.md; wasm-ci.yml uses --target bundler --out-dir js/pkg
```

`CLAUDE.md` records a WASM size budget of under 500 KB gzipped and two known failing LLM tests
(`llm::demos::tests::test_get_demos`, `llm::judge::tests::test_validate_sound_loop_with_exit`).

### Browser client, SaaS server and SDK

Script names below are read from the `scripts` blocks of each `package.json` at the tip.

- `pm4wasm/js` (npm `pm4wasm` 26.4.7): `build:wasm` runs `wasm-pack build .. --target bundler --out-dir js/pkg`,
  `build:ts` runs `tsc` followed by `vite build`; `test` runs `vitest run` and then
  `wasm-pack test .. --headless --firefox`.
  `.github/workflows/saas-sdk-ci.yml` and `server-ci.yml` run `npm ci` with Node 20.
- `pm4wasm/server` (`@pm4wasm/server` 1.0.0): `dev` (`tsx watch src/index.ts`), `build` (`tsc`), `start`,
  `test` (`vitest`), `db:migrate` (`prisma migrate dev`), `db:push`, `db:studio`, `lint`, `format`.
  `server-ci.yml` runs `npx prisma generate` against a PostgreSQL 16 service.
- `pm4wasm/js/saas-sdk` (`@pm4wasm/saas-sdk` 1.0.0): `build` (`tsc`), `dev`, `test` (`vitest`);
  sources `auth.ts`, `billing.ts`, `collab.ts`, `tenants.ts`, `types.ts`, `index.ts`.

## Governed PaaS contracts (`ggen/paas/`)

`ggen/paas/01_capability_contract.ttl` declares `paas:PM4PyCapability` with the description "Declares PM4Py as an
analysis capability consumed through a governed adapter; process-intelligence algorithms remain outside this
repository's GGen control plane." `ggen/paas/50_consumer_manifest.ttl` declares `paas:PM4PyConsumerManifest`
(project number 2, receipt type `AnalysisReceipt`, `processIntelligenceOwner "wasm4pm/wasm4pm-compat"`).
Contracts 01-10 are Turtle (capability, authority, receipt, source/generated, OCEL lineage, adapter, replay,
refusal, PI fence, Project 2 binding); the 59 `.rq` files are named guard queries (for example
`32_dispatch_identity_guard.rq`, `70_receipt_version_guard.rq`). The tip commit is the merge of PR #4
"governed PM4Py PaaS consumer contracts":
`git -C /Users/sac/chatmangpt/pm4py diff --stat 570ac68d5e^1 570ac68d5e -- ggen`
reports 70 files changed, 390 insertions, so the whole directory arrived through that merge.

## MCP server generation

`.unrdf.toml` names project `pm4py-mcp` 2.7.22.1 ("FastMCP server for pm4py process mining — generated from
ontology via unrdf sync"). `scripts/generate-pm4py-mcp.mjs` documents the pipeline
`ontology/pm4py_mcp.nt -> SPARQL -> templates/fastmcp-server.njk -> pm4py_mcp/server.py`.
At the tip `pm4py_mcp/` contains only `__init__.py` ("FastMCP server exposing pm4py process mining as MCP tools");
`ontology/pm4py_mcp.nt` has 28 lines naming `McpTool`
(`git -C /Users/sac/chatmangpt/pm4py grep -c McpTool 570ac68d5e -- ontology/pm4py_mcp.nt`).

## Deployment

- `deploy/README.md`: Docker Compose stack (PM4Py API on :8000, PostgreSQL, Redis, Prometheus, Grafana, OTEL
  collector, Jaeger) and `deploy/k8s/` with its own `Makefile` (targets `install`, `status`, `port-forward`).
- `deploy/Dockerfile` is a multi-stage `python:3.14-slim` image installing `requirements.txt`.
- `pm4wasm/deploy/` holds a separate Helm chart (`helm/pm4wasm/`), kustomize manifests (`k8s/kustomization.yaml`
  with the `k8s/*.yaml` resources), Grafana datasource and dashboard config (`grafana-datasources.yml`,
  `grafana-dashboards.yml`) and `prometheus.yml` for the SaaS API; there is no compose file there
  (`git -C /Users/sac/chatmangpt/pm4py grep -il docker-compose 570ac68d5e -- pm4wasm/deploy` prints nothing).
- `.github/workflows/deploy-production.yml` deploys to AWS ECS (`ECR_REPOSITORY: pm4wasm-saas`) on push to `release`;
  `ci.yml` builds and pushes a `ghcr.io/seanchatmangpt/pm4py` image (tags
  `${{ env.REGISTRY }}/${{ github.repository }}:<version>` and `:latest`, built from `deploy/Dockerfile`) on
  pushes to `main`, `release` and `develop` only (the build job has `if: github.event_name != 'pull_request'`)
  and runs a Trivy scan.

## Requirements

`requirements.txt` at the tip lists numpy, pandas, networkx, graphviz, scipy, lxml, matplotlib, pytz, tqdm,
wheel, setuptools and `cvxopt;python_version<'3.15'`. `requirements_stable.txt` pins that set plus colorama,
contourpy, cycler, fonttools, kiwisolver, packaging, pillow, pyparsing, python-dateutil, six and tzdata;
`requirements_complete.txt` is the unpinned form of the same list. The root `Dockerfile` additionally pins
openai, pyvis, requests, workalendar and jsonschema. `third_party/` holds 16 `*.LICENSE` files for direct
dependencies and `third_party/LICENSES_TRANSITIVE.md` for the transitive closure.

## Documentation

- Upstream documentation: https://processintelligence.solutions/pm4py/ (the `Documentation` URL in `setup.py`).
- `docs/` is the Sphinx tree: `docs/README.md`, `docs/build.sh`, `docs/build.bat`, `docs/requirements_docs.txt`
  and six `.rst` sources under `docs/source/` (`index`, `install`, `getting_started`, `api`, `release_notes`, ...).
- `pm4wasm/docs/` starts at `INDEX.md` (tutorial, quick reference, NL -> POWL -> BPMN how-to, architecture,
  troubleshooting, vision-2030).
- `docs/diataxis/` holds Diataxis-style YAWL pages; `docs/yawl-patterns-book/` is an mdBook (`book.toml`,
  title "Workflow Pattern Language") with 49 files.
- `notebooks/` has five numbered notebooks plus `notebooks/data/`; `examples/` holds 238 files.
- `CHANGELOG.md` has the newest entry "pm4py 2.8.0 (2026.04.07) - License Migration Release"; `pm4py/meta.py`
  carries `VERSION = "2.7.22.1"`.

## Testing

- `.github/workflows/ci.yml` runs on pushes and pull requests to `main`, `release` and `develop`, on Python
  3.9-3.14: the pytest suite under `tests/` with coverage (`pytest tests/ --cov=pm4py`); a separate lint job
  runs `ruff check . --output-format=github` and `mypy pm4py --ignore-missing-imports`.
- `tests/` holds 309 files (`git -C /Users/sac/chatmangpt/pm4py ls-tree -r --name-only 570ac68d5e tests | wc -l`).
- `CLAUDE.md` names `python tests/execute_tests.py` as the full-suite runner (unittest-based; it imports
  `unittest` and builds a `unittest.TestSuite`); that file is in the tree at the tip (last touched
  `ac3749407`, 2026-04-08, per
  `git -C /Users/sac/chatmangpt/pm4py log -1 --format='%h %cI' 570ac68d5e -- tests/execute_tests.py`).
- Rust tests live inline under `pm4wasm/src/` (`pm4wasm/tests/` holds only `web/mod.rs`); `wasm-ci.yml` runs them.
- Root-level `test_gpt_oss_20b.py`, `test_groq_dspy.py` and `test_pm4py_groq.py` exercise the LLM integrations.

## License

- `LICENSE` at the tip is the Apache License, Version 2.0. `setup.py` declares `license='Apache 2.0'`;
  `pm4wasm/Cargo.toml` and `pm4wasm/js/package.json` also declare Apache-2.0.
- `CHANGELOG.md` records the 2.8.0 migration from AGPL-3.0 to Apache 2.0 and the CLA requirement for pull
  requests; `docs/CLA_SETUP.md`, `docs/WAVE1_LICENSE_FLIP_SUMMARY.md`, `.github/workflows/cla-check.yml` and
  `scripts/check_license_compatibility.py` support it.
- `CHANGELOG.md` notes `cvxopt` (GPL-3.0) as an optional dependency only.
- The README previously committed at this tip described the library as AGPL-3.0 with a separate commercial
  license from Process Intelligence Solutions; that text predates the migration recorded in `CHANGELOG.md`.

## Citing PM4Py

If you use pm4py in scientific work, cite:

> **Alessandro Berti, Sebastiaan van Zelst, Daniel Schuster**. (2023). *PM4Py: A process mining library for Python*.
> Software Impacts, 17, 100556. doi: 10.1016/j.simpa.2023.100556

[DOI](https://doi.org/10.1016/j.simpa.2023.100556) |
[Article](https://www.sciencedirect.com/science/article/pii/S2665963823000933)

```bibtex
@article{pm4py,
title = {PM4Py: A process mining library for Python},
journal = {Software Impacts},
volume = {17},
pages = {100556},
year = {2023},
issn = {2665-9638},
doi = {https://doi.org/10.1016/j.simpa.2023.100556},
url = {https://www.sciencedirect.com/science/article/pii/S2665963823000933},
author = {Alessandro Berti and Sebastiaan van Zelst and Daniel Schuster},
}
```

## Repository status

Every value below was re-derived from the remote tip with the command shown next to it.

| Item | Value |
|---|---|
| As-of commit | `570ac68d5e` (`git -C /Users/sac/chatmangpt/pm4py rev-parse --verify '570ac68d5e0e6758d032208113efa1f2930ca7ce^{commit}'` gives `570ac68d5e0e6758d032208113efa1f2930ca7ce`) |
| Branch | `release`, the default branch (`origin/HEAD -> origin/release`); the local checkout sits on another branch and is not the subject |
| Remote | `https://github.com/seanchatmangpt/pm4py` |
| Files in tree | 2695 (`git -C /Users/sac/chatmangpt/pm4py ls-tree -r --name-only 570ac68d5e \| wc -l`) |
| Primary language | Python, 267,562 lines in 1,898 `.py` files (`git -C /Users/sac/chatmangpt/pm4py grep -c -e '' 570ac68d5e -- '*.py' \| awk -F: '{s+=$NF} END {print s}'`; `git -C /Users/sac/chatmangpt/pm4py ls-tree -r --name-only 570ac68d5e \| grep -c '\.py$'` gives 1,898); by the same commands, Rust 26,668 lines (78 `.rs`) and TypeScript 14,517 lines (51 `.ts`) |
| Active source lines | 230,409 `.py` lines inside the `pm4py` package (same command with `-- 'pm4py/*.py'`); 26,461 `.rs` lines under `pm4wasm/src` and `pm4wasm/drift-server/src` (same command with those two pathspecs) |
| Last commit date | 2026-08-27T16:47:19-07:00 (`git -C /Users/sac/chatmangpt/pm4py log -1 --format=%cI 570ac68d5e0e6758d032208113efa1f2930ca7ce`) |
| Status | dormant |
| Evidence | The last commit is 103 days before 2026-12-08 (between 30 and 365 days); `upstream/release` has since moved to `24a3bf610` (2026-09-01), which this fork does not contain |

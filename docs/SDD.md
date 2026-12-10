# Spec-Driven Design: Text-to-SQL Agent with Gated Releases

| Field | Value |
| --- | --- |
| **Owner** | Enny Rodríguez |
| **Status** | Draft v1 (spec only — not implemented) |
| **Inspired by** | [CI Gates eval skill](https://www.instagram.com/reel/DgvTt90gdHD/) — card 4, *Text-to-SQL Agent with Gated Releases* |
| **Primary eval skill** | CI gates: thresholds, PR comments, blocked merges, release tags |

---

## 1. Problem and goal

### Problem

Text-to-SQL agents are easy to demo and hard to ship. A prompt tweak, model swap, or schema description change can silently drop accuracy on questions that used to work. Without automated evaluation wired into the development workflow, regressions merge to `main` and reach users before anyone notices.

### Goal

Build a **portfolio-grade** pipeline that:

1. Answers natural-language questions by generating and running SQL over a **public or synthetic** sales database.
2. Grades answers with a **fixed golden suite** of 100 questions by comparing query outcomes (not string-matching SQL text).
3. Runs the full eval suite in **GitHub Actions on every pull request**.
4. **Posts scores as a PR comment** and **blocks merge** when accuracy falls below **90%**.
5. **Tags releases** only when `main` passes every gate after merge.

Success is measured by a reproducible CI story a hiring manager can read from the README and workflow logs — not by production scale or novel model research.

### Outcomes (demonstrable)

- A contributor changes the system prompt or model ID, opens a PR, sees the eval comment, and cannot merge if accuracy drops under the threshold.
- `main` green → maintainer runs a tagged release workflow → git tag is created only if gates pass.
- Local and CI runs work **without API keys** via mock/offline mode.

---

## 2. Scope and non-goals

### In scope

| Area | Detail |
| --- | --- |
| Agent | Single-turn NL → SQL → execute → tabular result (optional short natural-language summary for debugging only; **grading uses SQL results**). |
| Database | DuckDB file built from public CSV(s) or repo-generated synthetic data. |
| Golden eval set | 100 NL questions, each with reference SQL and metadata (difficulty, category). |
| Grader | Execute agent SQL and reference SQL; compare result sets (order-insensitive unless specified). |
| Orchestration | Promptfoo and/or a thin Python runner invoked by pytest; one command for local and CI. |
| CI | GitHub Actions: PR workflow (eval + comment + required check), `main` workflow (same gates), optional release workflow (tag on success). |
| Gates | Minimum **90% execution accuracy** on the full suite; optional secondary metrics (documented, not blocking in v1). |
| Cost control | Mock LLM, recorded fixtures, no live API calls in default CI. |

### Non-goals (v1)

- Multi-turn analytics copilot, charting UI, or hosted API product.
- LLM-as-judge for semantic “close enough” answers (v1 is **deterministic result-set comparison** only).
- Fine-tuning or RAG over documents.
- Real employer/client data, secrets in repo, or paid-only datasets.
- Supporting every SQL dialect (DuckDB only).
- Automatic schema discovery from arbitrary user uploads.

---

## 3. Architecture

### High-level flow

```mermaid
flowchart TB
  subgraph dev["Developer workflow"]
    PR[Pull request]
    PR --> GHA_PR[GitHub Actions: eval job]
  end

  subgraph eval["Eval runner"]
    GHA_PR --> RUNNER[eval CLI / Promptfoo]
    RUNNER --> MODE{Provider mode}
    MODE -->|mock / replay| MOCK[Fixture SQL responses]
    MODE -->|live| LLM[LLM API adapter]
    MOCK --> AGENT[Text-to-SQL agent]
    LLM --> AGENT
    AGENT --> DUCK[(DuckDB sales DB)]
    RUNNER --> GOLD[Golden cases YAML/JSON]
    GOLD --> REF[Execute reference SQL]
    AGENT --> GEN[Execute generated SQL]
    REF --> CMP[Result-set comparator]
    GEN --> CMP
    CMP --> REPORT[JSON + markdown report]
  end

  subgraph gates["CI gates"]
    REPORT --> COMMENT[PR comment bot]
    REPORT --> CHECK[Required status check]
    CHECK -->|accuracy ≥ 90%| OK[Merge allowed]
    CHECK -->|< 90%| BLOCK[Merge blocked]
  end

  subgraph release["Release path"]
    MERGE[Merge to main]
    MERGE --> GHA_MAIN[GitHub Actions: main gates]
    GHA_MAIN --> TAG[Release tag workflow]
    TAG -->|all gates pass| REL[Git tag + GitHub Release notes]
  end

  OK --> MERGE
```

### Design principles

1. **Golden SQL is the oracle** — Natural-language answers are not scored; only tabular outputs from executed SQL.
2. **Provider behind an interface** — Swap Claude, OpenAI, or other chat-completion APIs via config; CI defaults to mock.
3. **Hermetic tests** — Database file is built from pinned inputs in CI (checksum verified).
4. **One eval entrypoint** — `make eval` or `python -m t2sql_eval run` produces the same artifact locally and in Actions.

---

## 4. Components and interfaces

### 4.1 Package layout (logical)

| Component | Responsibility |
| --- | --- |
| `t2sql_agent` | Prompt assembly, schema injection, LLM call, SQL extraction, DuckDB execution. |
| `t2sql_eval` | Load cases, invoke agent, run reference SQL, compare, aggregate metrics, write reports. |
| `t2sql_providers` | `LLMProvider` protocol: `complete(messages) -> str`; implementations: `MockProvider`, `AnthropicProvider`, `OpenAIProvider` (optional). |
| `promptfoo` | Optional declarative eval layer; can call agent via Python hook or HTTP if a small local server is added later. |

### 4.2 `LLMProvider` interface (sketch)

```python
from typing import Protocol

class LLMProvider(Protocol):
    def complete(self, system: str, user: str, *, temperature: float = 0.0) -> str: ...
```

**Config** (environment variables, no secrets in repo):

| Variable | Purpose |
| --- | --- |
| `T2SQL_PROVIDER` | `mock` \| `anthropic` \| `openai` |
| `ANTHROPIC_API_KEY` | Live Anthropic calls (optional local only) |
| `OPENAI_API_KEY` | Live OpenAI calls (optional local only) |
| `T2SQL_MODEL` | Model id string (provider-specific) |
| `T2SQL_DB_PATH` | Path to DuckDB file (default: `data/sales.duckdb`) |

### 4.3 Text-to-SQL agent contract

**Input**

- `question: str` — user natural language.
- `schema_context: str` — DDL + short column descriptions (versioned file).

**Output** (`AgentResult`)

- `sql: str` — single read-only `SELECT` (validator rejects DDL/DML).
- `columns: list[str]`
- `rows: list[tuple]` — bounded (e.g. max 10_000 rows).
- `error: str | None` — execution or validation failure.

**SQL safety (v1)**

- Allow only statements matching `^\\s*SELECT\\b` (after strip).
- Reject `;` with multiple statements, `COPY`, `ATTACH`, extensions, and pragmas that write.
- Optional: `SET` disabled; read-only connection.

### 4.4 Grader contract

**Input**

- Reference SQL from golden case.
- Agent `AgentResult`.

**Comparison rules**

| Rule | Default |
| --- | --- |
| Column names | Ignored if column **order** and **values** match positionally; or normalize to sorted column names when counts match. |
| Row order | **Sort** both result sets on all columns for stable compare unless case marks `order_matters: true`. |
| Numeric tolerance | `abs(a - b) <= 1e-6` for floats |
| Nulls | `NULL` equals `NULL` |
| Types | Coerce DuckDB display types where safe (e.g. int vs float) |

**Per-case result**

- `pass` \| `fail` \| `error` (agent or reference failed to execute)
- `failure_reason`: `sql_error` \| `timeout` \| `row_mismatch` \| `column_mismatch` \| `empty_mismatch`

**Suite metrics**

- `execution_accuracy` = `passed / (passed + failed)` — **denominator excludes `error` cases caused by infrastructure**; document whether agent `error` counts as fail (default: **yes**).

### 4.5 CI integration contracts

| Artifact | Format | Consumer |
| --- | --- | --- |
| `eval-report.json` | Machine-readable scores + per-case table | GHA script, Promptfoo |
| `eval-report.md` | Human summary | PR comment body |
| Status check name | e.g. `text-to-sql-eval / accuracy` | Branch protection |

**PR comment** (minimum content)

- Overall accuracy % and pass/fail vs 90% threshold.
- Counts: passed, failed, errors.
- Link to workflow run / artifact.
- Optional: top 5 failed question IDs (no huge tables in comment).

---

## 5. Data and datasets

### Requirements

- **Public or synthetic only**; license-compatible with MIT portfolio repo.
- **No PII**; no employer data.
- Reproducible build: same inputs → same `sales.duckdb` bytes (or documented acceptable drift).

### Recommended primary dataset: Sample Superstore (Tableau)

Widely used teaching dataset (orders, people, regions). Source options:

| Source | Notes |
| --- | --- |
| [Tableau Community Sample — Superstore](https://community.tableau.com/s/question/0D54T00000CWeX8SAL/sample-superstore-sales-excelxls) | Public sample; vendor CSV into `data/raw/` with LICENSE note. |
| Mirror | Pin a commit hash if copying via script from a known open mirror. |

**Logical schema (v1)**

- `orders` — order id, order date, ship mode, customer id, sales, quantity, discount, profit, region, etc.
- `people` — customer id, name, segment, country, city, state, postal code.
- Optional `returns` if included in chosen file.

### Alternative / supplement: synthetic generator

`scripts/build_database.py`:

- Generates `data/synthetic/sales.csv` with fixed RNG seed (`SEED=42`).
- Columns: `order_id`, `order_date`, `product_category`, `region`, `sales_amount`, `quantity`.
- Documents Faker or pure `random` — no external download required.

### DuckDB build

1. Load CSV(s) with read-only views or tables.
2. Apply indexes only if needed for eval timeouts (optional v1).
3. Emit `data/sales.duckdb` (gitignored) or build in CI every run.
4. `data/schema_v1.sql` — canonical DDL + `COMMENT ON` or sidecar `schema_v1.md` for the agent prompt.

### Schema versioning

- Bump `schema_version` in golden manifest when DDL changes.
- Eval cases tagged with `min_schema_version` to avoid silent breakage.

---

## 6. Eval design and metrics

### Golden set structure

File: `eval/golden/cases.yaml` (or `cases.jsonl`)

```yaml
version: 1
schema_version: 1
cases:
  - id: q001
    question: "What were total sales in the West region in 2022?"
    sql: |
      SELECT ROUND(SUM(sales), 2) AS total_sales
      FROM orders o
      JOIN people p ON o.customer_id = p.customer_id
      WHERE p.region = 'West'
        AND EXTRACT(year FROM o.order_date) = 2022
    difficulty: easy
    category: aggregation_filter
    order_matters: false
```

### Case design (100 questions)

Target mix (adjust while authoring):

| Category | Count (target) | Examples |
| --- | --- | --- |
| Simple aggregation | 15 | SUM, COUNT, AVG |
| Group by | 15 | sales by region, top-N products |
| Filters / dates | 20 | quarters, year ranges |
| Joins | 20 | orders + people |
| Multi-step logic | 15 | HAVING, subqueries |
| Edge / trap | 15 | empty sets, NULL-heavy filters, duplicate semantics |

Authoring workflow:

1. Write question + reference SQL manually against `schema_v1`.
2. Run reference SQL locally; snapshot expected row count and hash optional.
3. Peer-review 10% for alternative valid SQL (v1: **one** reference SQL per case; document known alternates in comments only).

### Promptfoo role

- **Option A (recommended v1):** Promptfoo invokes a Python assert provider that wraps `t2sql_eval.run_case()`.
- **Option B:** Promptfoo YAML tests with `exec:` calling CLI — good for diffing prompt versions.

Config file: `promptfooconfig.yaml` — points at provider mock by default; documents live profile `live-anthropic` for maintainer use only.

### Metrics

| Metric | Definition | Gate (v1) |
| --- | --- | --- |
| **Execution accuracy** | % cases where agent result set matches reference under comparator rules | **≥ 90%** required |
| Parse success rate | % cases where extractable SQL produced | Report only |
| SQL error rate | % cases with DuckDB errors on agent SQL | Report only |
| p95 latency | Wall time per case (mock excluded or separate job) | Report only |
| Token usage | From provider when live | Report only; budget cap in live profile |

### Pass/fail policy

- **PR merge blocked** if `execution_accuracy < 0.90` or any **critical** infrastructure step fails (DB build, case load).
- **Flakes:** v1 uses temperature 0 and mock in CI; live eval is optional manual workflow. Re-run policy: one automatic retry on DB lock only.

### Baselines

- Store `eval/baselines/main.json` with accuracy + date after each release tag.
- PR comment shows **delta vs baseline** when baseline exists.

---

## 7. Repository layout

```text
text-to-sql-ci-gates/
├── README.md
├── docs/
│   └── SDD.md                 # This document
├── pyproject.toml               # deps: duckdb, pydantic, httpx, pyyaml, pytest
├── Makefile                     # eval, db-build, test, lint
├── promptfooconfig.yaml
├── data/
│   ├── raw/                     # vendored CSV + LICENSE
│   ├── schema_v1.sql
│   └── .gitkeep                 # sales.duckdb gitignored
├── eval/
│   ├── golden/
│   │   └── cases.yaml
│   └── baselines/
│       └── main.json
├── scripts/
│   ├── build_database.py
│   └── ci_post_pr_comment.py
├── src/
│   └── t2sql/
│       ├── __init__.py
│       ├── agent.py
│       ├── providers/
│       │   ├── mock.py
│       │   └── anthropic.py     # optional
│       ├── grader.py
│       ├── safety.py
│       └── eval_runner.py
├── tests/
│   ├── unit/
│   └── integration/
└── .github/
    └── workflows/
        ├── eval-pr.yml          # PR: eval + comment + check
        ├── eval-main.yml        # push main: same gates
        └── release.yml          # tag on success (workflow_dispatch or after main)
```

---

## 8. Milestones and tasks

Each milestone is independently shippable with acceptance criteria.

### M0 — Repo scaffold

| Task | Acceptance criteria |
| --- | --- |
| Python package with `pyproject.toml`, ruff/black optional | `pip install -e .` succeeds |
| `make test` runs empty pytest | CI green on scaffold |
| Document env vars in README | No secrets committed |

### M1 — Database and schema

| Task | Acceptance criteria |
| --- | --- |
| Vendor or generate sales CSV per §5 | LICENSE file in `data/raw/` |
| `scripts/build_database.py` creates DuckDB | Idempotent; checksum logged |
| `schema_v1.sql` + prompt-ready description | 3 manual SQL smoke queries run |

### M2 — Agent (offline-first)

| Task | Acceptance criteria |
| --- | --- |
| `MockProvider` maps question ids / keywords to SQL for dev | 5 demo questions return valid SELECTs |
| SQL safety module rejects non-SELECT | Unit tests for injection patterns |
| `AgentResult` from execute | Errors surfaced without stack traces to end user |

### M3 — Golden set and grader

| Task | Acceptance criteria |
| --- | --- |
| Author 100 cases in `cases.yaml` | YAML validates against JSON Schema |
| Grader compares result sets | Unit tests: row order, floats, NULLs |
| `python -m t2sql.eval_runner run --provider mock` | Produces `eval-report.json` + `.md` |

### M4 — Live LLM provider (optional path)

| Task | Acceptance criteria |
| --- | --- |
| `AnthropicProvider` (or generic OpenAI-compatible) | Works with env keys locally |
| Prompt template versioned `prompts/text_to_sql_v1.txt` | Changing prompt changes scores measurably |
| Document model IDs | Default off in CI |

### M5 — Promptfoo integration

| Task | Acceptance criteria |
| --- | --- |
| `promptfooconfig.yaml` runs suite via hook | `npx promptfoo eval` exits 0 on mock baseline |
| Output compatible with eval reports | Document in README |

### M6 — GitHub Actions CI gates

| Task | Acceptance criteria |
| --- | --- |
| `eval-pr.yml` on `pull_request` | Uploads artifacts; posts PR comment |
| Required check exposes pass/fail vs 90% | Branch protection doc in README |
| `eval-main.yml` on push to `main` | Same thresholds |

### M7 — Release tagging

| Task | Acceptance criteria |
| --- | --- |
| `release.yml` creates tag `v*` only if main eval passed | Failed gate → no tag |
| Release notes template with accuracy % | GitHub Release shows metric |

### M8 — Polish and portfolio narrative

| Task | Acceptance criteria |
| --- | --- |
| README: architecture diagram link, demo GIF optional | Reader can follow without Enny present |
| CONTRIBUTING: how to add a golden case | PR checklist includes eval |

---

## 9. Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| LLM non-determinism | Flaky CI | Mock provider in CI; temperature 0; optional live nightly only |
| Multiple valid SQL answers | False failures | Careful case authoring; document alternates; future: allow SQL variants list |
| API cost during development | Bill shock | Mock default; token budget in live profile; cap cases in dev |
| Dataset license ambiguity | Legal | Use known public samples + LICENSE file; prefer synthetic fallback |
| DuckDB vs model SQL dialect drift | Execution errors | Schema hints; few-shot examples in prompt; lint generated SQL |
| PR comment action permissions | Silent CI | Use `pull-requests: write` sparingly; fallback to job summary |
| Gaming the gate (overfit to 100) | Misleading metric | Publish category breakdown; rotate holdout set in v2 |
| Promptfoo/npm drift | Broken CI | Pin Promptfoo version; cache node modules |

---

## 10. Cost controls

| Control | Implementation |
| --- | --- |
| **Default CI uses mock** | `T2SQL_PROVIDER=mock`; no network calls to LLM APIs |
| **Fixture replay** | Record live responses once into `eval/fixtures/` (gitignored or sanitized); replay in CI optional |
| **No keys in GitHub** | Secrets only in repo settings for optional `workflow_dispatch` live eval |
| **Single DB build per job** | Cache DuckDB artifact between steps |
| **Case timeout** | e.g. 5s per SQL execution; 60s per case wall time in live mode |
| **Manual live workflow** | `workflow_dispatch` with `live: true` input; not on every PR |
| **Free tier friendly** | DuckDB local; GHA free minutes; Promptfoo OSS |

Estimated marginal cost at portfolio scale: **$0/month** with mock CI; live spot-checks of 100 questions on a small model occasional **&lt; $1** per run (order-of-magnitude, provider-dependent).

---

## 11. Security and compliance

- No secrets in repository; use GitHub Environments for optional live keys.
- SQL execution sandboxed via read-only SELECT policy and statement validator.
- Dependencies pinned in `pyproject.toml` / lockfile; Dependabot optional.
- AGPL/network copyleft datasets avoided unless license explicitly compatible.

---

## 12. Open questions (for implementation)

1. **Exact vendored dataset** — Superstore vs fully synthetic only (synthetic maximizes reproducibility).
2. **Promptfoo vs pure pytest** — Single runner may be enough; Promptfoo adds prompt diff UX.
3. **Whether to expose a Streamlit demo** — Nice for portfolio; out of scope unless M8 time permits.

---

## 13. References

- Instagram reel transcript (card 4): project inspiration — CI gates text-to-SQL.
- [DuckDB](https://duckdb.org/docs/)
- [Promptfoo](https://www.promptfoo.dev/docs/intro/)
- [GitHub Actions — workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- Tableau Sample — Superstore (public teaching dataset)

---

*End of SDD v1.*
# CLAUDE.md — LegacyBridge

## What this project is
LegacyBridge: a reliable AI agent over **legacy enterprise databases** (inventory `sicpt` + a 2000-era invoicing schema with documented defects). It has a secure MCP server, a semantic/ontology layer, a model-agnostic agent (planner / sql_writer / verifier) with human-in-the-loop writes, OpenTelemetry tracing with **SWAR** (Silently Wrong At Runtime) detection, reproducible evals, and an AWS deployment (Bedrock, Guardrails, Knowledge Bases, CDK).

The full roadmap is in `docs/PLAN.md`. **Work one phase at a time** and update its checkboxes when done.

## Stack
- Python 3.12, `uv`, `ruff`, `pytest`
- `mcp` (official SDK), `sqlglot`, `psycopg`, `pydantic`, `fastapi`
- LLM runtime profiles live in `config/models.yaml` (env vars in `.env.example`):
  - `local-qwen`: `openai_compat`, LM Studio at `http://localhost:1234/v1`, Qwen3.6-35B-A3B
  - `local-qwen4`: the same server and settings as `local-qwen`, Qwen4-35B-A3B (`LMSTUDIO_QWEN4_MODEL`); load one model at a time
  - `omniroute-free`: `openai_compat`, OmniRoute at `http://localhost:20128/v1`, free model combo with tool calling; `max_concurrency=1`, `retries=3` with backoff (ADR-010)
  - `bedrock-claude`: `bedrock_converse`, Claude Haiku 4.5 through the `us.` inference profile; credentials from the AWS environment (`aws login --profile <name>`; a session needs `botocore[crt]`), never from a file; prices copied from the AWS Price List (ADR-014)
- Postgres 16 in Docker; roles `lb_reader` (SELECT only) and `lb_writer` (approved writes only)
- OpenTelemetry → Phoenix (local, :6006) / CloudWatch (AWS)
- AWS CDK (Python) in `infra/`

## Commands
```bash
make db-up        # start postgres + observability stack
make seed         # deterministic seed (seed=42)
make db-reset     # drop & recreate
make test         # uv run pytest
make lint         # uv run ruff check . && uv run ruff format --check .
make eval-gate    # model-free regression gate (what CI runs): attacks, oracle, detector
make eval         # full evaluation, hours: both profiles + ablations on local-qwen, then the report
make eval-report  # rebuild evals/reports/ and docs/eval-report.md from stored results
make demo         # three-act demo, no model: a trap, attacks, a write that waits for a person
make demo-gif     # re-record docs/demo/demo.gif with vhs
make docs-check   # docs as code: links, citations, counts; README results block and cost model up to date
make infra-test   # CDK assertions on the synthesized template: no AWS credentials, no Docker
make synth        # cdk synth (the CLI is pinned in the Makefile)
make bootstrap    # once per account: creates the CDKToolkit stack. Needs explicit confirmation
make deploy       # cdk deploy + database init + document ingestion. Costs money while it exists
make destroy      # cdk destroy, then checks that nothing of the project is left
uv run python -m legacybridge.mcp_server    # MCP server (stdio)
uv run legacybridge ask "<question>" --profile local-qwen
```

## Conventions
- Source in `src/legacybridge/`; tests mirror the module path in `tests/`.
- Business rules and defects live in `src/legacybridge/semantic/ontology.yaml` and `docs/legacy-defects.md`, never hard-coded in prompts.
- Agent outputs are Pydantic models with `status ∈ {answered, needs_clarification, abstained, pending_approval}`.
- Every LLM call, tool call, and agent step emits an OTel span with `gen_ai.*` attributes plus `lb.*` custom attributes.
- A provider SDK (`boto3`, `botocore`, `openai`) is imported only under `src/legacybridge/llm/` and `src/legacybridge/aws/` (a test enforces it); the agent sees `llm/base.py` and `agent/guards.py` only.
- New architectural decisions → add `docs/adr/ADR-NNN-<slug>.md` before implementing, and a row in `docs/adr/README.md`.
- The results block of `README.md` and all of `docs/cost-model.md` are **generated** (`scripts/readme_results.py`, `scripts/cost_model.py`) from `evals/archive/`. Never edit them by hand: change the inputs and run them with `--write`. `make docs-check` fails when they drift.
- A claim in the docs about a count or a measured number has a test in `tests/test_docs.py`; add one when you add such a claim. The threat model cites tests as `file::test` and a test checks that they exist.
- Code, comments, and docs in English. The plan (`docs/PLAN.md`) is in Spanish.

## Hard rules
- Never write to the database outside the HITL approval flow.
- `omniroute-free` receives synthetic data only (ADR-010); never route real or customer data through it.
- Never weaken `sql_guard.py` to make a test pass; fix the test or the query.
- Never commit `.env`, credentials, or AWS account identifiers.
- Do not run `cdk deploy`, create AWS resources, or call paid APIs in bulk without explicit confirmation.
- Do not modify `evals/golden_set.yaml` expected results without asking; it is the source of truth.
- A phase is done only when its "Verificación" commands pass and its DoD is met.

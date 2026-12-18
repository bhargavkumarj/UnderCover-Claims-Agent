# UnderCover: Claims-Processing Agent Platform

An AI agent that works an insurance claims queue the way a claims handler does. It reads each claim, checks it against the policy and the claims manual, then approves with a payout, declines or refers it, and explains the decision. Handlers stay in control: large payouts wait for their sign-off, and every change to the agent has to pass an evaluation and a handler's approval.

UnderCover is a fictional travel insurer. All the data in `data/` is invented.

![CI](https://github.com/bhargavkumarj/UnderCover-Claims-Agent/actions/workflows/ci.yml/badge.svg)

## Architecture

```
                 Dashboard (React, Vite, TypeScript) + Copilot sidebar
                                   │  Supabase Auth (JWT)
                                   ▼
   ┌────────────────────── Backend (FastAPI, SQLAlchemy) ──────────────────────┐
   │ claims, payouts, decision records, runs, evaluations, versions, settings  │
   │ gates: handler JWT, agent API key  ·  Postgres (Supabase) / SQLite in tests│
   └───────────────▲────────────────────────────────────────────▲─────────────┘
                   │ tools as MCP, through AWS AgentCore Gateway │ invoke
                   │ (or directly, on a laptop)                  │
   ┌───────────────┴──────────── Agent (AgentCore Runtime) ──────┴────────────┐
   │ Dispatcher graph ──Send──► up to 25 claim graphs in parallel              │
   │                                                                           │
   │ Claim graph (LangGraph StateGraph, checkpointed to Postgres every step):  │
   │   screen ─► agent ⇄ tools ─► pay ─► remember                              │
   │     │                         └─► wait_for_handler  (interrupt(), HITL)   │
   │     └─► refer  (hidden instructions found)                                │
   │                                                                           │
   │ Improver agent: proposes config changes ─► handler approves ─► evaluated  │
   └───────────────┬───────────────────────────────────────────────────────────┘
                   │ MCP
   ┌───────────────▼──────────────┐    ┌─────────────────────────────────────┐
   │ Context layer (FastMCP,      │    │ AgentCore Memory (per customer)     │
   │ AWS Lambda): read-only       │    │ Langfuse (a trace per claim run)    │
   │ lookups, each citing source  │    └─────────────────────────────────────┘
   └──────────────────────────────┘
```

## What's in it

**The claim agent** (`agent/harness.py`, `agent/tools.py`)
- A hand-written LangGraph `StateGraph`. A second model first screens each claim for hidden instructions (prompt injection) using Structured Outputs, and refers any claim it flags.
- Tools for the claim, policy, claim history, payout calculation and decision record. The payout rules are deterministic code (`backend/payout.py`), not the model's arithmetic.
- State is saved to Postgres after every step (`PostgresSaver`, `durability="sync"`), so a claim carries on from where it stopped after a crash or redeploy.
- A payout over the approval limit pauses the graph with `interrupt()` until a handler signs it off or sends it back with a note.

**The dispatcher** (`agent/dispatcher.py`)
- A LangGraph graph with no model that fans out the queue with `Send`, caps concurrency with `max_concurrency`, and retries rate limits and timeouts with a `RetryPolicy`.

**The context layer** (`context/`)
- The business's reference data (glossary, data dictionary, plans, claim rules, reference data, policy wording, claims manual) served by a stateless **FastMCP** server with read-only tools: `lookup_term`, `describe_fields`, `get_plan`, `get_claim_rules`, `search_reference_data`, `search_documents` and `read_section`.
- Every answer names the file it came from, with that file's system, owner and review date, so each decision can be traced to its source.

**Tools through MCP** (`agent/gateway.py`, `agent/mcp_tools.py`)
- In production, the agent reaches both the backend and the context layer as MCP tools through **AWS AgentCore Gateway**, with SigV4-signed requests. A call the Gateway refuses goes back to the model as a refusal rather than crashing the run.
- The backend calls the agent with a 2 s connect / 15 s read timeout, retrying conflicts after 1, 2 and 4 seconds (`backend/runtime_calls.py`).

**Evaluation** (`backend/scoring.py`, `backend/judge.py`, `data/evals/`)
- A golden dataset of handlers' decisions on the 25 queued claims, a 25-claim held-out set, and two harder sets.
- Each evaluation measures decision accuracy, payout accuracy (within $1), the cost of mistakes (wrongful declines, wrongful approvals, needless referrals), the straight-through rate, model cost and time per claim. An LLM judge grades each explanation against the handler's reason.
- The agent's configuration (instructions, model, reasoning effort) is versioned. A new version is kept or rolled back by a fixed rule on its held-out scores (`backend/verdict.py`).
- An improver agent (LangChain `create_agent` with `HumanInTheLoopMiddleware`) proposes changes within a spending limit, and nothing it proposes takes effect until a senior handler approves it.

**The Copilot** (`agent/copilot/`)
- A second LangGraph agent in the dashboard's sidebar that answers handlers' questions, starts dispatches and evaluations, and asks for confirmation before any sign-off.

**Security**
- Every route but `health` has a single gate: a handler's Supabase JWT, checked against the project's public keys, or the agent's API key, compared in constant time. The key never stands in for a handler.
- Decision records are checked against the claims manual before they're saved, and payouts over the approval limit are refused before the claim is even read.

## Tech stack

Python 3.12 (uv) · LangGraph · LangChain · MCP (FastMCP, langchain-mcp-adapters) · FastAPI · SQLAlchemy · PostgreSQL (Supabase) · AWS Bedrock AgentCore (Runtime, Gateway, Memory, Identity) · AWS Lambda (Mangum) · OpenRouter · Langfuse · React · Vite · TypeScript · pytest · Vitest · Playwright · GitHub Actions

`docs/SPEC.md` has the business requirements, `docs/TECH_STACK.md` the detailed architecture and `docs/CODE_STANDARDS.md` the conventions.

## Running it locally

Needs Python 3.12 with [uv](https://docs.astral.sh/uv/), Node 26, an OpenRouter key and a Supabase project.

```bash
cp .env.example .env      # fill in the keys
uv sync
npm install
npm run seed              # load the claims, policies and documents
npm run dev               # backend :8000, agent :8080, copilot :8081, context layer :8006, dashboard
```

## Tests

```bash
uv run pytest -q -n auto  # 600+ backend, agent and context-layer tests, offline
npm run check:ts          # dashboard: prettier, eslint, tsc, vitest
npm run e2e               # Playwright end-to-end tests, with stand-ins for the agent and the judge
```

The Python tests run on SQLite with in-memory checkpoints and stand-ins for the models, so they need no keys. GitHub Actions runs them on every push (`.github/workflows/ci.yml`).

## Where this comes from

I built this while taking Ed Donner's course *AI FDE: The Forward Deployed Engineer & Agentic AI Architect*. The business scenario, its data and the product briefs come from the course, and the code follows the course's reference build, developed with a coding agent as the course teaches. This repository keeps only the product. My additions on top of the course:

- a GitHub Actions CI pipeline for the Python and dashboard checks
- `.env.example` documenting every setting
- a self-contained screening test in place of one that read a course notebook
- this README

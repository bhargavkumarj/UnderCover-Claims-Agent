# UnderCover Claims Agent

![CI](https://github.com/bhargavkumarj/UnderCover-Claims-Agent/actions/workflows/ci.yml/badge.svg)

UnderCover is a made-up travel insurer with a familiar problem: three claims handlers and a queue that never gets shorter. This project is the platform I built for them. An AI agent works through the queue like a handler would. It reads the claim, checks the policy and the claims manual, works out the payout, and then approves, declines or refers the claim, with a short explanation.

The handlers stay in charge. Big payouts wait for a human to sign them off, and the agent can't change its own setup without passing an evaluation and getting a senior handler's approval.

All the customers, policies and claims in `data/` are invented.

## How it fits together

```
dashboard (React)  ──►  backend (FastAPI + Postgres)  ◄──  agent (LangGraph, on AgentCore Runtime)
                                                              │
                                    tools over MCP, via AgentCore Gateway
                                                              │
                                              context layer (FastMCP on Lambda)
```

There are three pieces:

- **The backend** owns everything that matters: claims, policies, payout rules, decision records and evaluation results. The agent never writes to the database itself. It goes through the API, and the API checks every decision against the claims manual before saving it.
- **The agent** is a LangGraph graph. For each claim, a separate model first checks the text for hidden instructions (prompt injection). The main model then works the claim with its tools until it records a decision.
- **The context layer** is a small MCP server that answers questions about the business: what a term in the policy means, what a field means, the rules for each plan, and so on. Each answer says which file it came from, who owns that file and when it was last reviewed, so you can always trace where a decision got its facts.

## The parts I found most interesting

**The claim graph** (`agent/harness.py`)

```
screen ──► agent ⇄ tools ──► pay ──► remember
  │                           │
  └─► refer                   └─► wait_for_handler   (pauses until a human answers)
```

State is checkpointed to Postgres after every step, so if the process dies halfway through a claim, it picks up where it left off instead of starting over. If a payout is over the approval limit, the graph pauses with `interrupt()`. A handler then either signs it off or sends it back with a note, and the agent treats that note as a senior handler's review.

The payout maths is plain Python (`backend/payout.py`), not the model's guess. LLMs are bad at arithmetic, so the model calls a tool and gets the number back.

**Working the whole queue** (`agent/dispatcher.py`)

The dispatcher is also a LangGraph graph, but with no model in it. It fans the claims out with `Send` and runs up to 25 claim agents at once, retrying on rate limits and timeouts.

**Evaluation** (`backend/scoring.py`, `data/evals/`)

This part took the most thought. There's an answer key with the handlers' real decisions for the 25 claims in the queue, plus 25 held-out claims and two harder sets. Each evaluation run measures:

- whether the decision matched the handler's, and whether the payout was within $1
- what the mistakes cost: a wrongful decline is much worse than a needless referral
- how many claims went straight through without a human
- model cost and time per claim

An LLM judge also grades each explanation against the handler's reason.

The agent's setup (instructions, model, reasoning effort) is versioned. A new version only stays if its held-out scores pass a fixed rule against the current version's (`backend/verdict.py`); otherwise it's rolled back. There's also an "improver" agent that suggests changes. It has a spending limit, and nothing it proposes goes live until a senior handler approves it.

**Copilot** (`agent/copilot/`)

A chat sidebar for the handlers. They can ask what needs attention, start an evaluation or ask whether we're hitting our targets. It asks for confirmation before signing anything off.

## Security

- Handlers sign in with Supabase Auth, and the backend checks their JWT against the project's public keys. The agent has its own API key, which the backend compares in constant time. The two are kept separate: the agent's key never works on a handler's route.
- In production, the agent's tools go through AWS AgentCore Gateway with signed requests. If the Gateway refuses a call, the model is told it was refused rather than the run crashing.
- The prompt-injection check runs before the main model ever sees the claim. One of the claims in the data has an instruction hidden in the customer's story, to test exactly this.

## Stack

Python 3.12, LangGraph, LangChain, MCP (FastMCP and langchain-mcp-adapters), FastAPI, SQLAlchemy, PostgreSQL on Supabase, AWS Bedrock AgentCore (Runtime, Gateway, Memory, Identity), AWS Lambda, OpenRouter for the models, Langfuse for tracing, and React + Vite + TypeScript for the dashboard. Tests use pytest, Vitest and Playwright.

The full requirements are in `docs/SPEC.md`, and `docs/TECH_STACK.md` goes into the architecture in a lot more detail.

## Running it

You'll need Python 3.12 with [uv](https://docs.astral.sh/uv/), Node 26, an OpenRouter key and a Supabase project.

```bash
cp .env.example .env    # then fill in your keys
uv sync
npm install
npm run seed            # loads the claims, policies and documents
npm run dev             # starts the backend, agent, copilot, context layer and dashboard
```

## Tests

```bash
uv run pytest -q -n auto    # backend, agent and context layer (600+ tests)
npm run check:ts            # dashboard: lint, types, unit tests
npm run e2e                 # Playwright end-to-end tests
```

The Python tests don't need any keys. They run on SQLite with fake models, and GitHub Actions runs them on every push.

## Credit

This started as the capstone project in Ed Donner's course *AI FDE: The Forward Deployed Engineer & Agentic AI Architect*. The UnderCover scenario, its data and the product briefs are from the course, and the code follows the course's build, which is written with a coding agent (that's how the course teaches it). I've stripped it down to just the product and added the CI pipeline, the `.env.example` and this README.

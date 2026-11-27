# Legacy App Agent — ShopMaster 2.1 & LangChain Operations Assistant

A reference implementation and workshop demonstrating how to safely connect an AI agent to a messy, unreliable legacy enterprise application without letting API quirks, dirty data, or side effects break the user experience.

---

## Business Problem We Are Solving

Modern enterprises rely heavily on legacy systems (ERP, order management, inventory, and e-commerce backends) built years or decades ago. While businesses want AI assistants to automate customer-operations workflows—checking real stock, looking up customer histories, placing orders, and updating order statuses—**connecting an LLM directly to a legacy backend fails in practice**:

1. **Fragmented & Inconsistent APIs**: Legacy endpoints often mix response formats (JSON, XML, CSV, pipe-delimited text), pagination schemes, and key naming conventions, wasting tokens and causing frequent tool-calling failures.
2. **Dirty & Contradictory Data**: Operational databases accumulate inconsistent prices (`$24.50`, `1,299.00`, `N/A`), ambiguous booleans (`Y`, `1`, `true`, `null`), duplicate SKUs, multiple date formats, and stale flags (e.g., `in_stock` disagreeing with actual `QTY_ON_HAND`). An LLM reading raw responses can easily quote wrong stock or prices to customers.
3. **Brittle Auth, Rate Limits & Flakiness**: Custom session headers, short-lived single-session tokens, non-standard rate-limit headers, and transient `500` HTML error pages cause naive agents to crash mid-conversation.
4. **Unsafe Mutations & Duplicate Orders**: Legacy APIs frequently lack idempotency keys (a post-commit `500` can trick an agent into retrying and creating duplicate orders) and may even mutate state over `GET` requests. Relying on prompt instructions alone cannot guarantee safety for irreversible actions like creating or cancelling orders.

### Our Solution

This repository implements the **"Clean the mess in code, let the LLM do the thinking"** architecture:

- **Anti-Corruption Client & Parser Layer (`shopmaster/`)**: Handles custom auth (`X-SM-Session` auto-relogin), rate-limit backoff (`X-Retry-After-Ms`), safe retries, response parsing across JSON/XML/CSV/text, and deterministic data normalization into clean Pydantic models before the LLM ever sees a value.
- **Duplicate-Order & Data-Quality Protection**: Detects ambiguous stock (duplicate SKUs) and verifies order history after `UNCERTAIN_RESULT` errors before retrying writes.
- **Code-Enforced Human-in-the-Loop (HITL) Safety**: Write operations (`create_order`, `update_order_status`) are gated by `HumanInTheLoopMiddleware`, pausing execution until a human operator explicitly approves or rejects the action.
- **Dual Tool Delivery & Resilient Inference**: Exposes the same 8 operations as both native LangChain tools and an MCP server, paired with structured output (`AgentAnswer`) and optional model fallback (`ModelFallbackMiddleware`).

---

## Architecture Overview

```
┌─────────────────────────┐       ┌──────────────────────────────────────────────┐
│  User (Streamlit UI or  │──────▶│          shopmaster-agent (Python)           │
│      Terminal CLI)      │       │                                              │
└─────────────────────────┘       │  LangChain create_agent + HITL Middleware    │
                                  │       │                                      │
                                  │       ▼  (Native Tools or MCP stdio)         │
                                  │  shopmaster/ (Operations, Parsers, Client)   │
                                  │  • Normalizes prices, dates, booleans, SKUs  │
                                  │  • Handles auth, rate limits, safe retries   │
                                  └───────┬──────────────────────────────────────┘
                                          │ HTTP (/legacy/*)
                                          ▼
                                  ┌──────────────────────────────────────────────┐
                                  │       legacy-shop (Java / Quarkus)           │
                                  │  • Deliberately messy e-commerce backend     │
                                  │  • SQLite + JDBC + configurable chaos knobs  │
                                  └──────────────────────────────────────────────┘
```

### Repository Layout

| Directory | Description | Docs |
|---|---|---|
| `legacy-shop/` | ShopMaster 2.1 — Java 21 / Quarkus + plain JDBC + SQLite legacy API with intentional auth, format, data, and chaos quirks | [legacy-shop/README.md](legacy-shop/README.md) |
| `shopmaster-agent/` | Python LangChain agent (`create_agent`), anti-corruption client/parsers, MCP server, Streamlit chat UI, CLI, and test suite | [shopmaster-agent/README.md](shopmaster-agent/README.md) |

---

## Agent Capabilities (8 Operations)

Every tool returns a uniform JSON envelope (`{"ok": true, "data": ...}` or `{"ok": false, "error": ...}`) and never raises raw exceptions to the model.

| Type | Tool | Purpose |
|---|---|---|
| Read | `search_products` | Search products by name, normalized category, price, and stock flag |
| Read | `get_product` | Fetch full product details (`qty_on_hand`, weight, discontinued flag) |
| Read | `check_stock` | Check actual inventory by SKU and surface duplicate-SKU warnings |
| Read | `find_customer` | Look up customer records by email or ID and verify active status |
| Read | `list_orders` | List orders filtered by customer ID and/or status |
| Read | `get_order` | Fetch complete order details and line items (parsed from XML) |
| Write *(HITL)* | `create_order` | Create an order with human approval and post-commit duplicate detection |
| Write *(HITL)* | `update_order_status` | Transition order status (`NEW → PAID → SHIPPED → DELIVERED` or `CANCELLED`) with human approval |

---

## Quick Start

### Option 1: Full Stack with Docker Compose (Recommended)

Runs both `legacy-shop` (port `8080`) and `shopmaster-agent` Streamlit UI (port `8501`):

```bash
cd shopmaster-agent
cp .env.example .env          # Windows: copy .env.example .env — add your GROQ_API_KEY
docker compose up --build
```

Open **http://localhost:8501** in your browser.

Useful Docker commands (from `shopmaster-agent/`):

```bash
docker compose run --rm agent python run_agent.py   # Run terminal chat instead of browser UI
docker compose down                                 # Stop containers
docker compose down -v                              # Stop and reset seeded SQLite data
```

> **Note:** If you already started `legacy-shop` separately, run `cd legacy-shop && docker compose down` first to avoid container name (`legacy-shop`) and port (`8080`) conflicts.

### Option 2: Local Python Dev + Dockerized Shop

1. **Start the legacy shop** (in one terminal):
   ```bash
   cd legacy-shop
   docker compose up --build
   ```
   Verify health: `http://localhost:8080/legacy/ping.do` returns `PONG` (default credentials: `svc_agent` / `Winter2009!`).

2. **Set up and run the agent** (requires [uv](https://docs.astral.sh/uv/) and Python `>=3.11`):
   ```bash
   cd shopmaster-agent
   uv sync
   cp .env.example .env        # Add GROQ_API_KEY (and optional GOOGLE_API_KEY / LangSmith keys)
   uv run healthcheck.py
   ```

3. **Launch in your preferred mode**:
   ```bash
   uv run streamlit run app.py     # Browser chat UI (http://localhost:8501)
   uv run run_agent.py             # Terminal chat using native LangChain tools
   uv run run_agent.py --mcp       # Terminal chat using tools served via MCP (stdio)
   uv run show_tool_schemas.py     # Inspect exact tool schemas sent to the LLM
   ```

---

## Configuration & Model Setup

Key environment variables in `shopmaster-agent/.env` (see [shopmaster-agent/.env.example](shopmaster-agent/.env.example)):

- **Primary LLM**: `GROQ_API_KEY` and `LLM_MODEL` (default: `openai/gpt-oss-120b`).
- **Optional Fallback LLM**: Set `GOOGLE_API_KEY` and `FALLBACK_MODEL` (default: `gemma-4-31b-it`) to automatically route failed Groq calls to Gemma via `ModelFallbackMiddleware`.
- **Observability (Optional)**: `LANGCHAIN_TRACING_V2=true`, `LANGCHAIN_API_KEY`, `LANGCHAIN_PROJECT=shopmaster-agent`.

---

## Testing & Chaos / Failure Drills

### Automated Tests

```bash
cd shopmaster-agent
uv run pytest                        # 68 offline tests (fake shop + scripted fake LLM, no API key needed)
uv run pytest tests/test_live_api.py # 6 integration tests against a running legacy-shop instance
```

### Chaos Engineering Drills

Adjust environment variables in [legacy-shop/docker-compose.yml](legacy-shop/docker-compose.yml) to observe agent resilience under failure conditions:

| Variable | Example | Behavior Tested |
|---|---|---|
| `SHOP_TOKEN_TTL_SEC` | `"20"` | Token expires mid-session; client silently re-authenticates |
| `SHOP_RATE_MAX` | `"5"` | Triggers `503` + `X-Retry-After-Ms`; client backs off automatically |
| `SHOP_CHAOS_ERROR_RATE` | `"0.4"` | Random HTML `500` responses; read calls retry safely |
| `SHOP_CHAOS_POST_COMMIT_ERROR_RATE` | `"0.5"` | Order saves in DB but returns `500`; agent verifies history instead of duplicating |

For the full list of intentional legacy quirks and endpoints, read [legacy-shop/README.md](legacy-shop/README.md) and [shopmaster-agent/README.md](shopmaster-agent/README.md).

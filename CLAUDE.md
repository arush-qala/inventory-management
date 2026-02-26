# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo with GitHub integration - Full-stack application with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database).

## Critical Tool Usage Rules

### Subagents
Use the Task tool with these specialized subagents for appropriate tasks:

- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - Examples: Creating components, fixing reactivity issues, performance optimization, complex state management
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **Explore**: Use for understanding codebase structure, searching for patterns, or answering questions about how components work
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills
- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend` directory with pytest and FastAPI TestClient

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: Local branches only - use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded via `server/mock_data.py`

## Commands

### Start/Stop Servers
```bash
./scripts/start.sh   # Start both frontend and backend (logs to /tmp/inventory-*.log)
./scripts/stop.sh    # Stop both servers
```

### Backend (from `server/`)
```bash
uv sync                  # Install dependencies
uv run python main.py    # Start FastAPI on port 8001
```

### Frontend (from `client/`)
```bash
npm install       # Install dependencies
npm run dev       # Start Vite dev server on port 3000
npm run build     # Build to client/dist/
```

### Tests (from `tests/`)
```bash
uv run pytest -v                                     # Run all 51 tests
uv run pytest backend/test_orders.py -v              # Run single test file
uv run pytest backend/test_orders.py::test_name -v   # Run single test
uv run pytest --cov=../server --cov-report=html      # Run with coverage
```

## Architecture

### Data Flow
Filters in Vue UI → `client/src/api.js` (Axios) → FastAPI query params → In-memory filtering in `server/main.py` → Pydantic-validated responses → Vue computed properties render

### Filter System
4 global filters (Time Period, Warehouse, Category, Order Status) managed by `useFilters` composable. Applied as query params to every API call. Filters are hoisted in `App.vue` and passed down via props/composables.

- Time Period maps months to quarters in `main.py` (Q1=Jan-Mar, etc.)
- Inventory endpoints ignore the month filter (no time dimension on inventory)

### Frontend Structure
- **Views** (`client/src/views/`): Dashboard, Inventory, Orders, Demand, Spending, Reports — one per route
- **Components** (`client/src/components/`): FilterBar, modals, menus — reusable UI pieces
- **Composables** (`client/src/composables/`): `useFilters` (global filter state), `useAuth` (profile/auth state), `useI18n` (translations)
- **Locales** (`client/src/locales/`): `en.js` and `ja.js` — toggle via LanguageSwitcher component
- **Reactivity pattern**: Raw API data stored in `ref()` (`allOrders`, `inventoryItems`), derived/filtered data in `computed()`

### Backend Structure
`server/main.py` defines all FastAPI endpoints and Pydantic models. `server/mock_data.py` loads 7 JSON files from `server/data/` into module-level variables used across endpoints. No database — all filtering is in-memory Python.

### Test Structure
Tests in `tests/backend/` use FastAPI `TestClient` directly (no live server needed). `conftest.py` provides the shared client fixture. `pytest.ini` configures `testpaths = backend`.

## API Endpoints
- `GET /api/inventory` - Filters: warehouse, category
- `GET /api/orders` - Filters: warehouse, category, status, month
- `GET /api/dashboard/summary` - All filters
- `GET /api/demand`, `/api/backlog` - No filters
- `GET /api/spending/*` - Summary, monthly, categories, transactions

## Common Issues
1. Use unique keys in `v-for` (not `index`) — use `sku`, `month`, etc.
2. Validate dates before `.getMonth()` calls
3. Update Pydantic models in `server/main.py` when changing JSON data structure
4. Inventory filters don't support month (no time dimension)
5. Revenue goals: $800K/month single, $9.6M YTD all months

## Design System
- Colors: Slate/gray (`#0f172a`, `#64748b`, `#e2e8f0`); global styles in `client/src/App.vue`
- Status colors: green/blue/yellow/red
- Charts: Custom SVG, CSS Grid for layouts
- No emojis in UI

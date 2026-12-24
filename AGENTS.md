# Church Accounting App - Agent Guidelines

## Project Overview

Full-stack church accounting application with:
- **Client**: React + Vite (port 5173)
- **Server**: Express + Knex.js + PostgreSQL (port 4000)

## Build & Development Commands

### Package Manager

`pnpm` is not directly available on `PATH` in the Codex shell. Run it through
Corepack as `corepack pnpm`. Corepack is currently installed at
`/home/endian/.nvm/versions/node/v20.20.2/bin/corepack`.

### Client (`/client`)

```bash
corepack pnpm run dev      # Start Vite dev server with HMR
corepack pnpm run build    # Production build
corepack pnpm run preview  # Preview production build
```

### Server (`/server`)

```bash
corepack pnpm run dev              # Start with nodemon (auto-reload)
corepack pnpm run dev:test         # Start against test DB (used by Playwright)
corepack pnpm run start            # Production start
corepack pnpm run migrate          # Run pending migrations
corepack pnpm run migrate:status   # List migration status
corepack pnpm run migrate:rollback # Rollback last migration
corepack pnpm run seed             # Run seed files
corepack pnpm run db:reset         # Full DB reset: rollback all + migrate + seed
corepack pnpm run db:reset:test    # Same but targets the test DB (NODE_ENV=test)
```

### Running Tests

**Client** (`/client`) — Vitest + Browser Mode (headless Chromium via Playwright):

```bash
corepack pnpm run test              # Run all unit tests once
corepack pnpm run test:watch        # Watch mode (add --browser.headless=false to see browser)
corepack pnpm run test:coverage     # Coverage report (thresholds enforced)
corepack pnpm run e2e               # Playwright E2E against real test backend
corepack pnpm run e2e:ui            # Playwright UI mode
corepack pnpm run e2e:report        # Show last E2E HTML report
```

**Server** (`/server`) — Vitest:

```bash
corepack pnpm run test              # Run all server tests once
corepack pnpm run test:watch        # Watch mode
corepack pnpm run test:coverage     # Coverage report
```

### Client Test Conventions

- **Co-locate** tests with source: `Foo.tsx` ↔ `Foo.test.tsx` in the same directory.
- **Component tests** use `renderWithProviders` from `src/test/renderWithProviders.tsx` — do not call `vitest-browser-react`'s `render` directly except for trivial leaf components with no providers.
- **API calls** are intercepted by MSW — do not `vi.mock` axios or individual API modules. Add per-test overrides with `worker.use(http.get(...))`.
- **Selectors**: prefer `getByRole` / `getByText` / `getByLabelText`; avoid `data-testid` so unit and E2E selectors stay aligned.
- **E2E** lives in `client/e2e/` and runs against a real test backend (`corepack pnpm run dev:test`) with a freshly seeded test DB. Auth is bypassed via a signed JWT written to `storageState` in `e2e/global-setup.ts` — no Google OAuth in tests.

## Code Style Guidelines

### General Conventions

- **No comments** except JSDoc for complex functions or critical explanations
- **No emojis** in code (comments in docs/UX acceptable)
- **Single quotes** for strings (consistent throughout codebase)
- **Semicolons**: Server uses them, client omits them - follow file convention
- **Trailing commas** in multi-line objects/arrays

### Imports

**Client (ESM):**
```jsx
import { useState } from 'react';
import { useAuth }    from './context/AuthContext';  // Group by type
import client         from '../api/client';
```

**Server (CommonJS):**
```javascript
const express = require('express');
const helmet  = require('helmet');  // Align related imports
const db      = require('../db');
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `ProtectedRoute`, `FullScreenSpinner` |
| Files | PascalCase (components), camelCase (utils) | `AuthContext.jsx`, `client.js` |
| Functions | camelCase | `getBalanceSheet`, `handleLogin` |
| Variables | camelCase | `isInitialLoading`, `totalIncome` |
| Constants | UPPER_SNAKE_CASE | `BASE_URL`, `JWT_SECRET` |
| Database tables | snake_case, plural | `journal_entries`, `chart_of_accounts` |
| DB columns | snake_case | `created_at`, `user_id` |

### File Organization

**Client:**
```
src/
  api/          - Axios client + per-resource query hooks
  components/   - Reusable UI components
  context/      - React context providers (Auth, Date, Toast)
  pages/        - Route-level components
  test/         - renderWithProviders, MSW handlers/worker, vitest setup
  main.tsx      - Entry point
  App.tsx       - Root component with routes
e2e/
  tests/        - Playwright specs (*.anon.spec.ts = anonymous, rest = authenticated)
  global-setup.ts - DB reset + JWT auth fixture
  playwright.config.ts
```

**Server:**
```
server/
  db/           - Migrations, seeds, knex setup
  middleware/   - Express middleware (auth)
  routes/       - Route handlers (one per resource)
  services/     - Business logic layer
  index.ts      - Express app entry
  knexfile.js   - Knex configuration
```

### Component Patterns

**Client - Functional Components:**
```jsx
export default function ComponentName({ prop1, prop2 }) {
  // Hooks first
  const [state, setState] = useState(initialValue);
  
  // Callbacks with useCallback when needed
  const handler = useCallback(() => { ... }, [deps]);
  
  // Early returns for guards
  if (!condition) return null;
  
  return <JSX />;
}
```

**Server - Route Handlers:**
```javascript
router.get('/resource', auth, async (req, res, next) => {
  try {
    // Validate inputs early
    if (!param) return res.status(400).json({ error: 'Message' });
    
    // Business logic
    const result = await service.doWork(req.user.id);
    
    return res.json({ result });
  } catch (err) {
    next(err);  // Let global handler manage errors
  }
});
```

### Error Handling

**Server:**
- Use try/catch with `next(err)` for async route handlers
- Return specific HTTP status codes (400, 401, 403, 404, 500)
- Global error handler in `index.js` catches unhandled errors
- Log errors with `console.error(err)` before responding

**Client:**
- Axios interceptors handle 401 globally (clear auth, redirect to login)
- Use error boundaries for component-level errors
- Show user-friendly messages, log details to console

### Database Patterns

**Knex Usage:**
```javascript
// Use query builder, not raw SQL
const users = await db('users')
  .where({ is_active: true })
  .where('created_at', '>=', fromDate)
  .select('id', 'name', 'email')
  .orderBy('name', 'asc');

// For aggregates, use db.raw
db.raw('COALESCE(SUM(je.debit), 0) AS total_debit')

// Always use parameterized queries (Knex handles this)
```

**Money Handling:**
- Use `decimal.js` for all monetary calculations
- Never use native JavaScript numbers for currency
- Store as DECIMAL in PostgreSQL, convert to Decimal in JS

### Authentication

- Google OAuth for login (ID token verification)
- JWT for session (24h expiry)
- Token stored in localStorage (`church_token`)
- User data in localStorage (`church_user`)
- Middleware attaches `req.user` to authenticated requests

### Environment Variables

**Client (.env):**
- `VITE_GOOGLE_CLIENT_ID` - Google OAuth client ID
- `VITE_API_BASE_URL` - API base URL (default: `/api`)

**Server (.env):**
- `NODE_ENV` - environment (development/production)
- `PORT` - server port (default: 4000)
- `DATABASE_URL` - PostgreSQL connection string
- `JWT_SECRET` - JWT signing secret (use long random string)
- `GOOGLE_CLIENT_ID` - Google OAuth client ID
- `CLIENT_ORIGIN` - allowed CORS origin

## Architecture Notes

- **Proxy**: Dev server proxies `/api` to Express (port 4000)
- **CORS**: Server configured for specific origins only
- **Security**: Helmet for security headers, HTTPS via Tailscale in production
- **State**: React Query for server state, Context for auth
- **Routing**: React Router v6 with nested protected routes

## Common Tasks

**Add new API endpoint:**
1. Create route in `server/routes/<resource>.js`
2. Add service function in `server/services/<resource>.js`
3. Register route in `server/index.js`
4. Add auth middleware if protected

**Add new page:**
1. Create component in `client/src/pages/<Page>.jsx`
2. Add route in `client/src/App.jsx`
3. Add to navigation in `client/src/components/Layout.jsx`

**Database migration:**
1. `corepack pnpm --filter ./server run knex -- migrate:make <description>`
2. Edit migration file in `db/migrations/`
3. `corepack pnpm run migrate` to apply

<!-- code-review-graph MCP tools -->
## MCP Tools: code-review-graph

**This project has a knowledge graph. Start with the code-review-graph
MCP tools to narrow scope, then read the source.** The graph is cheaper than scanning files and
gives you structural context (callers, dependents, test coverage) that file search cannot.

### When to use graph tools FIRST

- **Exploring code**: `semantic_search_nodes_tool` or `query_graph_tool` instead of Grep
- **Understanding impact**: `get_impact_radius_tool` instead of manually tracing imports
- **Code review**: `detect_changes_tool` + `get_review_context_tool` instead of reading entire files
- **Finding relationships**: `query_graph_tool` with callers_of/callees_of/imports_of/tests_for
- **Architecture questions**: `get_architecture_overview_tool` + `list_communities_tool`

### Verify in the source

- Narrow scope with the graph, then read the source. Do not change code from graph output alone.
- For any non-trivial change, read the implementation and the relevant tests before concluding.
- Verify the exact source when touching behavior, database logic, migrations, retries, fallbacks,
  recovery, or compatibility code.
- When the graph and the source disagree, the source wins. The graph may be stale or may not
  model that relationship.
- An empty graph result can mean "not indexed" or "not statically visible", not "does not exist".

### Key Tools

| Tool | Use when |
| ------ | ---------- |
| `detect_changes_tool` | Reviewing code changes — gives risk-scored analysis |
| `get_review_context_tool` | Need source snippets for review — token-efficient |
| `get_impact_radius_tool` | Understanding blast radius of a change |
| `get_affected_flows_tool` | Finding which execution paths are impacted |
| `query_graph_tool` | Tracing callers, callees, imports, tests, dependencies |
| `semantic_search_nodes_tool` | Finding functions/classes by name or keyword |
| `get_architecture_overview_tool` | Understanding high-level codebase structure |
| `refactor_tool` | Planning renames, finding dead code |

### Workflow

1. The graph auto-updates on file changes (via hooks).
2. Use `detect_changes_tool` for code review.
3. Use `get_affected_flows_tool` to understand impact.
4. Use `query_graph_tool` pattern="tests_for" to check coverage.
<!-- /code-review-graph MCP tools -->

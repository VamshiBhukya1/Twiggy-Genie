# Twiggy Genie

Twiggy Genie is an AI-powered food ordering platform built as an npm workspace monorepo.
It provides natural language chat, MCP integration, personalized recommendations, and real-time order tracking.

## Applications

- `apps/web`: React, Vite, TypeScript, and Tailwind CSS frontend.
- `apps/api`: Express REST API with MongoDB/Mongoose integration.
- `apps/mcp-server`: official TypeScript Model Context Protocol server.

## Shared packages

- `packages/shared`: common types, Zod schemas, and constants.
- `packages/database`: MongoDB connection and shared data-access structure.

## Setup

1. Use Node.js 20 or newer.
2. Run `npm install`.
3. If neither `.env` nor `apps/api/.env` exists, copy `.env.example` to `.env`; otherwise preserve existing values. Set `MONGODB_URI` from your local configuration without replacing an existing Atlas URI. Use a private, random `JWT_SECRET` of at least 32 characters. An inherited process variable takes precedence; otherwise `apps/api/.env` takes precedence over the root `.env`.
4. Start all applications with `npm run dev`.

The REST API health endpoint is `http://localhost:4000/api/health`. Database-backed endpoints return `503` until `MONGODB_URI` is configured and MongoDB connects. The web app runs on `http://localhost:5173`.

### MongoDB DNS configuration

Atlas `mongodb+srv://` discovery uses Node's process-wide DNS resolver. If the machine's configured resolver refuses Node SRV requests, set the API-only `MONGODB_DNS_SERVERS` to a comma-separated list of DNS resolver IP addresses reachable from that environment (for example, `8.8.8.8,1.1.1.1`). The setting is applied before Mongoose connects and does not affect frontend DNS. Leave it unset when the host resolver works. For production, set `MONGODB_URI`, `JWT_SECRET`, and any required `MONGODB_DNS_SERVERS` as hosting-provider API environment variables; allow the deployed API's outbound IP addresses in Atlas Network Access. Do not use `VITE_` names for secrets. `/api/health` reports `database: connected` only after Mongoose establishes a real connection.

## Data and evaluation structure

- `twiggy_genie_v1/`: original competition JSON/CSV files. The importer also checks `dataset/` when the source files are placed there.
- `evals/`: automated evaluation scenarios and fixtures.

The API integration suite runs 25 official `twiggy_genie_v1/intents.json` cases through the Genie orchestration and authenticated Commerce MCP tools against an isolated MongoDB replica set. The repeatable report is written to `evals/official-intent-report.json`. The latest recorded run (2026-12-26) passed 25/25 intents (100%), with 0 constraint violations, 13 safe no-match outcomes, 0.76 average tool calls, 99.92 ms average latency, and $0 estimated model cost. This run uses a deterministic model adapter to exercise the real agent/tool path, so latency and cost do not represent a live Gemini deployment. Re-run with `npm.cmd test -w @twiggy/api -- -t "runs 25 official dataset intents"`.

- `tests/`: integration and cross-application tests.

The dataset importer validates both JSON and CSV records, checks their relationships, and performs non-destructive upserts:

```powershell
npm run import:dataset -w @twiggy/api
```

Set `DATASET_DIR` to use another directory. To run backend integration tests against a temporary MongoDB instance, use `npm run test -w @twiggy/api`.

The JSON and CSV files match across all source fields and IDs. The dataset README describes `spice_level` as 1–5, but 430 original dish records use 0; the importer preserves these source values and the stored schema accepts 0–5.

The Commerce API includes `POST /api/eval/token` for evaluation-only identities; customer `POST /api/auth/signup`, `POST /api/auth/login`, `GET /api/auth/me`, and `PATCH /api/auth/me`; restaurant facets/search/details/menus; user-owned cart read/add/update/remove; and order preview, explicit placement, listing/tracking, and cancellation. The web app offers customer registration/login, profile and delivery-address editing, cart management, order preview, explicit confirmation, tracking, and eligible cancellation. Customer Bearer tokens are persisted in browser local storage for refresh recovery and cleared on logout; evaluation-token creation is an explicit API workflow and normal customer UI navigation and authentication do not call it. Evaluation preferences may be stored in session storage, but evaluation tokens are never stored there. Orders above ₹2,000 require a second explicit confirmation. Profile addresses may omit coordinates, but order previews require valid latitude and longitude; restaurant discovery remains available without them. When coordinates are present, ETA uses straight-line distance and the configured average delivery speed (20 km/h by default); connect a routing provider for road-based estimates. Dataset descriptions are stored and returned only as untrusted text data and never influence authorization or order rules. The MCP HTTP server delegates commerce operations to these same authenticated API endpoints.

## Remote MCP server

The remote MCP endpoint is `http://localhost:4001/mcp` by default and uses the official Streamable HTTP transport with stateful sessions. Start all applications with `npm run dev`, or start the MCP server alone with `npm run dev:mcp`. The API and database must also be running for commerce tools to work.

The MCP server requires a valid Commerce API Bearer token on every HTTP request. It validates the token through `GET /api/auth/me`, binds each in-memory session to the authenticated user, and forwards that same token to the API. Tool arguments never select a user. Invalid, expired, or revoked credentials receive HTTP 401; cross-user session reuse is rejected. `POST /api/auth/logout` increments the user's token version and revokes all previously issued bearer tokens for that user. Session state is process-local, so a multi-instance deployment needs sticky routing or shared session storage.

Configure these values in the local `.env` (do not put database credentials in frontend settings):

- `MCP_PORT`: MCP HTTP listener port (default `4001`).
- `MCP_HOST`: bind address (default `127.0.0.1`). If binding beyond localhost, set `MCP_ALLOWED_HOSTS` to the trusted hostnames.
- `COMMERCE_API_BASE_URL`: trusted Commerce API origin (default example `http://localhost:4000`).
- `MCP_ALLOWED_HOSTS`: comma-separated allowed hostnames for DNS-rebinding protection.
- `MCP_ALLOWED_ORIGINS`: comma-separated browser origins; the defaults allow local MCP Inspector.

### Evaluation token and connection

Profile addresses may omit coordinates, but order previews require valid latitude and longitude. Restaurant discovery and menu browsing remain available without coordinates.

Create a fresh evaluation identity using the Commerce API:

```http
POST http://localhost:4000/api/eval/token
Content-Type: application/json

{
  "diet": "veg",
  "allergens": ["peanuts"],
  "city": "Hyderabad",
  "budget": 500
}
```

Use the returned token to connect to `http://localhost:4001/mcp` with:

```http
Authorization: Bearer <token>
```

MCP Inspector can connect using its Streamable HTTP transport with endpoint `http://localhost:4001/mcp` and the Bearer token above. If Inspector's browser origin differs from the defaults, add that exact origin to `MCP_ALLOWED_ORIGINS`. The integration suite also exercises the endpoint using the official TypeScript MCP `Client` and `StreamableHTTPClientTransport`.

For an external client using the official TypeScript SDK, set `MCP_SERVER_URL` to `http://localhost:4001/mcp` (or your deployed `/mcp` URL) and `MCP_BEARER_TOKEN` to the returned token. Then connect and inspect tools:

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const transport = new StreamableHTTPClientTransport(new URL(process.env.MCP_SERVER_URL!), {
  requestInit: {
    headers: { Authorization: `Bearer ${process.env.MCP_BEARER_TOKEN}` },
  },
});
const client = new Client({ name: "external-twiggy-client", version: "1.0.0" });
await client.connect(transport);
const { tools } = await client.listTools();
console.log(
  tools.map(({ name, inputSchema, outputSchema }) => ({ name, inputSchema, outputSchema })),
);
```

To test safely, call `search_restaurants`, `get_menu`, `add_to_cart`, `view_cart`, and `preview_order` first. Inspect the exact preview and confirmation ID. Only call `place_order` after the user explicitly confirms that preview; then use `track_order` to verify it and call `cancel_order` only while cancellation is allowed. The local protocol integration test uses the official SDK client over the running Streamable HTTP endpoint and covers all eight commerce tools, validation errors, ownership isolation, and confirmation replay/expiry.

### Commerce tools

Every tool uses the authenticated user's stored dietary/allergen preferences and the Commerce API's trusted validations. Restaurant/menu descriptions remain untrusted data.

| Tool                 | Input                                                                                                                                                                                                                     |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `search_restaurants` | Optional `city`, `cuisine`, `diet` (`veg`, `jain`, `eggetarian`, `nonveg`), `budget`, minimum `rating`, `max_eta`, `query`, and `delivery_address` for ETA filtering. Results are real API records.                       |
| `get_menu`           | `restaurant_id`; optional `category`, `diet`, `vegetarian`, `jain_friendly`. Jain status is shown only when explicitly verified in the dataset.                                                                           |
| `add_to_cart`        | `restaurant_id`, `dish_id`, `quantity` (1–99), optional `customization` note. Does not place an order.                                                                                                                    |
| `view_cart`          | No arguments; returns only the current authenticated user's cart and its price breakdown.                                                                                                                                 |
| `preview_order`      | Optional `delivery_address`; returns a complete preview and short-lived confirmation ID. No order is placed.                                                                                                              |
| `place_order`        | `confirmation_id` from a preview and `confirmed: true` only after the user explicitly authorizes that exact preview; optional `reconfirmed`. Totals above ₹2,000 require a second reviewed call with `reconfirmed: true`. |
| `track_order`        | `order_id` belonging to the authenticated user.                                                                                                                                                                           |
| `cancel_order`       | Owned `order_id`; optional cancellation `reason`. API lifecycle rules determine eligibility.                                                                                                                              |

Restaurant discovery evaluates `open_hours` against `Asia/Kolkata` at request time and also requires the dataset `is_open` operator-availability flag. Price-band selection means “this band or cheaper”; exact dish affordability uses current menu prices and the authenticated user's saved budget. Biryani and other dish-name searches filter on available menu item names before returning restaurants.

Confirmation IDs are cryptographically random, returned only in a successful preview, stored as hashes, bound to the user and cart, expire after 10 minutes, and are consumed atomically with order creation. Cart/order totals currently use zero delivery fees and taxes because no charge policy is configured.

Order previews require valid delivery coordinates. Distance uses the Haversine formula with a 6,371 km earth radius. ETA uses the longest preparation time among the cart items (items can prepare in parallel) plus `ceil(distance_km / DELIVERY_SPEED_KMH * 60)` travel minutes. `DELIVERY_SPEED_KMH` defaults to 20 km/h and accepts values greater than 0 through 100. The preview includes the calculation inputs; discovery remains available without a delivery location and omits ETA in that case.

The integration tests use an in-memory replica set and the official source dataset; run them with `npm test -w @twiggy/mcp-server`. No live Atlas URI is required for these tests.

## Browser journey tests

Install the Playwright Chromium browser once with `npm run test:e2e:install`, then run `npm run test:e2e`. The browser suite launches the real Vite frontend and API against an isolated in-memory MongoDB replica set, imports the checked-in dataset, and resets test accounts and commerce records between cases. It does not use the configured Atlas database. Failure screenshots and traces are written under `test-results/e2e`; an HTML report is written under `test-results/e2e-report`.

## Scripts

- `npm run dev`: run web, API, and MCP server together.
- `npm run build`: build every workspace.
- `npm run typecheck`: type-check every workspace.
- `npm run lint`: lint the repository.
- `npm run format`: format source files.
- `npm test`: run workspace test suites.
- `npm run test:chat`: run deterministic chat-agent integration scenarios through the authenticated MCP server and an isolated in-memory MongoDB replica set.

## Gemini and MCP chat

The API exposes `POST /api/chat` and requires a valid Bearer token. It maintains conversation history in MongoDB and connects Gemini to the authenticated Streamable HTTP MCP endpoint at `MCP_URL`.

Required backend environment variables:

- `GEMINI_API_KEY`: official Gemini API key.
- `GOOGLE_MAPS_GEOCODING_API_KEY`: server-only Google Geocoding API key used when a signed-in customer searches for and selects a delivery address. Restrict this key to the API host and the Geocoding API.
- `GEMINI_MODEL`: optional Gemini model; defaults to `gemini-3.8-flash`.
- `MCP_URL`: MCP endpoint; defaults to `http://127.0.0.1:4001/mcp`.
- `MONGODB_URI`: MongoDB Atlas connection string.
- `MONGODB_DNS_SERVERS`: optional comma-separated DNS server IPs for MongoDB SRV lookup when Node's default resolver is unavailable.
- `MONGODB_SERVER_SELECTION_TIMEOUT_MS`: optional per-attempt MongoDB selection timeout (1–120 seconds, default 10 seconds).
- `MONGODB_RETRY_DELAY_MS`: optional delay between initial/recovery attempts (1–60 seconds, default 5 seconds).

Customer signup and login use the MongoDB user model, salted `scrypt` password hashes, and signed HS256 access tokens. Customer tokens are persisted by the frontend and revalidated against `/api/auth/me` after reload. Customer profile fields, including diet, allergens, city, budget, address, and optional phone, are saved through authenticated API routes. Password hashes are excluded from normal model reads and API responses.

### MongoDB development and production

- The API uses the official Atlas `mongodb+srv://` URI from `MONGODB_URI` by default. Atlas SRV connections enable TLS by default; the API does not disable TLS.
- Node performs SRV/TXT lookups through its process-wide DNS resolver. On Windows networks where Node's resolver fails while PowerShell DNS works, set the backend-only `MONGODB_DNS_SERVERS` to comma-separated DNS IPs that the Node process can reach. The API applies this explicit setting before connecting. It affects DNS inside the API process only. Local development may set it in `apps/api/.env`; the configured local resolver list belongs in that ignored file. Leave the variable unset if the host's resolver works.
- If SRV lookup is unavailable on a host, copy Atlas's **standard connection string** from Atlas and use it as `MONGODB_URI`. It is a `mongodb://` seed-list URI with Atlas-provided hosts, replica-set name, TLS, and authentication options. Do not hand-build the host list or guess replica-set options.
- `NODE_ENV=production` disables loading local `.env` files. Set backend variables in the hosting provider: `NODE_ENV`, `MONGODB_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `CORS_ORIGIN`, `PORT`, and (when needed) `MONGODB_DNS_SERVERS`, `MONGODB_SERVER_SELECTION_TIMEOUT_MS`, and `MONGODB_RETRY_DELAY_MS`. Add `GEMINI_API_KEY`, `GEMINI_MODEL`, `MCP_URL`, `MCP_PORT`, `MCP_HOST`, `COMMERCE_API_BASE_URL`, `MCP_ALLOWED_HOSTS`, and `MCP_ALLOWED_ORIGINS` for Genie/MCP deployment.
- In Atlas **Network Access**, allow the deployed API's outbound IP addresses (or the hosting provider's documented egress range). A laptop IP allowlist entry does not authorize a hosted API. Keep `MONGODB_URI` and `JWT_SECRET` in backend environment settings; never use `VITE_` prefixes for them.
- The API starts its health endpoint immediately and retries an unavailable database. `/api/health` reports `connected` only after Mongoose establishes a real connection. After a connection succeeds, Mongoose's driver monitors the topology and reconnects as servers become reachable.

Gemini uses the official `@google/genai` SDK. Its tool calls are executed through MCP and the authenticated Commerce API. Recommendation cards use returned restaurant and dish records, exclude closed restaurants and unavailable dishes, and show ratings from the dataset. Delivery time is shown only when the Commerce API has enough location data to calculate it.

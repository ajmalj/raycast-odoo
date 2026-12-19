# Odoo Explorer for Raycast

Explore your Odoo workspace directly from Raycast. Instantly search sales orders, invoices, contacts, products, purchase orders, CRM leads, project tasks, helpdesk tickets, and application menus.

Switch between multiple Odoo instances, view record details, and open records in your browser — all through a fast, keyboard-first experience.

Designed for Odoo users, developers, consultants, and administrators who want quicker access to their business data.

Read-only: the extension never creates, modifies or deletes Odoo data.

## Features

- **Cross-model search** — **Search Odoo** opens straight to a search bar (no picker step). Typing 2+ characters queries all enabled models in parallel and groups results by model. Each model's results appear as soon as that model resolves (a slow model does not block the others); outdated responses are cancelled and ignored. Empty query shows shortcuts for the core models (Sale Orders, Invoices, Contacts, Products, Purchase Orders); CRM Leads, Project Tasks and Helpdesk Tickets are excluded from that initial shortcut list but remain available in cross-model search when enabled.
- **Menu search** — the same query also matches the Odoo menus visible to your user (e.g. `sales orders` → Sales / Orders) and opens the screen in Odoo. Menu results include **Save as Quicklink** (prefilled Raycast Quicklink with the menu URL/name/icon, ready for an alias/hotkey) and **Copy Menu URL**. The menu tree is loaded once per profile (`load_web_menus`), cached for 24h and filtered locally, so it adds no per-keystroke DB load. Menu loading is independent of record results: record results render immediately while menus populate progressively, and matching menus are listed in Odoo's menu sequence order.
- **Direct per-model commands** — Search Contacts, Search Products, Search Sale Orders, Search Invoices and Search Purchase Orders each open directly into a filtered search with their own Raycast alias/hotkey. CRM Leads, Project Tasks and Helpdesk Tickets have no separate root commands; enable them in Odoo Explorer Configuration → Model Settings to include them in cross-model Search Odoo. Root menu order: Search Odoo, Search Contacts, Search Products, Search Sale Orders, Search Invoices, Search Purchase Orders, Odoo Explorer Configuration.
- **Configurable models** — **Odoo Explorer Configuration → Model Settings** toggles which models participate in cross-model `Search Odoo`, reorders them and resets to defaults. Optional models include CRM Leads, Project Tasks and Helpdesk Tickets.
- **Easy settings access** — a single top-level **Odoo Explorer Configuration** command opens Manage Profiles, Model Settings and Extension Preferences; those configuration items are not repeated as separate root commands. Extension Preferences can also be opened from any command's action panel via Open Extension Preferences.
- **Smart filters** — per-model dropdowns (e.g. Quotations, Confirmed, To Invoice for sale orders; Customer Invoices, Vendor Bills for invoices).
- **Detail view** — inspect formatted record fields, copy the record JSON, open the record in Odoo, copy its URL or ID.
- **Multiple instances** — save several Odoo connection profiles and switch between them from any command.
- **Automatic API detection** — uses the Odoo 19+ JSON-2 API (`/json/2`) when available and falls back to legacy JSON-RPC (`/jsonrpc`) for older instances. You can also force a mode in extension preferences.
- **Metadata cache** — model field metadata (24h) and transport detection/multi-company checks (1h) are cached per profile; business records are not persisted by the extension. `Search Odoo` shows model shortcuts immediately and only fetches field metadata once you start typing; connection checks are reused for 30s while navigating between screens.
- **Read-only** — only `search_read`, `name_search`, `fields_get`, `read`, `search_count` and `load_web_menus` are used.

## Requirements

- Raycast on macOS or Windows (this extension declares `"platforms": ["macOS", "Windows"]` and uses only cross-platform extension APIs; Windows support requires Raycast 2.x).
- An Odoo instance (self-hosted or Odoo Online) and a user API key.
- Odoo 19+ uses the JSON-2 API; Odoo 14–18 uses legacy JSON-RPC.
- On Odoo Online, external API access requires a Custom plan. Self-hosted Odoo is not affected.

## Setup

1. In Odoo, click your avatar → **Preferences** → **Account Security** → **API Keys** → **New** to create an API key.
2. Run any Odoo Explorer command (or open **Odoo Explorer Configuration** → **Manage Profiles**) in Raycast.
3. Enter:
   - **Profile Name** — e.g. `Production`
   - **Odoo URL** — e.g. `https://mycompany.odoo.com` (a trailing `/odoo` or `/web` is stripped automatically). HTTPS is required for remote instances; plain HTTP is only allowed for loopback addresses (`localhost`, `127.0.0.1`, `::1`) when the development preference below is explicitly enabled.
   - **Database** — the database name
   - **User Login** — your Odoo login/email
   - **API Key** — the key created in step 1
4. Use **Test Connection** (⌘T on macOS, Ctrl+T on Windows) or save the profile. The extension detects the API mode automatically.

## Commands

| Command | Purpose |
| --- | --- |
| Search Odoo | Cross-model search: type 2+ characters to search all enabled models in parallel (up to 5 results per model), grouped by model section, plus matching visible Odoo menus in a Menus section. Empty query shows shortcuts for the core models (Sale Orders, Invoices, Contacts, Products, Purchase Orders); CRM Leads, Project Tasks and Helpdesk Tickets are excluded from that initial shortcut list but remain available in cross-model search when enabled. Results include **Search Only in <Model>** to open the filtered list with the query prefilled. |
| Search Contacts | Direct filtered search for `res.partner`. |
| Search Products | Direct filtered search for `product.product`. |
| Search Sale Orders | Direct filtered search for `sale.order`. |
| Search Invoices | Direct filtered search for `account.move`. |
| Search Purchase Orders | Direct filtered search for `purchase.order`. |
| Odoo Explorer Configuration | Top-level configuration hub: Manage Profiles (add/edit/test/switch connections), Model Settings (choose which models cross-model Search Odoo searches and their order) and Extension Preferences (API mode, result limit, localhost HTTP setting). |

### Aliases and hotkeys

Each command is a real Raycast command, so it gets its own alias and hotkey in Root Search (select the command → ⌘K on macOS / Ctrl+K on Windows → **Configure Command**, or Settings → Shortcuts). Suggested aliases:

- `odoo` → Search Odoo (cross-model)
- `ct` → Search Contacts
- `pr` → Search Products
- `so` → Search Sale Orders
- `inv` → Search Invoices
- `po` → Search Purchase Orders

CRM Leads, Project Tasks and Helpdesk Tickets are available only through cross-model **Search Odoo** when enabled in **Odoo Explorer Configuration → Model Settings** (they are not separate root commands). Direct model commands are static in the manifest and can be enabled/disabled in Raycast's Configure Extension.

### Supported models

| Model | Direct command default | Filters |
| --- | --- | --- |
| Sale Orders (`sale.order`) | Enabled | All, Quotations, Confirmed, To Invoice, Cancelled; Done only where `state` supports `done` (Odoo ≤16) |
| Invoices (`account.move`) | Enabled | All, Customer Invoices, Customer Credit Notes, Vendor Bills, Vendor Refunds |
| Contacts (`res.partner`) | Enabled | All, Companies, Contacts; Customers/Vendors require `customer_rank`/`supplier_rank` (Accounting/Invoicing) |
| Products (`product.product`) | Enabled | All, Goods, Services |
| Purchase Orders (`purchase.order`) | Enabled | All, RFQs, To Approve, Purchase Orders, Cancelled; Done only where `state` supports `done` (Odoo ≤18) |
| CRM Leads (`crm.lead`) | No direct command; enable in Model Settings | All, Leads, Opportunities, Won, Lost (Won requires `stage_id` metadata) |
| Project Tasks (`project.task`) | No direct command; enable in Model Settings | All; Open/In Progress/Done/Cancelled require `state` (Odoo 17+) |
| Helpdesk Tickets (`helpdesk.ticket`) | No direct command; enable in Model Settings | All, Open, Closed |

**Metadata-aware filters:** every filter domain is validated against `fields_get` before use (field existence, and for selection fields the allowed values). Unsupported filters are hidden from the dropdown and are never sent to Odoo, so a filter that does not exist on an installed Odoo version or app cannot produce an empty/erroring query; "All" is always available. If metadata cannot be loaded, the configured filters are used unchanged.

Rows are kept minimal for search: **title** (record name/reference), **subtitle** (1–2 identifiers such as customer, email or internal reference) and **status/type accessories only**. Monetary amounts, prices, expected revenue and on-hand/forecast quantities are deliberately excluded from rows and from list requests.

**Detail view** is also search-focused: it loads only the record's identifying fields — title/reference, subtitle identifiers, configured search fields (e.g. customer reference, origin, email, VAT, barcode), status/type columns and company (when configured) — instead of every readable field. `detailFields` in a model config can override this list. "Copy JSON" copies this same minimal subset.

**Multi-company:** the extension checks the companies accessible to the profile's Odoo user (`res.company`, cached per profile). If more than one company is accessible, rows for company-scoped models (sale orders, invoices, products, purchase orders, CRM leads, project tasks, helpdesk tickets) show the record's company name as an extra accessory whenever the record has a company. Contacts are excluded (`res.partner.company_id` is the partner's own company, not a record owner). If detection fails, it falls back to single-company display. Record rules still apply; there is no company filter/context selector yet.

Record list items support: Open in Odoo, View Details, Copy Name, Copy Record URL, Copy ID, Refresh (⌘R / Ctrl+R), Switch Profile and Open Extension Preferences. The detail view supports Open in Odoo, Copy Record URL, Copy JSON (the minimal detail subset), Copy ID, Refresh, Switch Profile and Open Extension Preferences. In cross-model results, **Search Only in <Model>** (⌘⇧F / Ctrl+Shift+F) opens that model's filtered list with the current query.

## Preferences

- **Odoo API Mode** — `Auto` (default), `JSON-2 (Odoo 19+)` or `Legacy JSON-RPC`.
- **Maximum Results** — `25`, `50` (default) or `100` records per search.
- **Allow HTTP for localhost (development only)** — disabled by default. Explicitly permits plain HTTP connections to loopback addresses (`localhost`, `127.0.0.1`, `::1`) for local development. HTTPS is always required for remote Odoo instances.

## Permissions

- **Network:** only connects to the Odoo instance URL configured in the active profile. HTTPS is enforced for remote instances (HTTP only for loopback with the explicit development preference); redirects are never followed. No telemetry, analytics, third-party services, or external assets are used.
- **Odoo access:** read-only calls only (`search_read`, `name_search`, `fields_get`, `read`, `search_count`, `load_web_menus`). No create/write/unlink, no sudo, no direct SQL. Odoo ACLs, record rules and multi-company rules are enforced for the profile's user.
- **Local storage:** profiles are stored in Raycast `LocalStorage` (Raycast's local encrypted database, extension-scoped); non-secret metadata is stored in Raycast `Cache`. No filesystem, shell, AppleScript, native modules, or system Keychain access is used.
- **Background/AI:** no background commands, AI tools, or MCP server are declared; clipboard actions run only on explicit user action.

## Compatibility

| Odoo version | API transport | Notes |
| --- | --- | --- |
| Odoo 19+ | JSON-2 (`/json/2`) preferred; legacy JSON-RPC fallback | Full model search, details, filters and menu search |
| Odoo 14–18 | Legacy JSON-RPC (`/jsonrpc`) | Same features; filters and fields are validated against `fields_get` |
| Odoo 14 | Legacy JSON-RPC | Menu search is unavailable (`load_web_menus` absent); records still work |
| Odoo Online | JSON-2 / legacy as available | External API access requires a Custom plan |
| Platforms | macOS, Windows | Windows requires Raycast 2.x; shortcuts use cross-platform definitions |

- Filters, columns, search fields and detail fields are validated against `fields_get` metadata; unsupported fields/values (e.g. Sale Done on Odoo 17+, Purchase Done on Odoo 19, Project Task state filters before Odoo 17, Contacts Customers/Vendors without Accounting) are hidden or omitted automatically.
- URL handling supports both modern `/odoo/...` and legacy `/web#...` Odoo browser URLs, and rejects URLs with embedded credentials.
- **Verification note:** compatibility is covered by unit tests, mocked transports and local HTTP integration tests. Live smoke tests against Odoo 18/19 instances were not performed in this environment.

## Security

- **Network / HTTPS:** the extension only talks to the Odoo URL configured in the active profile. There is no telemetry, analytics, or third-party service, and no external assets are loaded. **HTTPS is enforced for remote Odoo instances**; plain HTTP is rejected because it sends the login and API key in cleartext. The only exception is an explicit opt-in for loopback addresses (`localhost`, `127.0.0.1`, `::1`) via the "Allow HTTP for localhost (development only)" preference. Both new and existing profiles are validated before any credentials are transmitted.
- **Redirects:** authenticated API requests never follow redirects. If Odoo (or a proxy in front of it) responds with a redirect — including cross-origin redirects or HTTPS-to-HTTP downgrades — the request is blocked before any credentials are forwarded, and you are asked to update the profile to the correct final Odoo base URL.
- **Read-only:** only `search_read`, `name_search`, `fields_get`, `read`, `search_count` and `load_web_menus` are called. No create/write/unlink operations, no sudo, no direct SQL. Odoo enforces ACLs, record rules and multi-company rules for the profile's user.
- **Credentials:** profiles (URL, database, login, API key) are stored via Raycast `LocalStorage`, which Raycast documents as a **local encrypted database** scoped to the extension (other extensions cannot read it). The extension does not implement custom encryption or access the system Keychain. API keys are never written to the metadata cache, never logged, never placed in URLs, and never included in error messages; the profile form masks the key.
- **URLs and errors:** URLs containing embedded credentials (`user:pass@host`) are rejected and are never stored or displayed. Pasted Odoo browser URLs (including `/odoo/...` and `/web#...`) are reduced to the deployment base URL. Server error text is stripped of HTML, markdown-escaped, and truncated before display.
- **Least privilege:** use a dedicated Odoo user with the minimum access rights needed (ideally read-only groups), and a revocable per-user API key that can be rotated or revoked in Odoo at any time. The extension is read-only, but an Odoo API key inherits the permissions of the associated Odoo user — a stolen key is not limited to the read-only operations this extension performs.
- **Data handling:** record lists are fetched with `usePromise` and are **not** persisted by the extension. The disk `Cache` holds only model field metadata (field names, types, selection labels), transport mode and multi-company flag, under a per-profile namespace. Deleting a profile removes it from LocalStorage and clears that profile's cache; it does **not** revoke the API key in Odoo. "Copy JSON" and "Copy Record URL" write to the clipboard on explicit user action (clipboard managers may retain them).
- **UI hardening:** detail-view values are markdown-escaped so record data cannot render links, images or formatting in Raycast. HTML fields are stripped to plain text before display.
- **Menus:** menu entries come from `ir.ui.menu.load_web_menus`, which returns only the menus visible to the profile's user; only window/client navigation actions are included (server actions and reports are excluded). Opening a menu opens its Odoo URL in the browser; nothing is executed by the extension.
- **Threat-model limits:** Raycast's local encrypted database protects `LocalStorage` per Raycast's documentation, but anyone with access to your unlocked macOS or Windows user account (or backups that include Raycast's data) may still be able to access saved profiles. This extension is not a substitute for OS account security; use a least-privilege, revocable Odoo API key. The metadata `Cache` holds only non-secret schema/transport/multi-company/menu data under a per-profile namespace.
- **Dependencies:** keep `@raycast/api`, `@raycast/utils` and dev dependencies updated; run `npm audit` periodically.

## Development

```bash
npm install
npm run dev        # run in Raycast during development
npm test           # unit tests (Vitest)
npm run typecheck  # TypeScript
npm run build      # Raycast build
npm run lint       # Raycast lint (also validates package.json author)
```

The extension uses only cross-platform Raycast APIs and Node `fetch` (no shell, filesystem, AppleScript or native modules). Keyboard shortcuts use `Keyboard.Shortcut.Common` or platform-specific definitions so they work on both macOS and Windows. Development requires Node.js 22.22.2 or later (enforced by `engines` in `package.json` and required by the Raycast CLI for `@raycast/api` 2.x).

> `npm run lint` validates the `author` field in `package.json` against the Raycast user directory (currently `4ajmal`).

### Architecture

```
src/search-*.tsx, src/configuration.tsx   Thin command entry points
src/components/                             SearchOdoo (cross-model), RecordList, RecordListItem,
                                            RecordDetail, ConfigurationView, ModelSettingsView, ConnectionGuard,
                                            ProfileForm, ProfileSwitcher, ErrorView
src/models/                                 ModelConfig definitions + registry (priority order)
src/lib/
  client.ts                                 OdooClient facade (search, read, fields, menus, cache, dedupe)
  menus.ts                                  Menu normalization, local search, Odoo menu URL builder
  search-stream.ts / search-state.ts        Per-model streaming results and loading/empty-state logic
  connection-cache.ts                       Short-lived connection verification cache (profile id + credential hash)
  transport/http.ts                         Secure fetch wrapper (HTTPS/loopback validation, redirect blocking, error sanitization)
  transport/json2.ts                        Odoo 19+ JSON-2 API
  transport/jsonrpc.ts                      Legacy JSON-RPC API (deduplicated concurrent authentication)
  transport/detect.ts                       Auto-detection with legacy fallback
  domain.ts / format.ts / url.ts / detail.ts Pure, unit-tested helpers
  profiles.ts / storage.ts                  Profile CRUD over a KeyValueStore
  raycast-storage.ts / raycast-preferences.ts Raycast LocalStorage/Cache/Preferences adapters
  model-settings.ts                         Enabled models, order, last-used persistence
  cache.ts / raycast-cache.ts               Metadata cache abstraction + Raycast disk adapter
  errors.ts                                 Typed OdooError, sanitized user-facing messages
```

## Limitations and roadmap

- Read-only: no create/write/confirm actions yet.
- Custom model browser (any model from `ir.model`, saved custom model configs) is planned for the next phase; the `ModelConfig` registry and `fields_get` filtering already support arbitrary models.
- Cross-model search shows up to 5 results per model and requires at least 2 characters; failed models (e.g. an app not installed) are skipped and noted when nothing matches.
- Raycast commands are static in `package.json`, so Odoo Explorer Configuration → Model Settings controls the models inside cross-model Search Odoo rather than adding/removing root commands; use Raycast's Configure Extension to enable/disable direct commands.
- Multi-company scoping (company selector / `allowed_company_ids` context) is not implemented yet; a multi-company user sees records from all companies their Odoo user is allowed to access, enforced by Odoo record rules.
- Detail view shows only identifying/search/status fields by default (not all readable fields); many2many/one2many values appear only if explicitly configured via `detailFields`.
- Fields that do not exist on a given Odoo version are filtered out automatically using `fields_get`, and filter dropdowns are validated against metadata so unsupported fields/values (e.g. Sale Done on Odoo 17+, Purchase Done on Odoo 19, Project Task state filters before Odoo 17, Contacts Customers/Vendors without Accounting) are hidden rather than producing empty/erroring queries.
- Product list rows and detail views request only identifying fields and do not display on-hand/forecast stock quantities; product search and details still work for users without Inventory access.
- Search errors (validation/server/auth/etc.) are shown inside the results list with the search bar and filter dropdown still available, so the query or filter can be changed without leaving the command.
- Verification was performed with unit tests, mocked transports and local HTTP integration servers, not against live Odoo 18/19 instances.

## Troubleshooting

- **Authentication Failed** — check the login and API key, and confirm the database name.
- **External API Not Available** — Odoo Online Standard/One App Free plans do not allow external API access; self-hosted instances are unaffected.
- **Not Found / Record Not Found** — the model/app may not be installed, or the specific record was deleted or is not accessible.
- **Insecure Connection** — remote instances must use `https://`; plain HTTP is only allowed for localhost when the development preference is enabled. URLs with embedded credentials are rejected.
- **Redirect Blocked** — update the profile URL to the final Odoo base URL; authenticated requests never follow redirects.
- **Access Denied** — the Odoo user lacks read access to that model or record.
- **Connection Error** — verify the instance URL and network connectivity.

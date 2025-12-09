# Changelog

All notable changes to DO Manager.

---

## [Unreleased]

### Added
- **Centralized Error Logging System** - Full integration of structured error logging across all worker modules
  - **Converted 89 ad-hoc console calls** to use centralized `error-logger.ts` utility
  - **Routes converted** (14 files): storage, namespaces, backup, instances, webhooks, alarms, queries, metrics, batch, health, search, jobs, diff, export
  - **Utilities converted** (4 files): auth, helpers, webhooks, index.ts
  - **Module-prefixed error codes**: `NS` (namespaces), `INST` (instances), `STG` (storage), `ALM` (alarms), `BKP` (backup), `BCH` (batch), `SRC` (search), `MTR` (metrics), `JOB` (jobs), `WHK` (webhooks), `AUTH` (auth), `HLT` (health), `QRY` (queries), `DIF` (diff), `EXP` (export)
  - **Severity levels**: error, warning, info
  - **Automatic webhook triggers** for critical errors and job failures
  - **Consistent log format**: `[LEVEL] [module] [CODE] message (context)`
  - **Stack trace capture** for debugging
  - **Context-rich metadata**: module, operation, namespaceId, instanceId, userId
  - **Zero console calls in routes** — all routing logic uses centralized logger
  - **Intentional exceptions** documented in webhooks.ts (circular dependency) and helpers.ts (no env access)

### Changed
- **Maximum TypeScript Strictness** - All strict type-checking options enabled
  - All `strict` family options explicitly enabled
  - `exactOptionalPropertyTypes: true`
  - `noUncheckedIndexedAccess: true`
  - `noImplicitOverride: true`
  - `noPropertyAccessFromIndexSignature: true`
  - `noImplicitReturns: true`
  - `noFallthroughCasesInSwitch: true`
  - `allowUnusedLabels: false`
  - `allowUnreachableCode: false`
  - `noUncheckedSideEffectImports: true`
  - `useUnknownInCatchVariables: true`
  - `forceConsistentCasingInFileNames: true`
  - `verbatimModuleSyntax: true` (worker)
- **Maximum ESLint Strictness** - Using `strictTypeChecked` + `stylisticTypeChecked` rulesets
  - `@typescript-eslint/explicit-function-return-type` - Require explicit return types
  - `@typescript-eslint/strict-boolean-expressions` - Enforce strict boolean expressions
  - `@typescript-eslint/prefer-nullish-coalescing` - Enforce `??` over `||`
  - `@typescript-eslint/prefer-optional-chain` - Enforce `?.` syntax
  - `@typescript-eslint/consistent-type-imports` - Enforce `type` imports
  - `@typescript-eslint/consistent-type-exports` - Enforce `type` exports
  - `@typescript-eslint/no-unsafe-*` rules - All enabled for strict `any` handling
  - `@typescript-eslint/prefer-regexp-exec` - Prefer `RegExp.exec()` over `String.match()`
  - `@typescript-eslint/array-type` - Enforce `T[]` over `Array<T>`
- **Code Quality Improvements**
  - Fixed all `exactOptionalPropertyTypes` violations using conditional spreads
  - Separated non-component exports for React Fast Refresh compatibility
  - Created `lib/instanceColors.ts` and `lib/storageUtils.ts` utility modules
  - Converted all `String.match()` to `RegExp.exec()` for performance
  - Converted all `Array<T>` to `T[]` for consistency
  - Replaced all `||` with `??` for nullish coalescing
  - Converted all validation checks to optional chaining
  - Fixed index signature property access to use bracket notation
- **Build Optimization**: Reduced bundle size and improved initial page load
  - Replaced 2MB Vite placeholder favicon with inline SVG data URI (~300 bytes)
  - Implemented lazy loading for tab-based feature components with React.lazy and Suspense:
    - HealthDashboard, JobHistory, MetricsDashboard, GlobalSearch, WebhookManager now load on-demand
    - Added loading spinner fallback during chunk loading
  - Main bundle reduced from 398KB → 360KB (-10%)
  - ~42KB of feature code now loads only when respective tabs are accessed

---

## [1.0.0] - 2025-11-29

**Initial Public Release**

First stable release of DO Manager — a full-featured web application for managing Cloudflare Durable Objects with enterprise-grade authentication via Cloudflare Access (Zero Trust).

### Features

#### Namespace Management
- Auto-discover DO namespaces from Cloudflare API
- Manual configuration for custom setups
- Clone namespace configurations
- Download namespace settings as JSON
- System namespace filtering (kv-manager, d1-manager, do-manager)
- Real-time search & filter by name, class name, or script name
- Support for SQLite and KV storage backends

#### Instance Management
- Track DO instances by name or hex ID
- Create new instances with custom names
- Clone instances with full storage copy
- Download instance storage as JSON
- Real-time search & filter by instance name or object ID
- Color tags for visual organization (9 preset colors)
- Instance diff — compare storage between two instances

#### SQL Console (SQLite-backed DOs)
- Execute raw SQL queries against SQLite storage
- Query Builder with pre-built templates:
  - Select All Rows, Row Count, Table Schema
  - List All Tables, List Indexes, Sample Rows
  - Create Table boilerplate
- Saved queries per namespace
- Query history for quick access
- Sortable results table

#### Multi-Select & Batch Operations
- Always-visible checkboxes on lists
- Batch download (namespaces) — ZIP with manifest
- Batch download (instances) — ZIP with manifest
- Batch download (keys) — JSON with metadata
- Batch delete with confirmation
- Batch backup to R2 with progress tracking
- Compare exactly 2 instances side-by-side
- Floating selection toolbar with count and actions

#### Storage Management
- Key search & filter
- Multi-select keys for batch operations
- Batch export keys as JSON
- Batch delete keys
- Import keys from JSON files
- View/edit storage values with JSON support
- Clickable key rows for easy editing

#### Admin Hook System
- NPM package (`do-manager-admin-hooks`) for easy integration
- Copy-paste template option for custom setups
- Support for both SQLite and KV backends
- Full endpoint documentation

#### Alarms
- View current alarm state
- Set new alarms with date/time picker
- Delete existing alarms

#### R2 Backup & Restore
- Snapshot DO storage to R2
- Browse backup history
- Restore from any backup with auto-refresh

#### Metrics Dashboard
- Request volume over time
- Storage usage visualization
- CPU time metrics (average and total)

#### Global Search
- Cross-namespace key search
- Value search within JSON
- Namespace filtering
- Result grouping by namespace
- Match highlighting
- Value previews
- Job tracking integration

#### Job History
- Comprehensive operation tracking:
  - Namespace operations (create, delete, clone, download)
  - Instance operations (create, delete, clone, download)
  - Storage key operations (CRUD, batch delete, batch export, import)
  - Alarm management (set, delete)
  - Backup/restore operations
  - Search operations (key search, value search)
- View status, progress, and timing
- Error details for failed operations
- Filter by status or namespace

#### Webhook Notifications
- Event-driven webhooks for key events:
  - `backup_complete`, `restore_complete`
  - `alarm_set`, `alarm_deleted`
  - `job_failed`, `batch_complete`
- Optional HMAC signature verification
- Test webhook endpoint connectivity

#### Health Dashboard
- System overview (namespaces, instances, alarms)
- Stale instance detection (7+ days inactive)
- Storage quota alerts (80% warning, 90% critical of 10GB limit)
- Active alarms with countdown timers
- Aggregate storage usage summary
- Recent activity timeline (24h/7d)

#### User Experience
- Dark/Light/System theme modes
- Responsive design
- Enterprise auth via Cloudflare Access
- Accessible UI with proper ARIA attributes

### Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Frontend** | React 19.2.0, TypeScript 5.9.3, Vite 7.2.4, Tailwind CSS 4.1.17, shadcn/ui |
| **Backend** | Cloudflare Workers, D1, R2, Zero Trust |

### Deployment Options

- **Cloudflare Workers** — Native deployment
- **Docker** — Self-hosted container (`writenotenow/do-manager`)

---

## Links

- [GitHub Repository](https://github.com/neverinfamous/do-manager)
- [Live Demo](https://do.adamic.tech/)
- [Docker Hub](https://hub.docker.com/r/writenotenow/do-manager)
- [Admin Hooks NPM Package](https://www.npmjs.com/package/do-manager-admin-hooks)


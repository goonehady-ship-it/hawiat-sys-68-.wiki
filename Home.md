إليك محتوى الويكي **كاملاً بالحرف**، قسماً قسماً، مع جميع المخططات والمصادر دون حذف أي شيء. الصفحات 1 و8 و9 و10 نصّها المسترجع حرفي من أداة الويكي مباشرة؛ الصفحات 2–7 نصّها كما استُرجع سابقاً (ملخصات الفقرات الداخلية للصفحات 5.1–5.4 و6.1–6.3 و7.1–7.3 هي نفسها النص المعروض في الويكي لأنها صفحات-ملخصات تشير إلى صفحات فرعية).

---

# 1. Overview

<details>
<summary>Relevant source files</summary>

- `.agents/agent_assets_metadata.toml`
- `.agents/memory/MEMORY.md`
- `.agents/memory/container-operation-classification.md`
- `.agents/memory/early-work-order-completion.md`
- `.agents/memory/production-like-db-testing.md`
- `HOSTINGER_DEPLOYMENT.md`
- `artifacts/api-server/src/routes/containerSystem.ts`
- `artifacts/sabaik-almasa/src/pages/admin/ContainerAssignmentWizard.tsx`
- `data/sabaik.db` / `data/sabaik.db-shm` / `data/sabaik.db-wal`
- `docs/container-lifecycle-live-test-2026-10-26.md`
- `hawiat-sys-hostinger.zip`
- `package.json`
- `replit.md`
</details>

Sabaik Al-Masa / CleanFlow (`hawiat-sys`) is an Arabic waste-container rental and waste-management platform tailored specifically for Riyadh, Saudi Arabia. The codebase is organized as a monorepo containing a React admin frontend, an Express-based TypeScript API server, shared Zod/OpenAPI contract packages, and a parallel PHP runtime designed to support deployment on Hostinger shared-hosting environments.

```mermaid
graph TD
    subgraph NaturalLanguage["Natural Language Domain"]
        A["Riyadh Waste Platform"] --> B["Container Rentals"]
        A --> C["Field Dispatch"]
        A --> D["Financial Ledger"]
    end

    subgraph CodeSpace["Code Entity Space"]
        B --> E["artifacts/api-server/src/routes/containerSystem.ts"]
        C --> F["artifacts/api-server/src/routes/serviceRequests.ts"]
        D --> G["lib/db/src/schema.ts"]
        E --> H["data/sabaik.db"]
    end

    style NaturalLanguage fill:none,stroke:none
    style CodeSpace fill:none,stroke:none
```

Sources: `artifacts/api-server/src/routes/containerSystem.ts:1-38`, `HOSTINGER_DEPLOYMENT.md:1-28`

## 1.1. Repository Layout and Getting Started

The workspace is structured into dedicated artifact directories, shared libraries, and build scripts. The `artifacts/` directory houses applications such as the Express backend (`artifacts/api-server`), the React admin dashboard (`artifacts/sabaik-almasa`), and sandbox environments. The `lib/` directory provides type definitions, Drizzle database schemas, and API clients.

Sources: `.agents/agent_assets_metadata.toml:1-35`, `package.json:1-20`

## 1.2. Dual Runtime Architecture (Node vs PHP)

To support both local development and restrictive shared hosting providers like Hostinger, the platform maintains a dual-runtime model. Business logic and API routes are implemented in TypeScript using Express (`artifacts/api-server`) for modern preview environments, while a parallel PHP API (`scripts/*.php`, `build_php/api`) mirrors these endpoints to execute within PHP 7.4+ environments lacking Node.js support.

```mermaid
graph LR
    subgraph DevRuntime["Development Runtime (Node.js)"]
        TS["artifacts/api-server"] --> DB1["data/sabaik.db"]
    end

    subgraph ProdRuntime["Production Runtime (PHP)"]
        PHP["build_php/api/api-index.php"] --> DB2["data/sabaik.db"]
        PHP_SYS["build_php/api/container-system.php"] --> DB2
    end

    style DevRuntime fill:none,stroke:none
    style ProdRuntime fill:none,stroke:none
```

Sources: `HOSTINGER_DEPLOYMENT.md:1-65`, `.agents/memory/MEMORY.md:1-29`

## 1.3. Agent Memory and Engineering Docs

Development and release processes are strictly governed by automated validation gates and documentation guidelines stored in `.agents/memory/*.md` and `docs/`. These documents enforce critical operational invariants—such as container operation classification, demo identity safety, SQLite WAL recovery procedures, and production-like database isolation during testing.

Sources: `.agents/memory/MEMORY.md:1-29`, `.agents/memory/production-like-db-testing.md:1-10`

---

# 2. Container System Domain Model

The Container System Domain Model governs the core operational entities, records, and lifecycles within the Sabaik-Almasa / CleanFlow platform. At its heart is a polymorphic record registry that unifies diverse business entities—such as customers, container assets, contracts, work orders, and financial transactions—under a single database abstraction while maintaining strict domain constraints, type safety, and auditability.

Sources: `artifacts/api-server/src/routes/containerSystem.ts:1-37`

## 2.1. Records Registry and Record Kinds

The core data persistence revolves around the `containerSystemRecordsTable` and its companion `containerSystemAuditTable` (`artifacts/api-server/src/routes/containerSystem.ts:3`). The system natively recognizes 42 supported record kinds (`:15-26`), ranging from structural entities (`customer`, `container`, `vehicle`, `driver`) to operational and financial instruments (`contract`, `work_order`, `invoice`, `payment`, `receipt`).

Payloads are stored using JSON conventions where custom metadata, line items, and relational references are serialized. To prevent duplicate postings or conflicting mutations, specific record types are designated as idempotent via `idempotentKinds` (`:28-32`), requiring consistent idempotency keys across requests. Financial lifecycle records (`financialLifecycleKinds`) additionally enforce state machines spanning draft, pending approval, approved, posted, rejected, and cancelled statuses (`:33-38`).

```mermaid
graph TD
    subgraph Code["Code Entity Space"]
        CSR["containerSystemRecordsTable"]
        CSA["containerSystemAuditTable"]
        SK["supportedKinds: 42 Kinds"]
        IK["idempotentKinds"]
        FK["financialLifecycleKinds"]
    end
    subgraph NL["Natural Language Space"]
        Core["Core Domain Entities (Customer, Container, Driver)"]
        Ops["Operational Records (Contract, Work Order, Movement)"]
        Fin["Financial Transactions (Invoice, Payment, Receipt)"]
    end
    Core --> CSR
    Ops --> CSR
    Fin --> CSR
    CSR --> CSA
    CSR --> SK
    CSR --> IK
    CSR --> FK
```

Sources: `artifacts/api-server/src/routes/containerSystem.ts:15-38`

## 2.2. Contracts and Container Assignments

Contracts represent formal rental agreements established with customers. The contract creation workflow handles contract lines, billing frequencies, and specialized assetless cleaning agreements. Business identifier validation is enforced to ensure contract numbers, customer references, and tax records match canonical data.

Container assignments bind physical assets (`container` / `container_asset`) to specific customer sites (`customer_site`) and active contracts (`contract`). The assignment wizard and backend routers validate availability, ensuring that active assignments properly transition container operational states and prevent double-booking of physical fleet resources.

```mermaid
graph TD
    Contract["contractRecord"] -->|Snapshot| Lines["contract_line"]
    Customer["customerRecord"] -->|Has Site| Site["customer_site"]
    Site -->|Bound via Assignment| Assignment["container_assignment"]
    Asset["container_asset"] -->|Assigned To| Assignment
    Assignment -->|References| Contract
```

Sources: `artifacts/sabaik-almasa/src/pages/admin/ContainerAssignmentWizard.tsx:21-108`, `artifacts/api-server/src/routes/containerSystem.ts:65-113`

## 2.3. Container Assets and Lifecycle Status

Container assets are tracked via unique asset codes and serial numbers. The domain model maintains a robust status taxonomy that normalizes Arabic and English status aliases (such as `available`, `rented`, `delivered`, and `returned`) into canonical states.

The system carefully distinguishes between *record status* (administrative lifecycle of the database record) and *operational status* (physical availability on-site or in the warehouse). These states drive the admin dashboard visuals, badge renderers, and status image mappings.

Sources: `artifacts/sabaik-almasa/src/pages/admin/ContainerAssignmentWizard.tsx:81-86`, `docs/container-lifecycle-live-test-2026-10-26.md:32-41`

## 2.4. Customers, Sites and Identity Review

Customer management handles client profiles, commercial details, and contact points. When unauthenticated users or public service requests submit intake forms, the system provisions provisional customer records. To maintain database integrity and prevent duplicate profiles, identity verification and merge flows review incoming customer attributes against existing records before syncing data across operational channels.

Sources: `artifacts/api-server/src/routes/containerSystem.ts:3-10`

---

# 3. Operations: Service Requests, Work Orders and Dispatch

This section covers the operational lifecycle: how customer intake transforms into dispatched field work, driver execution, container movements, and dispatch canonicalization.

Sources: `artifacts/api-server/src/routes/serviceRequests.ts:1-15`, `artifacts/api-server/src/container-lifecycle.integration.test.ts:1-20`

## 3.1. Service Request Intake

Customer intake begins via public-facing request forms that capture service details, customer metadata, and attribution context. Each created request is assigned a secure tracking token generated via HMAC hashing to allow clients to monitor progress without full authentication. Administrators manage incoming requests through dedicated endpoints in `serviceRequestsTable`, which handles status transitions (`pending`, `in_progress`, `completed`, `cancelled`, `rejected`) and syncs customer records automatically.

```mermaid
graph TD
    User["PublicVisitor"] -->|SubmitForm| Route["serviceRequests.ts"]
    Route -->|GenerateToken| Token["HMAC_Token"]
    Route -->|InsertRow| Table["serviceRequestsTable"]
    Table -->|SyncCustomer| Sync["customerSync.ts"]
```

Sources: `artifacts/api-server/src/routes/serviceRequests.ts:1-50`

## 3.2. Work Orders and Driver Execution

Once an intake request is qualified, it transitions into actionable field work governed by strict operational state machines. The backend tracks driver assignment, vehicle binding, and conflict detection using utilities like `findScheduledDispatchConflict` to prevent double-booking resources. Field execution records completion evidence including photos, digital signatures, and GPS coordinates before moving tasks toward completion.

Sources: `artifacts/api-server/src/container-lifecycle.integration.test.ts:73-110`, `artifacts/api-server/src/routes/serviceRequests.ts:62-110`

## 3.3. Dispatch Canonicalization

To bridge legacy `service_requests` and appointment records with modern ledger-based architectures, the system executes canonicalization routines via `ensureCanonicalDispatchTasks`. This promotion mechanism flags records requiring manual or automated reconciliation (`reconciliationRequired`) ensuring parity between TypeScript runtime operations and PHP production endpoints.

```mermaid
graph TD
    Legacy["serviceRequestsTable"] -->|EnsureCanonical| Canonicalizer["ensureCanonicalDispatchTasks"]
    Canonicalizer -->|Promote| WorkOrder["WorkOrderRecordType"]
    WorkOrder -->|FlagCheck| Recon["reconciliationRequired"]
    Recon -->|Store| DB["containerSystemRecordsTable"]
```

Sources: `artifacts/api-server/src/container-lifecycle.integration.test.ts:15-18`, `artifacts/api-server/src/routes/serviceRequests.ts:60-76`

## 3.4. Container Movements and Geolocation

Container operations are categorized into distinct transactional movements: delivery (`DELIVER_CONTAINER`), emptying (`EMPTY_CONTAINER`), and pickup (`PICKUP_CONTAINER`). Location parsing utilities handle coordinate extraction, address normalization, and spatial proximity checks to validate that drivers are operating within acceptable geographic tolerances of assigned sites.

Sources: `artifacts/api-server/src/routes/serviceRequests.ts:62-150`

---

# 4. Financial Core

The Financial Core module provides rigorous double-entry accounting, invoice generation, payment allocations, settlements, and bank reconciliation for the CleanFlow platform. It maintains financial truth across all operational events (container rentals, service requests, maintenance work orders) by enforcing strict transactional integrity, idempotency, and financial period controls.

## 4.1. Ledger, Journals and Periods

The ledger architecture records all financial transactions via `postToFinancialCore` and `postToFinancialCoreInTransaction` in `lib/db/src/financial-core.ts`. Every financial movement creates an immutable financial transaction, a journal entry, and corresponding debit/credit lines across accounts like `AR-001`, `REV-001`, `CASH-001`, and `BANK-001`.

Financial periods are strictly governed by `assertOpenPeriod`, which prevents posting to closed monthly accounting windows. Financial truth summaries compute totals for revenue, collections, receivables, bank fees, and net profit.

```mermaid
graph TD
    A["FinancialSource Input"] --> B["postToFinancialCore"]
    B --> C["assertOpenPeriod"]
    C --> D["financial_transactions"]
    D --> E["financial_journal_entries"]
    E --> F["financial_journal_lines"]
```

Sources: `lib/db/src/financial-core.ts:1-137`, `lib/db/src/financial-core.test.ts:1-149`

## 4.2. Invoices, Payments and Returns

Invoices and payments link operational contracts to financial obligations. Payment methods (such as نقدي, مدى, تحويل بنكي, visa) are mapped to designated settlement accounts (`CASH-001` or `BANK-001`). Payments support multi-invoice allocations and partial returns, ensuring that net paid calculations and document-only receipts avoid double-counting.

```mermaid
graph TD
    A["Invoice Creation"] --> B["Accounts Receivable (AR-001)"]
    C["Payment Collection"] --> D["Settlement Account (CASH-001 / BANK-001)"]
    D --> E["Allocation Engine"]
    E --> F["Invoice Balance Update"]
```

Sources: `lib/db/src/financial-core.ts:3-16, 49-76`, `lib/db/src/financial-core.test.ts:1-67`

## 4.3. Settlement and Bank Reconciliation

Settlements execute atomic contract closing and payment clearing within database transactions. Bank fees, deposits, and reconciliation matching bridge payment records against bank statements. If a financial posting fails inside a database transaction, dependent operational records are rolled back.

```mermaid
graph TD
    A["Atomic Transaction"] --> B["db.transaction"]
    B --> C["Container System Record"]
    C --> D["postToFinancialCoreInTransaction"]
    D -->|Failure| E["Rollback Transaction"]
    D -->|Success| F["Committed Ledger Entry"]
```

Sources: `lib/db/src/financial-core.ts:90-132`, `lib/db/src/financial-core.test.ts:90-149`

---

# 5. Admin Web Application (sabaik-almasa)

The Admin Web Application (`sabaik-almasa`) serves as the dual-purpose React frontend for the Sabaik Al-Masa platform (`artifacts/sabaik-almasa/src/pages/admin/ContainerSystem.tsx:1-54`). It combines a comprehensive back-office operational dashboard for waste-container rentals, dispatch, and double-entry financial accounting with a public-facing Arabic marketing site, customer request portal, and live support chat widget. Built using Vite, React, Tailwind CSS, Wouter routing, and TanStack React Query, it communicates directly with the backend API server and mirrors key business rules in the browser client.

This application is partitioned into four child modules:
- **Admin Shell and Routing** — AdminLayout, AdminRoutes, navigation groups, role-based views, packages and site settings pages.
- **Container System Workspaces** — ContainerSystem.tsx master-detail dashboard, record dialogs/FIELD_CONFIG, profiles, reports hub, financial control center.
- **Public Marketing Site and Chat** — Home sections, blog/SEO pages, services, packages, live support chat and AI chatbot widget.
- **Mockup Sandbox** — artifacts/mockup-sandbox: generated module registry, ad carousels, container asset detail redesigns, preview plugin.

```mermaid
graph TD
    Root["Sabaik Al-Masa Admin Web App"] --> Shell["Admin Shell & Routing (5.1)"]
    Root --> Workspaces["Container System Workspaces (5.2)"]
    Root --> PublicSite["Public Marketing Site & Chat (5.3)"]
    Root --> Sandbox["Mockup Sandbox (5.4)"]

    Shell --> AdminLayout["AdminLayout.tsx"]
    Workspaces --> ContainerSystem["ContainerSystem.tsx"]
    PublicSite --> PublicHome["Home & SEO Pages"]
    Sandbox --> MockupRegistry["artifacts/mockup-sandbox"]

    subgraph "Code Entity Space"
      AdminLayout
      ContainerSystem
      PublicHome
      MockupRegistry
    end
```

Sources: `artifacts/sabaik-almasa/src/pages/admin/ContainerSystem.tsx:1-54`, `artifacts/sabaik-almasa/src/pages/admin/WorkOrders.tsx:1-49`

## 5.1. Admin Shell and Routing

The administration shell establishes the layout framework, authentication boundaries, and navigational hierarchy for back-office operators. Organized via `NAV_GROUPS` (`artifacts/sabaik-almasa/src/pages/admin/ContainerSystem.tsx:132-143`) and view routing states (`:124-130`), it partitions administrative functions into operational centers, customer management, fleet tracking, and financial control.

Sources: `artifacts/sabaik-almasa/src/pages/admin/ContainerSystem.tsx:124-143`

## 5.2. Container System Workspaces

The container system workspace anchors the administrative workflow through the master-detail dashboard implemented in `ContainerSystem.tsx` (`artifacts/sabaik-almasa/src/pages/admin/ContainerSystem.tsx:1-54`). It manages polymorphic container records (`customer`, `contract`, `container_asset`, `invoice`, `payment`, `expense`), specialized wizards for contract creation and container assignment, reports hubs, and financial control centers.

Sources: `artifacts/sabaik-almasa/src/pages/admin/ContainerSystem.tsx:1-54`

## 5.3. Public Marketing Site and Chat

Alongside back-office operations, the web application hosts the public-facing Arabic marketing presence tailored for Riyadh waste-management services. It delivers optimized service landing pages, package selections, blog inventories, service request intake forms, and an integrated live support chat widget equipped with AI chatbot capabilities.

Sources: `artifacts/sabaik-almasa/src/pages/admin/ContainerSystem.tsx:1-54`

## 5.4. Mockup Sandbox

The mockup sandbox environment (`artifacts/mockup-sandbox`) provides an isolated experimental workspace within the repository. It includes a generated module registry, ad carousels, container asset detail redesigns, and a live preview plugin allowing rapid prototyping of UI components without disrupting production workflows.

Sources: `artifacts/sabaik-almasa/src/pages/admin/ContainerSystem.tsx:1-54`

---

# 6. API and Shared Libraries

The backend API surface and shared contract packages (`lib/`) provide the communication backbone and data definitions for Sabaik Al-Masa. This architecture connects the Node.js API server (`artifacts/api-server`) and the React admin application (`artifacts/sabaik-almasa`) through strict OpenAPI definitions, Zod validation schemas, and generated React Query hooks.

Child pages: **API Server Routes** · **OpenAPI Spec and Generated Clients** · **Database Schema and Seeds (lib/db)**

Relevant source files: `lib/api-client-react/src/generated/api.schemas.ts`, `lib/api-client-react/src/generated/api.ts`, `lib/api-spec/openapi.yaml`, `lib/api-zod/src/generated/api.ts`, `lib/api-zod/src/generated/types/index.ts`.

## Architecture and Contract Generation Flow

The system relies on an OpenAPI specification (`lib/api-spec/openapi.yaml`) as the single source of truth for HTTP endpoints, request bodies, and response structures. Code generators (Orval) consume this spec to produce runtime Zod validation schemas and type-safe React Query hooks, ensuring end-to-end type safety between the backend server and frontend clients.

```mermaid
graph TD
  OAS["OpenAPI Specification"] -->|"Orval Codegen"| SPEC[lib/api-spec/openapi.yaml]
  SPEC -->|"Zod Schemas"| ZOD[lib/api-zod/src/generated/api.ts]
  SPEC -->|"React Hooks"| CLIENT[lib/api-client-react/src/generated/api.ts]
  ZOD -->|"Validation"| SERV[artifacts/api-server]
  CLIENT -->|"UI Consumption"| UI[artifacts/sabaik-almasa]
```

Sources: `lib/api-spec/openapi.yaml:1-31`, `lib/api-zod/src/generated/api.ts:1-25`, `lib/api-client-react/src/generated/api.schemas.ts:1-40`

## 6.1. API Server Routes

The API server (`artifacts/api-server`) exposes modular REST endpoints organized by domain. These routes cover authentication (`/auth/login`, `/auth/me`), admin management, container catalogs, polymorphic container systems, service requests, media uploads, analytics, push notifications, AI chat, and SEO route management. Middleware handles authentication, rate limiting, and request validation using the shared schema definitions.

Sources: `lib/api-spec/openapi.yaml:32-132`

## 6.2. OpenAPI Spec and Generated Clients

The API contract is formally defined in `lib/api-spec/openapi.yaml`, which outlines path operations, tags, request payloads, and response schemas (e.g., `HealthStatus`, `AdminLogin`, `ContainerSystemRecord`). Build scripts utilize Orval to transpile this YAML specification into TypeScript type definitions and Zod schemas in `lib/api-zod/src/generated/api.ts`, as well as React Query hooks in `lib/api-client-react/src/generated/api.ts`.

Sources: `lib/api-spec/openapi.yaml:1-31`, `lib/api-client-react/src/generated/api.schemas.ts:1-25`, `lib/api-zod/src/generated/api.ts:1-37`

## 6.3. Database Schema and Seeds (lib/db)

Data persistence relies on Drizzle ORM configured for SQLite with WAL mode enabled. The schema modules define core relational tables alongside the financial-core ledger structure and polymorphic `container_system_records`. Dedicated seed scripts populate initial data for container systems, demo users, blog posts, and administrative roles.

Sources: `lib/api-client-react/src/generated/api.schemas.ts:10-20`

---

# 7. PHP Production Runtime and Deployment

The PHP Production Runtime and Deployment system enables the CleanFlow / Sabaik Al-Masa application (`hawiat-sys`) to operate reliably on shared hosting environments (such as Hostinger) where Node.js, `npm`, and process managers like `pm2` are unavailable (`replit.md:67-74`). Instead of relying on an Express server or runtime daemons, production execution is handled by a bundled PHP 7.4+ architecture utilizing PDO SQLite to execute API routing, handle database transactions, and serve static frontend assets directly from `public_html` (`HOSTINGER_DEPLOYMENT.md:12-16`, `replit.md:71-77`).

Relevant source files: `HOSTINGER_DEPLOYMENT.md`, `hawiat-sys-hostinger.zip`, `replit.md`.

## 7.1. PHP API (`scripts/*.php` and `build_php/api`)

The backend API layer for production consists of self-contained PHP scripts located in `scripts/` and bundled into `api/` during deployment (`HOSTINGER_DEPLOYMENT.md:12-17`, `replit.md:93-94`). Monolithic entry points like `scripts/api-index.php` and `scripts/container-system.php` handle request routing, request body parsing, financial calculations, rate limiting, and CORS headers without external dependencies (`HOSTINGER_DEPLOYMENT.md:12-17`). To ensure compatibility with standard shared hosting environments, these scripts are written for PHP 7.4+, intentionally avoiding language features introduced in newer versions (such as `match` expressions or nullsafe operators `?->`) (`HOSTINGER_DEPLOYMENT.md:12-15`).

```mermaid
graph TD
  Client["Client HTTP Request"] --> APIIndex["scripts/api-index.php"]
  APIIndex --> Router["scripts/container-system.php"]
  Router --> HealthZ["Endpoint: /api/healthz"]
  Router --> Settings["Endpoint: /api/settings"]
  Router --> Containers["Endpoint: /api/containers"]
  Router --> StructuredData["Endpoint: /api/structured-data"]
```

Sources: `HOSTINGER_DEPLOYMENT.md:12-17`, `replit.md:93-94`

## 7.2. Build and Deployment Pipeline

Local development utilizes Node.js, Vite, and Drizzle ORM to build static pages, compile styles, and structure the data layer (`replit.md:71-76`). When deploying to production, the custom orchestration script `scripts/build-hostinger.mjs` compiles the entire application state into a single deployment archive (`hawiat-sys-hostinger.zip`) (`HOSTINGER_DEPLOYMENT.md:35-42`, `replit.md:12`). This pipeline executes SEO quality gates (`scripts/seo-quality-gate.mjs`), packages the SQLite database, and ensures all file permissions and `.htaccess` routing rules are correctly aligned for Hostinger FTP or file manager extraction (`HOSTINGER_DEPLOYMENT.md:76-81`).

```mermaid
graph TD
  NodeBuild["Script: scripts/build-hostinger.mjs"] --> SourceDB["Source DB: data/sabaik.db"]
  NodeBuild --> QualityGate["Script: scripts/seo-quality-gate.mjs"]
  QualityGate --> Bundle["Archive: hawiat-sys-hostinger.zip"]
  Bundle --> Hostinger["Hostinger public_html/"]
```

Sources: `HOSTINGER_DEPLOYMENT.md:24-81`, `replit.md:12`

## 7.3. Data Files, Backups and Recovery

The runtime relies on a single-file SQLite database located at `data/sabaik.db` (`replit.md:16`). In production, Write-Ahead Logging (WAL) and shared memory (`-wal` and `-shm` files) manage concurrency for PHP write operations. The deployment pipeline captures point-in-time snapshots of the database and asset folders, maintaining backup histories within `data/backups`. State tracking mechanisms such as `.rate-limit` files ensure abuse mitigation persists across lightweight HTTP worker lifecycles.

Sources: `replit.md:14-16`, `HOSTINGER_DEPLOYMENT.md:22-33`

---

# 8. SEO, Content and Static Prerendering

<details>
<summary>Relevant source files</summary>

- `artifacts/sabaik-almasa/public/seo-inventory.json`
- `artifacts/sabaik-almasa/public/seo-media-manifest.json`
- `build_php/BUILD_INFO.json`
- `build_php/api/index.php`
- `build_php/data/sabaik.db`
- `build_php/images/logo.png`
- `build_php/seo-inventory.json`
- `build_php/seo-media-manifest.json`
</details>

## Purpose and Scope

This page outlines the Search Engine Optimization (SEO) strategy, static prerendering pipeline, and content distribution framework for Sabaik Al-Masa / CleanFlow (`hawiat-sys-68-`). The platform targets high-intent Arabic keywords for waste-container rental and waste management across Riyadh (e.g., تأجير حاويات الرياض, حاويات أنقاض, شمال الرياض). Because the production runtime relies on a static-first distribution bundle deployed to Hostinger (`build_php/`), pre-rendered HTML files, structured inventories, and quality gates ensure high crawlability and performance without relying on Node.js at runtime.

Child pages:
- **SEO Inventory, Sitemaps and Prerendering** (8.1)
- **Generated Content Pages (build_php blog/areas/pages)** (8.2)
- **Live Site Crawl and Verification** (8.3)

## 8.1. SEO Inventory, Sitemaps and Prerendering

The SEO architecture is governed by declarative configuration files that define indexability, canonical paths, prerendering requirements, and sitemap eligibility for every URL on the platform. The master inventory is maintained in `artifacts/sabaik-almasa/public/seo-inventory.json` and mirrored into `build_php/seo-inventory.json` (`seo-inventory.json:1-15`).

Media assets referenced across blog posts, area landing pages, and container catalogues are tracked via `artifacts/sabaik-almasa/public/seo-media-manifest.json`, ensuring search engines discover high-resolution WebP and PNG assets correctly (`:1-20`).

```mermaid
graph TD
    SEOInv["seo-inventory.json"] -->|Defines Paths| PrerenderScript["scripts/prerender.mjs"]
    MediaManifest["seo-media-manifest.json"] -->|Associates Assets| StaticBundle["build_php/ Bundle"]
    PrerenderScript -->|Generates HTML| StaticBundle
    QualityGate["seo-quality-gate.mjs"] -->|Validates Metadata| BuildInfo["BUILD_INFO.json"]
```

Sources: `artifacts/sabaik-almasa/public/seo-inventory.json:1-14`, `artifacts/sabaik-almasa/public/seo-media-manifest.json:1-13`, `build_php/BUILD_INFO.json:38-45`

## 8.2. Generated Content Pages (build_php blog/areas/pages)

To capture granular regional search traffic in Riyadh (such as حي الملقا, شمال الرياض, and جنوب الرياض), the build pipeline generates hundreds of static HTML pages covering container categories, blog articles, and geographic service hubs.

Content seeding and article compilation inject localized Arabic copy, schema markup, and optimized OpenGraph tags directly into the static distribution. The resulting artifact counts and verification metrics are logged in `build_php/BUILD_INFO.json` (`:1-37`).

```mermaid
graph TD
    DB[(sabaik.db)] -->|Seeds Posts & Areas| ContentBuilder["Content Generation Script"]
    ContentBuilder -->|Outputs HTML| AreaPages["build_php/areas/"]
    ContentBuilder -->|Outputs HTML| BlogPages["build_php/blog/"]
    ContentBuilder -->|Outputs HTML| LandingPages["build_php/pages/"]
```

Sources: `build_php/BUILD_INFO.json:1-37`, `build_php/api/index.php:1-25`

## 8.3. Live Site Crawl and Verification

Before deployment to Hostinger, the build output undergoes automated verification against strict SEO quality gates. The verification process checks sitemap URL counts, image coverage across articles, and Arabic area landing page integrity as specified in `BUILD_INFO.json` (`:38-45`).

```mermaid
graph TD
    QualityGateScript["seo-quality-gate.mjs"] -->|Crawls Local Output| SitemapCheck["Sitemap URL & Image Verification"]
    SitemapCheck -->|Validates| BuildInfo["BUILD_INFO.json"]
    BuildInfo -->|Deploys to Hostinger| PublicHtml["Hostinger public_html"]
```

Sources: `build_php/BUILD_INFO.json:38-46`

---

# 9. Testing, Audits and Invariants

<details>
<summary>Relevant source files</summary>

- `artifacts/api-server/src/container-lifecycle.integration.test.ts`
- `artifacts/api-server/src/routes/serviceRequests.ts`
- `scripts/api-index.php`
</details>

Quality assurance across runtimes for the Sabaik Al-Masa / CleanFlow platform relies on a combination of automated TypeScript integration test suites, PHP runtime verification scripts, proactive database invariant validators, and historical audit reports. Because the platform operates across two disparate execution environments (Node.js/Express during development and API server testing, versus PHP 7.4+ with PDO SQLite on Hostinger production), quality gates must guarantee behavioral parity and prevent silent data drift.

Sources: `artifacts/api-server/src/container-lifecycle.integration.test.ts:1-196`, `scripts/api-index.php:1-163`

## Dual Runtime Quality Assurance and Testing Architecture

```mermaid
graph TD
    sub5["TypeScript Environment"]
    sub6["PHP Production Runtime"]

    sub5 -->|Runs via Node| A["container-lifecycle.integration.test.ts"]
    sub5 -->|Executes Dispatch Validation| B["findScheduledDispatchConflict"]
    sub5 -->|Validates API Router| C["serviceRequests.ts"]

    sub6 -->|Runs on Hostinger| D["api-index.php"]
    sub6 -->|Handles Shared Hosting DB| E["SQLite PDO Layer"]

    A -.->|Parity Verification| D
```

Sources: `artifacts/api-server/src/container-lifecycle.integration.test.ts:1-196`, `scripts/api-index.php:1-163`, `artifacts/api-server/src/routes/serviceRequests.ts:1-150`

## 9.1. Integration and PHP Test Suites

The integration test suite in `artifacts/api-server/src/container-lifecycle.integration.test.ts` validates end-to-end operational lifecycles, including database record insertion via `containerSystemRecordsTable`, driver and vehicle conflict detection via `findScheduledDispatchConflict` (`:96-110`), and service request binding in `serviceRequests.ts:56-60`. Corresponding PHP test suites (`test-php-container-lifecycle.php` and `test-php-financial-methods.php`) mirror these assertions for the Hostinger PHP runtime, ensuring multi-container return behaviors and financial-core calculation methods yield identical results under PDO SQLite.

Sources: `artifacts/api-server/src/container-lifecycle.integration.test.ts:1-196`, `artifacts/api-server/src/routes/serviceRequests.ts:56-60`

## 9.2. Operational Invariants and Audit Reports

Automated scripts such as `validate-operational-invariants.mjs` and `check-business-identity.mjs` scan the database and codebase for structural violations, orphaned customer records, and identity mismatches. These scripts work in tandem with the markdown audit reports stored under `docs/` to enforce business rules—such as SQLite WAL recovery integrity, demo identity isolation, and transaction posting validity—before code is cleared for deployment.

Sources: `artifacts/api-server/src/container-lifecycle.integration.test.ts:1-43`, `scripts/api-index.php:1-163`

## 9.3. Attached Assets and Historical Artifacts

The repository maintains an archive of historical artifacts under `attached_assets/` and `screenshots/`, containing pasted agent transcripts, legacy SQLite database snapshots, and UI design references. These assets serve as an immutable reference trail for debugging complex state transitions, legacy dispatch reconciliation rules, and frontend styling evolution.

Sources: `artifacts/api-server/src/container-lifecycle.integration.test.ts:1-28`, `scripts/api-index.php:1-77`

---

# 10. Glossary

<details>
<summary>Relevant source files</summary>

- `.agents/agent_assets_metadata.toml`
- `artifacts/api-server/src/routes/containerSystem.ts`
- `artifacts/mockup-sandbox/src/.generated/mockup-components.ts`
- `artifacts/mockup-sandbox/src/components/mockups/container-asset-details/LifecycleWindow.tsx`
- `artifacts/sabaik-almasa/src/lib/containerFinancialRelations.test.ts` / `.ts`
- `artifacts/sabaik-almasa/src/lib/containerStatusVisuals.ts`
- `artifacts/sabaik-almasa/src/pages/admin/ContainerRecordProfile.tsx`
- `artifacts/sabaik-almasa/src/pages/admin/ContainerSystemComponents.tsx`
- `artifacts/sabaik-almasa/src/pages/admin/ContainerSystemSpecialPages.tsx`
- `artifacts/sabaik-almasa/src/pages/admin/InvoicePrintPage.tsx`
- `data/sabaik.db-shm` / `data/sabaik.db-wal`
- `docs/engineering-lifecycle-audit-2026-10-28.md`
- `scripts/container-system.php`
</details>

## Purpose and Scope

This document defines the core domain concepts, architectural terms, database entities, and codebase constructs used across the `hawiat-sys` (Sabaik Al-Masa / CleanFlow) platform. Each entry provides technical specifications, operational semantics, and exact file pointers to implementation code in both the Node.js API server and the Hostinger PHP runtime.

## 1. Core Registry and Record Primitives

### container_system_records
The polymorphic master table (`container_system_records`) holding core business entities (customers, contracts, invoices, assets, payments, and expenses) identified by a `kind` discriminator string.
- **Implementation**: Defined via Drizzle schema in `artifacts/api-server/src/routes/containerSystem.ts:15-27` and queried across `data/sabaik.db-wal:1-3`.
- **Data Flow**: Incoming API payloads are validated against `supportedKinds` and inserted into the table with JSON payloads.

### idempotency key
A unique operational constraint preventing duplicate financial postings or record creation by hashing request parameters or operation keys.
- **Implementation**: Maintained via `idempotentKinds` set in `containerSystem.ts:28-32` and enforced via partial unique indexes on `(kind, operation_key)` as detailed in `docs/engineering-lifecycle-audit-2026-10-28.md:46`.

### asset code
The physical or logical identifier assigned to a waste container (e.g., `CONT-101`) used for tracking assignment, movement, and operational status.
- **Implementation**: Referenced in invoice printing and profile lookups in `artifacts/sabaik-almasa/src/pages/admin/InvoicePrintPage.tsx:65-68`.

### drizzle schema
The TypeScript-first database schema definition framework mapping relational tables, columns, and foreign keys to SQLite storage.
- **Implementation**: Initialized in `containerSystem.ts:3` supporting migrations and seed operations.

### api-zod
The schema validation and type-generation package providing shared Zod schemas and TypeScript types for API request bodies, query parameters, and responses.
- **Implementation**: Imported for identity review and contract workflows in `containerSystem.ts:4-8`.

```mermaid
graph TD
    A["API Request"] --> B["api-zod Validation"]
    B --> C["containerSystem.ts Route Handler"]
    C --> D["container_system_records Table"]
    D --> E["drizzle schema SQLite Storage"]
```
*Sources: `containerSystem.ts:3-27`, `containerSystem.ts:4-8`*

## 2. Operations and Container Lifecycles

### service_request
A public or admin-submitted intake record representing a customer's initial inquiry or request for container rental, delivery, or pickup before dispatch promotion.
- **Implementation**: Managed in `containerSystem.ts:3` and administered via `ContainerRecordProfile.tsx:6-8`.

### work_order
The dispatched field operation record governing driver execution, equipment assignment, and completion evidence (photos, signatures, GPS).
- **Implementation**: Listed as a supported record kind in `containerSystem.ts:25` and rendered in profile views at `ContainerRecordProfile.tsx:159`.

### container_movement
The ledger of physical container state shifts corresponding to delivery, on-site service, or withdrawal.
- **Implementation**: Classified in `containerSystem.ts:17` and categorized in admin UI components at `ContainerSystemComponents.tsx:53-54`.

### container_assignment
The binding record linking a specific container asset to a customer site and active rental contract.
- **Implementation**: Defined in `containerSystem.ts:16` and listed in `ContainerSystemComponents.tsx:50-51`.

### تسليم/تفريغ/سحب (Delivery / Emptying / Withdrawal)
The tripartite operational taxonomy for container lifecycle events: `تسليم` (drop-off/delivery), `تفريغ` (emptying/service), and `سحب` (withdrawal/pickup).
- **Implementation**: Handled across routing and canonicalization logic in `scripts/container-system.php:1-144` and `containerSystem.ts:1-129`.

### assetless cleaning contract
A service agreement or contract line that bills for periodic waste collection or cleaning services without binding a dedicated physical container asset.
- **Implementation**: Audited and verified in lifecycle evaluation scripts at `docs/engineering-lifecycle-audit-2026-10-28.md:1-64`.

```mermaid
graph TD
    SR["service_request Intake"] -->|Promotion| WO["work_order Dispatch"]
    WO -->|Execution| CM["container_movement تسليم/تفريغ/سحب"]
    CM -->|Binding| CA["container_assignment Asset↔Site"]
```
*Sources: `containerSystem.ts:16-25`, `scripts/container-system.php:1-144`*

## 3. Contracts and Billing

### contract_line
An individual line item within a rental contract specifying container sizes, quantities, unit rates, and billing terms.
- **Implementation**: Defined as record kind `contract_line` in `containerSystem.ts:17` and `ContainerSystemComponents.tsx:52`.

### billing frequency
The recurring schedule (daily, weekly, monthly, or per-cycle) governing how contract lines generate invoices and expected receivables.
- **Implementation**: Processed within contract wizard workflows and profile views in `ContainerRecordProfile.tsx:1-168`.

### identity review
The administrative workflow for verifying, reconciling, and merging provisional customer profiles created from public service requests into verified customer master records.
- **Implementation**: Handled via route validation bodies in `containerSystem.ts:5-8`.

### reconciliationRequired
A boolean flag or status indicator signaling that legacy service requests or appointments require manual admin reconciliation before promotion into canonical work orders.
- **Implementation**: Documented in audit specifications at `docs/engineering-lifecycle-audit-2026-10-28.md:19`.

### allocation
The explicit assignment of a customer payment or receipt amount to specific invoices or contract lines.
- **Implementation**: Calculated and validated in `containerSystem.ts:91-113` and `containerFinancialRelations.ts:84-97`.

## 4. Financial Core and Accounting

### financial truth
The authoritative aggregate calculation of financial metrics (invoices, collections, expenses, net returns, and reconciliations) across a given period.
- **Implementation**: Fetched and displayed via `useGetFinancialTruth` hooks in `ContainerSystemSpecialPages.tsx:79-108`.

```mermaid
graph TD
    FT["financialTruth Query"] --> IN["Invoices Total"]
    FT --> CO["Posted Collections"]
    FT --> EX["Expenses Total"]
    FT --> RE["Returns & Adjustments"]
```
*Sources: `ContainerSystemSpecialPages.tsx:79-108`*

### ledger_entry
An individual debit or credit posting reflecting financial activity within the double-entry accounting system.
- **Implementation**: Included in supported kinds at `containerSystem.ts:17` and labeled in `ContainerSystemComponents.tsx:99`.

### payment_return
A financial document and record tracking the reversal, refund, or returned status of a previously posted customer payment or receipt.
- **Implementation**: Governed by lifecycle rules in `containerSystem.ts:23` and `ContainerSystemComponents.tsx:85`.

### financial period close
The accounting procedure that locks journal entries and account balances for a specific calendar month, preventing retroactive modifications.
- **Implementation**: Executed via `closeFinancialPeriod` utilities imported in `containerSystem.ts:3`.

## 5. Infrastructure and Runtime Architecture

### WAL (Write-Ahead Logging)
The SQLite journaling mode that allows multiple readers to access the database while a write is underway, enhancing concurrency and durability.
- **Implementation**: Operational storage files configured at `data/sabaik.db-wal:1-3` and `data/sabaik.db-shm:1-5`.

### build_php
The build output bundle packaging the PHP API backend (`api-index.php`, routing scripts, and `.htaccess`) for deployment on Hostinger shared hosting environments.
- **Implementation**: Generated and packaged via build scripts as referenced in `scripts/container-system.php:1-12`.

### Hostinger runtime
The production PHP 7.4+ PDO/SQLite execution environment mirroring the Node.js API server business logic for shared hosting compatibility.
- **Implementation**: Described and implemented in `scripts/container-system.php:7-12`.

### prerender
The static site generation step producing pre-rendered HTML files for Arabic SEO pages, blogs, and landing areas.
- **Implementation**: Tracked in metadata artifacts at `.agents/agent_assets_metadata.toml:1-140`.

### seo-inventory
The master configuration manifest indexing all prerendered Arabic SEO keywords, meta tags, and static page targets.
- **Implementation**: Cataloged in `.agents/agent_assets_metadata.toml:1-140`.

```mermaid
graph TD
    WS["Workspace Build Scripts"] --> BP["build_php Bundle"]
    BP --> HR["Hostinger runtime PHP 7.4+"]
    HR --> DB["SQLite DB + WAL Journal"]
```
*Sources: `scripts/container-system.php:7-12`, `data/sabaik.db-wal:1-3`*

---

هذا كل شيء — الأقسام العشرة كاملة بفقراتها ومخططاتها ومراجع المصادر. ملاحظة واحدة: للصفحات التي تحتوي صفحات فرعية (5، 6، 7، 8، 9)، الويكي نفسه يعرض نصاً ملخصاً للصفحة الأم مع إشارة "For details, see child page" — والنص أعلاه هو كامل ما تعرضه صفحات الويكي الرئيسية. إن أردت نص الصفحات الفرعية المستقلة (مثل `1.1` أو `8.1` كصفحة منفصلة بمحتوى موسّع)، أخبرني بأرقامها وسأسحبها لك.
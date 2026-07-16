# DEMb Platform — Start, Test & Complexity Coverage

Combined guide: how to run the project **from scratch** (install dependencies, build, start), how to test APIs and UIs, and how the sample maps to the Technical & Business Complexity table.

Full complexity mapping: **[COMPLEXITY.md](./COMPLEXITY.md)** · Product modules: **[PRODUCT_MODULES.md](./PRODUCT_MODULES.md)**

---

## 1. How to start the app

### Prerequisites (all dependencies)

| Dependency | Required? | Check command | Notes |
|------------|-----------|---------------|-------|
| **JDK 8+** (Java 17 works) | Yes | `java -version` | Source/target is Java 8; build runs on JDK 8–17 |
| **Maven 3.8+** | Yes | `mvn -version` | Builds the three Java fat JARs |
| **Node.js 18+** | Yes | `node -v` / `npm -v` | Required for `svc-inventory` and `svc-notify` |
| **Browser** | Yes | Chrome / Edge / Firefox | Health URLs + optional portals |
| **Docker Desktop** | Optional | `docker --version` | Only if using `docker compose up --build` |

Maven downloads at first build (parent `pom.xml`):

- SparkJava `spark-core` 2.9.4
- Gson 2.8.9
- SLF4J Simple 1.7.36
- Maven Shade Plugin (fat JARs for monolith / billing / tax)

`npm install` downloads for the Node services:

- **Inventory** (`apps/svc-inventory`): Express 4.17.1, body-parser 1.19.0, axios 0.21.1
- **Notify** (`apps/svc-notify`): Express 4.17.1, body-parser 1.19.0

> SQL and Mongo in this sample are **in-memory stubs** — you do **not** need PostgreSQL, MySQL, or MongoDB installed for a local run.

---

### Step 1 — Open a terminal in the project

```powershell
cd c:\globalP
```

---

### Step 2 — Verify tools (from scratch)

```powershell
java -version
mvn -version
node -v
npm -v
```

Expected roughly:

- Java 8+ (e.g. OpenJDK 17 is fine)
- Apache Maven 3.8+
- Node.js v18+ and a matching npm

If any command is missing, install that tool first, then re-check.

---

### Step 3 — Build Java modules (once, or after code changes)

From the repo root:

```powershell
cd c:\globalP
mvn -q package -DskipTests
```

Expected: `BUILD SUCCESS` and these JARs:

| Module | JAR |
|--------|-----|
| Monolith | `apps\monolith-core\target\monolith-core-2018.07.1-LEGACY.jar` |
| Billing | `apps\svc-billing\target\svc-billing-2018.07.1-LEGACY.jar` |
| Tax | `apps\svc-tax\target\svc-tax-2018.07.1-LEGACY.jar` |

Confirm:

```powershell
Get-ChildItem apps\monolith-core\target\*-LEGACY.jar
Get-ChildItem apps\svc-billing\target\*-LEGACY.jar
Get-ChildItem apps\svc-tax\target\*-LEGACY.jar
```

---

### Step 4 — Install Node dependencies (first time only)

```powershell
cd c:\globalP\apps\svc-inventory
npm install

cd c:\globalP\apps\svc-notify
npm install
```

Expected: `node_modules` folders under both service directories, and no install errors.

---

### Step 5 — Start all services (5 terminals)

Leave all five windows open while testing. Run each command in its **own** PowerShell terminal.

**Terminal 1 — Monolith (port 8080)**

```powershell
java -jar c:\globalP\apps\monolith-core\target\monolith-core-2018.07.1-LEGACY.jar
```

**Terminal 2 — Billing / AcmeBill (port 5001)**

```powershell
java -jar c:\globalP\apps\svc-billing\target\svc-billing-2018.07.1-LEGACY.jar
```

**Terminal 3 — Tax sidecar (port 5002)**

```powershell
java -jar c:\globalP\apps\svc-tax\target\svc-tax-2018.07.1-LEGACY.jar
```

**Terminal 4 — Inventory (port 3001)**

```powershell
cd c:\globalP\apps\svc-inventory
node server.js
```

**Terminal 5 — Notify (port 3002)**

```powershell
cd c:\globalP\apps\svc-notify
node index.js
```

Wait until each process stays running (no immediate crash). Java services typically listen after Spark starts; Node services log when Express is listening.

---

### Step 6 — Verify (browser or PowerShell)

Open these URLs (prefer health paths, not bare roots):

| Service | Health URL |
|---------|------------|
| Monolith (Java 8) | http://localhost:8080/health |
| Inventory (Node) | http://localhost:3001/health |
| Billing (Java 8) | http://localhost:5001/health |
| Notify (Node) | http://localhost:3002/health |
| Tax (Java 8) | http://localhost:5002/health |

Each should return JSON with `"status":"ok"` (or equivalent healthy payload).

PowerShell one-liner check:

```powershell
@(
  'http://localhost:8080/health',
  'http://localhost:3001/health',
  'http://localhost:5001/health',
  'http://localhost:3002/health',
  'http://localhost:5002/health'
) | ForEach-Object { "$_ -> $((Invoke-RestMethod $_).status)" }
```

> **Important:** Opening bare URLs like `http://localhost:8080` returns **404**. That is normal — there is no home page at `/`. These are API services.

---

### Ports summary

| Service | Port | Purpose |
|---------|------|---------|
| Monolith | **8080** | Orders, customers, catalog, reports |
| Inventory | **3001** | Stock check / reserve |
| Billing | **5001** | AcmeBill charge / invoices |
| Notify | **3002** | Order notification stubs |
| Tax | **5002** | Tax compute sidecar |
| Legacy portal (optional) | **8088** | Static jQuery UI (Docker / nginx) |
| Modern portal (optional) | **8089** | Static React public assets |

**Auth token for protected monolith APIs:** `Authorization: Bearer dev-admin`

---

### Optional: Docker Compose (all-in-one)

If Docker Desktop is installed:

```powershell
cd c:\globalP
docker compose up --build
```

Same ports as above. Stop with `Ctrl+C`, or `docker compose down`.

---

### Optional UIs (static)

Without Docker you can open static files or serve them with any simple HTTP server:

| UI | Path |
|----|------|
| Legacy jQuery portal | `apps\legacy-portal` |
| Modern React portal | `apps\modern-portal\public` |

Example:

```powershell
npx --yes serve c:\globalP\apps\legacy-portal -p 8088
npx --yes serve c:\globalP\apps\modern-portal\public -p 8089
```

---

### Stop the app

In each terminal running a service: `Ctrl+C`.

If a port is stuck after a crash:

```powershell
netstat -ano | findstr ":8080"
netstat -ano | findstr ":3001"
netstat -ano | findstr ":5001"
netstat -ano | findstr ":3002"
netstat -ano | findstr ":5002"
taskkill /PID <pid> /F
```

---

## 2. How to test — all useful APIs

### Health checks (browser or PowerShell)

```powershell
Invoke-RestMethod http://localhost:8080/health
Invoke-RestMethod http://localhost:3001/health
Invoke-RestMethod http://localhost:5001/health
Invoke-RestMethod http://localhost:3002/health
Invoke-RestMethod http://localhost:5002/health
```

### Monolith — Orders

```powershell
# List orders
Invoke-RestMethod http://localhost:8080/api/v1/orders `
  -Headers @{ Authorization = "Bearer dev-admin" }

# Create order
Invoke-RestMethod http://localhost:8080/api/v1/orders -Method POST `
  -Headers @{
    Authorization = "Bearer dev-admin"
    "Content-Type" = "application/json"
    "X-Region" = "eu-west"
  } `
  -Body '{"customer_id":"C-1001","email":"buyer@example.com","lines":[{"sku":"SKU-100","qty":1}]}'

# Get one order (replace 900002 with real id)
Invoke-RestMethod http://localhost:8080/api/v1/orders/900002 `
  -Headers @{ Authorization = "Bearer dev-admin" }

# Cancel order
Invoke-RestMethod http://localhost:8080/api/v1/orders/900002/cancel -Method POST `
  -Headers @{ Authorization = "Bearer dev-admin"; "Content-Type" = "application/json" } `
  -Body '{"reason":"test cancel"}'
```

### Monolith — Customers / Products / Catalog

```powershell
# List / search customers
Invoke-RestMethod "http://localhost:8080/api/v1/customers?q=buyer" `
  -Headers @{ Authorization = "Bearer dev-admin" }

# Create VIP customer (goes to Mongo path)
Invoke-RestMethod http://localhost:8080/api/v1/customers -Method POST `
  -Headers @{ Authorization = "Bearer dev-admin"; "Content-Type" = "application/json" } `
  -Body '{"name":"VIP User","email":"vip@example.com","country":"DE","vip":true}'

# Products
Invoke-RestMethod http://localhost:8080/api/v1/products

# Catalog search
Invoke-RestMethod "http://localhost:8080/api/v1/catalog/search?q=widget"
```

### Monolith — Reports / promos / shipping / returns / support

```powershell
Invoke-RestMethod http://localhost:8080/api/v1/reports/sales-by-region `
  -Headers @{ Authorization = "Bearer dev-admin" }

Invoke-RestMethod http://localhost:8080/api/v1/reports/vip-vs-standard `
  -Headers @{ Authorization = "Bearer dev-admin" }

Invoke-RestMethod http://localhost:8080/api/v1/reports/sla `
  -Headers @{ Authorization = "Bearer dev-admin" }

Invoke-RestMethod http://localhost:8080/api/v1/promos/apply -Method POST `
  -Headers @{ Authorization = "Bearer dev-admin"; "Content-Type" = "application/json" } `
  -Body '{"code":"EUONLY","subtotal":100,"skus":["SKU-100"]}'

Invoke-RestMethod http://localhost:8080/api/v1/pricing/quote -Method POST `
  -Headers @{ Authorization = "Bearer dev-admin"; "Content-Type" = "application/json" } `
  -Body '{"lines":[{"sku":"SKU-100","qty":2,"unit_price":19.99}]}'

Invoke-RestMethod http://localhost:8080/api/v1/shipping -Method POST `
  -Headers @{ Authorization = "Bearer dev-admin"; "Content-Type" = "application/json" } `
  -Body '{"order_id":900002}'

Invoke-RestMethod http://localhost:8080/api/v1/returns -Method POST `
  -Headers @{ Authorization = "Bearer dev-admin"; "Content-Type" = "application/json" } `
  -Body '{"order_id":900002,"reason":"damaged","lines":[{"sku":"SKU-100","qty":1}]}'

Invoke-RestMethod http://localhost:8080/api/v1/support/tickets -Method POST `
  -Headers @{ Authorization = "Bearer dev-admin"; "Content-Type" = "application/json" } `
  -Body '{"subject":"Order delay","priority":"P2","country":"IN","body":"customer waiting"}'

Invoke-RestMethod http://localhost:8080/api/v1/admin/flags `
  -Headers @{ Authorization = "Bearer dev-admin" }
```

### Inventory (Node)

```powershell
Invoke-RestMethod "http://localhost:3001/api/stock/check?sku=SKU-100"

Invoke-RestMethod http://localhost:3001/api/stock/reserve -Method POST `
  -ContentType "application/json" `
  -Body '{"sku":"SKU-100","qty":1,"request_id":"manual-1"}'

Invoke-RestMethod http://localhost:3001/api/warehouses
Invoke-RestMethod http://localhost:3001/admin/stock/all
Invoke-RestMethod http://localhost:3001/admin/forecast/SKU-100
```

### Billing (Java 8 / AcmeBill)

```powershell
# Legacy v1 charge
Invoke-RestMethod http://localhost:5001/v1/charge -Method POST `
  -ContentType "application/json" `
  -Body '{"OrderId":900001,"Amount":19.99,"Cur":"USD"}'

# Modern v2 invoice
Invoke-RestMethod http://localhost:5001/v2/invoices -Method POST `
  -Headers @{ "Content-Type" = "application/json"; "X-Region" = "eu-west" } `
  -Body '{"order_id":900001,"total":19.99,"currency":"USD"}'

Invoke-RestMethod "http://localhost:5001/v1/Invoices/GetByOrder?OrderId=900001"
Invoke-RestMethod http://localhost:5001/internal/reconciliation -Method POST
```

### Notify (Node)

```powershell
Invoke-RestMethod http://localhost:3002/notify/order-created -Method POST `
  -ContentType "application/json" `
  -Body '{"order_id":900001,"email":"buyer@example.com","region":"us-east"}'

Invoke-RestMethod http://localhost:3002/notify/order-cancelled -Method POST `
  -ContentType "application/json" `
  -Body '{"order_id":900001,"reason":"test"}'

Invoke-RestMethod http://localhost:3002/admin/outbox
```

### Tax (Java 8)

```powershell
Invoke-RestMethod http://localhost:5002/tax/compute -Method POST `
  -ContentType "application/json" `
  -Body '{"country":"DE","subtotal":100}'
```

### curl equivalents (if preferred)

```bash
export TOKEN=dev-admin

curl -s http://localhost:8080/health

curl -s -X POST http://localhost:8080/api/v1/orders \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "X-Region: eu-west" \
  -d '{"customer_id":"C-1001","email":"buyer@example.com","lines":[{"sku":"SKU-100","qty":1}]}'

curl -s "http://localhost:3001/api/stock/check?sku=SKU-100"

curl -s -X POST http://localhost:5001/v1/charge -H "Content-Type: application/json" \
  -d '{"OrderId":900001,"Amount":19.99,"Cur":"USD"}'

curl -s -X POST http://localhost:5002/tax/compute -H "Content-Type: application/json" \
  -d '{"country":"DE","subtotal":100}'

curl -s -X POST http://localhost:3002/notify/order-created -H "Content-Type: application/json" \
  -d '{"order_id":900001,"email":"buyer@example.com","region":"us-east"}'
```

More smoke examples: [`scripts/smoke_examples.md`](../scripts/smoke_examples.md)

### Backend checklist

| Check | Pass criteria |
|-------|---------------|
| All five `/health` | Returns healthy / `ok` |
| `POST /api/v1/orders` with Bearer | Creates an order JSON |
| Inventory stock check | SKU-100 (or seeded SKU) responds |
| Billing `/v1/charge` | Charge accepted / invoice stub |
| Tax `/tax/compute` | Returns computed tax for country |
| Notify order-created | Outbox entry appears at `/admin/outbox` |

---

## 3. Are all table issues present?

**Yes — every column from the Technical & Business Complexity table is represented**, but as a **scaled-down sample** (~5K LOC), not at real production magnitude (~2M LOC).

| Table column | Present? | In this sample |
|---|---|---|
| **Legacy technology** | Yes | Java 8 monolith, acquired AcmeBill/ShopForge paths, hybrid mono+micro, polyglot (Java/Node/React/jQuery), multi-cloud Terraform, Kubernetes + VM |
| **Application scale** | Yes (scaled) | ~5K LOC (not 2M), 5 modules, 5 services, ~40 APIs, 2 DBs, 5 integrations, 6 pipelines, 3 regions |
| **Application complexity** | Yes | Large monolith, mixed stacks, duplicated validators, PascalCase vs camelCase, tight HTTP coupling |
| **Integration complexity** | Yes | REST everywhere; Kafka + RabbitMQ **stubs**; CRM / ERP / Payments / Marketing / Analytics adapters |
| **Security complexity** | Yes | OWASP backlog, old deps, secrets in code, OAuth/federation stubs, compliance notes, Zero Trust flag **off** |
| **Operational complexity** | Yes | Support runbook, multi-region config, HA/DR scripts, blue-green / canary notes |
| **Business complexity** | Yes | 30+ countries, timezones, follow-the-sun pods, 99.95% SLA doc |
| **Release complexity** | Yes | Weekly + hotfix pipelines, feature flags, canary + blue-green manifests |
| **Knowledge challenges** | Yes | Thin docs, `docs/TRIBAL_KNOWLEDGE.md`, SME notes, vendor transition changelog |

### Important caveat (what is stubbed)

These are **intentional sketches**, not a full enterprise estate:

- Kafka / RabbitMQ are **in-memory stubs**, not real brokers  
- SQL / Mongo are **in-memory**, not real database servers  
- AWS / Azure / K8s / VM are **config and scripts**, not a live multi-cloud deployment  
- “200+ integrations / 180+ microservices” are **sampled**, not fully built  

So: **all issue themes from the table are present**; the **numbers and depth** are deliberately small so the project stays ~5K LOC and runnable locally.

---

## Quick reference — project layout

```
c:\globalP
├── pom.xml                      # Maven parent — Java 8 modules
├── docker-compose.yml           # Optional all-in-one local stack
├── README.md
├── docs/
│   ├── START_TEST_AND_ISSUES.md # this file
│   ├── COMPLEXITY.md
│   ├── PRODUCT_MODULES.md
│   ├── SLA.md / OPS_HANDBOOK.md / TRIBAL_KNOWLEDGE.md
│   └── ...
├── apps/
│   ├── monolith-core/           # Java 8 SparkJava — orders, customers
│   ├── svc-billing/             # Java 8 AcmeBill
│   ├── svc-tax/                 # Java 8 tax sidecar
│   ├── svc-inventory/           # Node Express inventory
│   ├── svc-notify/              # Node notify (Kafka/Rabbit stubs)
│   ├── legacy-portal/           # jQuery UI
│   └── modern-portal/           # React UI
├── infra/                       # k8s, VM, terraform-aws, terraform-azure
├── pipelines/                   # CI/CD samples
├── security/                    # OWASP, compliance, Zero Trust
├── integrations/                # CRM / ERP / payments notes
├── shared/                      # validators, feature flags
├── data/                        # sample fixtures
└── scripts/                     # LOC count, smoke examples
```

**Auth for most monolith APIs:** `Authorization: Bearer dev-admin`

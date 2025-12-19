# CardTicker — Architecture

This document describes the high-level architecture for CardTicker.ai. The focus is on system boundaries and data flow rather than implementation details.

---

## Goals

- Provide card-centric pages backed by trustworthy pricing data
- Aggregate and normalize prices from multiple sources into a single model
- Generate explainable movement signals (trend labels) from time-series data
- Use AI to summarize structured analytics (explain, not predict)
- Deploy in a production-style environment on AWS Kubernetes (EKS)

---

## Non-Goals (Architecture)

- Real-time streaming ingestion (batch-based ingestion is sufficient for v1)
- Price prediction or investment recommendations
- Global social feed (discussion, if added, is scoped to individual card pages)

---

## High-Level System Overview

CardTicker is composed of five main layers:

1. **Frontend** — Card pages and discovery UI  
2. **Backend API** — Serves card metadata, prices, analytics, and summaries  
3. **Data Store** — Postgres for normalized, queryable time-series data  
4. **Data Pipeline (ETL)** — Periodic ingestion + normalization of price data  
5. **Analytics + AI** — Trend signals and AI summaries derived from structured data

---

## Request Path (User → Card Page)

1. A user visits a card page on the **frontend**
2. The frontend calls the **backend API** for:
   - card metadata
   - price history
   - analytics signals
   - AI summary
3. The backend reads from **Postgres** (and cache later if needed)
4. The backend returns a single response payload that the frontend renders

**Key point:** The UI is driven by structured, stored data — not scraped or computed on-demand from external sources.

---

## Data Flow (Sources → ETL → Analytics → AI)

1. **Extract:** Pull raw pricing data from external sources (starting with one source for v1)
2. **Transform:** Normalize raw data into CardTicker’s internal model:
   - consistent card identifiers
   - consistent price/condition fields
   - time-series rows suitable for analytics
   - validation and sanity checks
3. **Load:** Store normalized price data into **Postgres**
4. **Analytics:** Compute signals from time-series prices:
   - % change (24h / 7d)
   - volume deltas (if available)
   - trend classification (stable / rising / spiking)
5. **AI Summaries:** Generate short explanations using structured analytics only

**Important constraint:** AI does not read raw marketplace listings or unverified social content. AI reads only:
- normalized prices
- computed analytics
- known/curated event metadata (future)

---

## Components

### Frontend (Web)
**Responsibilities**
- Render homepage (top movers, search)
- Render card pages (`/cards/[id]`)
- Display price charts, trend labels, and summaries

**Notes**
- Mobile-first UI
- SEO-friendly card pages (important for discovery)

---

### Backend API
**Responsibilities**
- Provide a stable interface to the frontend
- Read card data, price history, analytics, and summaries from the database
- Enforce consistent formatting and error handling

**Example endpoints (MVP)**
- `GET /cards`
- `GET /cards/:id`
- `GET /cards/:id/prices`
- `GET /cards/:id/analytics`

---

### Data Store (Postgres)
**Responsibilities**
- Store card metadata
- Store time-series price history
- Store computed analytics results
- Store AI summaries (so pages are fast and repeatable)

---

### ETL / Background Jobs
**Responsibilities**
- Run on a schedule (batch ingestion)
- Fetch and normalize pricing data
- Validate and deduplicate
- Write normalized rows to Postgres
- Trigger analytics and summary regeneration

**Execution**
- Kubernetes CronJobs (initially)
- Message queue may be added later if needed

---

### Analytics Layer
**Responsibilities**
- Convert time-series data into movement signals
- Persist results so the system is explainable and testable

**Outputs**
- price change metrics
- trend labels
- confidence scores (optional)

---

### AI Layer
**Responsibilities**
- Generate short, factual summaries based on structured inputs
- Avoid speculation; describe observed movement only
- Persist output so summaries can be reviewed and cached

**Guardrails**
- Uses only analytics and known fields
- Includes confidence/uncertainty language when appropriate
- No predictions, recommendations, or financial advice

---

## Deployment (AWS EKS + ALB)

CardTicker runs on AWS Kubernetes (EKS) with an Application Load Balancer (ALB) as the ingress.

**High-level runtime components**
- Frontend deployment
- API deployment
- ETL CronJobs
- Postgres (managed service recommended long-term)
- Optional cache (later)

Traffic flow:
- `cardticker.ai` → ALB Ingress → frontend / API services → pods

---

## Observability (Planned)

- Structured application logs for API and ETL
- Health checks (readiness/liveness probes)
- Basic monitoring and alerting as traffic increases

---

## Security (Baseline)

- Secrets stored in Kubernetes Secrets (and/or AWS Secret Manager later)
- Principle of least privilege for AWS IAM roles (IRSA)
- HTTPS enforced at the ingress

---

## Future Extensions (Not in MVP)

- Additional marketplaces and data sources
- User accounts, watchlists, and alerts
- Card-level comments (scoped to card pages only)
- Caching (Redis) for hot pages and expensive queries
- Derived “trending discussion” feed once there is sufficient activity

# CardTicker — Product Roadmap

This roadmap outlines the major milestones for building CardTicker as a real, data-first product. Timelines are intentionally flexible to prioritize correctness, data quality, and thoughtful iteration over fixed deadlines.

---

## Phase 1 — Foundation & Product Definition
**Objective:** Establish clear scope, direction, and system boundaries.

- Define the problem, target user, and value proposition
- Lock MVP scope and non-goals
- Set up public and private repositories
- Create initial product and architecture documentation
- Design core UI wireframes

**Outcome:** A clearly defined product with strong constraints and direction.

---

## Phase 2 — Infrastructure & Deployment Skeleton
**Objective:** Deploy a minimal, production-style infrastructure.

- Provision AWS infrastructure
- Create Kubernetes cluster (EKS)
- Configure ALB ingress and HTTPS
- Connect domain (`cardticker.ai`)
- Deploy a static placeholder or basic frontend

**Outcome:** A live, secure deployment pipeline and production-ready foundation.

---

## Phase 3 — Frontend Skeleton
**Objective:** Establish the core user interface.

- Set up frontend framework
- Implement homepage and card page routes
- Build reusable UI components
- Deploy frontend application to Kubernetes

**Outcome:** Navigable UI with placeholder data and correct layout.

---

## Phase 4 — Data Storage & Modeling
**Objective:** Create a reliable data foundation.

- Deploy and configure Postgres
- Design schemas for cards, prices, and analytics
- Seed initial test data
- Validate time-series queries

**Outcome:** A stable schema capable of supporting price history and analytics.

---

## Phase 5 — Backend API
**Objective:** Serve real data to the frontend.

- Build backend API service
- Implement endpoints for cards and prices
- Connect API to Postgres
- Deploy backend to Kubernetes

**Outcome:** Card pages backed by live API data.

---

## Phase 6 — Data Ingestion (ETL)
**Objective:** Automate price data ingestion.

- Integrate a single pricing source
- Normalize and validate incoming data
- Store time-series prices
- Schedule ingestion via background jobs

**Outcome:** Automated, repeatable price updates.

---

## Phase 7 — Analytics Layer
**Objective:** Convert raw prices into meaningful signals.

- Compute price changes and volume deltas
- Define trend classifications
- Store analytics results
- Expose analytics via API

**Outcome:** Clear trend indicators visible on card pages.

---

## Phase 8 — AI Explanation Layer
**Objective:** Add explainability without speculation.

- Design structured prompts
- Generate summaries from analytics only
- Store and display AI output
- Add disclaimers and guardrails

**Outcome:** Clear, factual explanations for price movement.

---

## Phase 9 — Performance & Reliability
**Objective:** Improve responsiveness and system stability.

- Identify bottlenecks
- Add caching where appropriate
- Implement health checks
- Perform basic load testing

**Outcome:** Fast, stable user experience.

---

## Phase 10 — User Features
**Objective:** Introduce personalized value.

- Add basic user accounts
- Implement watchlists
- Display tracked cards

**Outcome:** Users can personalize their experience.

---

## Phase 11 — Alerts & Background Processing
**Objective:** Provide proactive insights.

- Detect significant price movement
- Trigger alerts
- Prevent alert fatigue

**Outcome:** Meaningful, actionable notifications.

---

## Phase 12 — Polish & Iteration
**Objective:** Prepare for broader usage.

- UI and UX refinements
- Error handling and logging
- Documentation updates
- Define next iteration goals

**Outcome:** CardTicker v1 release-ready.

---

## Roadmap Philosophy

This roadmap prioritizes:
- Data correctness over speed
- Explanation over prediction
- Usability over feature count
- Iteration over perfection

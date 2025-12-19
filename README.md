# CardTicker

CardTicker is a data-first platform for understanding Pokémon card price movement by aggregating pricing data from multiple sources and providing clear, data-driven summaries.

**Website:** https://cardticker.ai

---

## Overview

Pricing data for trading cards is fragmented across multiple platforms such as TCGplayer and eBay. Each source shows different prices, timeframes, and levels of detail, making it difficult to understand true market movement or why prices change.

CardTicker aims to unify this data into a single, card-centric view and add structured analytics and AI-generated explanations to help collectors and resellers make more informed decisions.

This project is being built incrementally as both a real product experiment and a hands-on learning effort.

---

## Core Principles

- **Data-first:** Accurate, normalized data is the foundation of everything
- **Explain, don’t predict:** The platform focuses on explaining observed price movement, not forecasting future prices
- **Card-centric design:** Each card is the primary unit of analysis
- **Clarity over hype:** AI is used to summarize structured signals, not speculate

---

## MVP Scope

The initial version of CardTicker focuses on:

- Per-card pages with historical price data
- Multi-source price aggregation (starting with a single source)
- Analytics such as price change and trend classification
- AI-generated summaries that explain price movement
- A “top movers” view highlighting notable changes
- Deployment on AWS using Kubernetes (EKS) and ALB ingress

---

## Non-Goals

CardTicker is intentionally **not** trying to:

- Act as a marketplace or facilitate buying/selling
- Predict future prices or provide investment advice
- Support multiple TCGs in the initial version
- Provide a global social feed or discussion timeline
- Offer real-time streaming price updates

---

## Architecture (High Level)

- **Frontend:** Web application with card-centric pages
- **Backend API:** Serves card data, price history, and analytics
- **Data Pipeline (ETL):** Periodic ingestion and normalization of price data
- **Analytics Layer:** Computes trend signals from time-series data
- **AI Layer:** Generates summaries from structured analytics
- **Infrastructure:** Deployed on AWS EKS with ALB ingress and HTTPS

More details are available in the `/docs` directory.

---

## Repository Structure

This repository serves as the **project hub** and documentation source.

- `docs/product.md` — Problem statement, target user, value proposition
- `docs/architecture.md` — System design and data flow
- `docs/roadmap.md` — Week-by-week build plan
- `docs/decisions.md` — Architectural and product tradeoffs

Implementation lives in separate repositories.

---

## Project Status

🚧 **Work in progress**

The project is currently in the early planning and infrastructure phase. Expect frequent changes, refactors, and evolving documentation.

---

## Build in Public

This project is being built incrementally and transparently. Feedback from collectors, resellers, and engineers is welcome.

If you’re interested in following along or providing input, feel free to open an issue or reach out.

---

## Disclaimer

CardTicker is an informational tool. It does not provide financial advice, price predictions, or guarantees of accuracy.

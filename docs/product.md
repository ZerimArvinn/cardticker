# CardTicker — Product Definition

## Problem

TCG card pricing data is fragmented across multiple platforms such as TCGplayer and eBay. Each source presents different prices, timeframes, and levels of detail, forcing collectors and resellers to manually compare multiple sites to understand true market movement.

As a result, users can see *what* a card costs on a given platform, but not *why* prices are changing or whether those changes are meaningful.

---

## Target User

The primary users of CardTicker are **serious Pokémon card collectors and resellers** who regularly track card values to make buying, selling, or holding decisions.

These users:
- Check card prices weekly or daily
- Care about trends over time, not just snapshot prices
- Want context and clarity, not speculation or hype
- Are willing to use multiple tools if each adds real value

---

## Core Value Proposition

**CardTicker helps Pokémon card collectors understand price movement by aggregating data from multiple marketplaces and explaining trends with clear, data-driven summaries.**

---

## Why Existing Solutions Are Insufficient

Existing platforms typically:
- Focus on a single marketplace
- Show price charts without context
- Lack visibility into volume or movement
- Provide no explanation for price changes

Users are left to interpret noisy data on their own, which leads to confusion, wasted time, and inconsistent pricing decisions.

---

## Core Principles

- **Data-first:** Accurate, normalized data is the foundation of the platform  
- **Explain, don’t predict:** CardTicker explains observed movement, not future prices  
- **Card-centric:** Each card is the primary unit of analysis  
- **Clarity over hype:** AI is used to summarize structured signals, not speculate  

---

## MVP Scope

### Must-Have (v1)

- Individual card pages
- Historical price data (time-series)
- Multi-source price aggregation (starting with one source)
- Analytics signals (price change, trend classification)
- AI-generated summaries based on structured analytics
- A “top movers” view
- Deployment on AWS using Kubernetes (EKS) with ALB ingress and HTTPS

### Nice-to-Have (Post-MVP)

- User accounts
- Watchlists
- Price alerts
- Card-level comments
- Performance optimizations and caching
- Additional marketplaces

---

## Non-Goals

CardTicker is intentionally **not** trying to:

- Act as a marketplace or facilitate buying/selling
- Predict future prices or provide investment advice
- Support multiple TCGs in the initial version
- Provide a global social feed
- Offer real-time streaming price updates
- Use AI to generate hype or recommendations

---

## Success Criteria for v1

CardTicker v1 is successful if:
- Card pages provide clear, trustworthy insight into price movement
- Users can understand *why* a card is moving without checking multiple sites
- The system reliably ingests, normalizes, and analyzes pricing data
- The product feels useful even without social features or monetization

# BrokerBridge

**A broker-agnostic trading and wealth frontend** over Indian broker APIs (Zerodha, Angel One, DhanHQ, Upstox), with an AI assistant that reads across all of your brokers and only places orders you explicitly approve.

Built in public over 100 days as a Forward Deployed Engineer (FDE) learning cohort: the same agent and MCP architecture is deployed on **AWS Bedrock AgentCore**, **Google Cloud Run / Vertex AI Agent Engine** and **Microsoft Foundry**. Follow along with `#100DaysFDE`.

> ⚠️ **Not investment advice.** BrokerBridge displays your own data and executes only orders you approve. Paper trading is the default everywhere. Public demos use synthetic data only.

## Product slices

| Slice | Cloud | What it does | Status |
|-------|-------|--------------|--------|
| [S1: Broker adapters + unified portfolio](apps/s1-portfolio/) | AWS AgentCore | One MCP server per broker behind a common schema; consolidated holdings, positions, funds and P&L | Not started |
| [S2: Wealth insights copilot](apps/s2-insights/) | GCP | Allocation, concentration, capital gains, "what changed this week" | Not started |
| [S3: Order assistant and risk guard (.NET)](apps/s3-orders/) | Azure | Intent to proposed orders, pre-trade checks, human approval on every order | Not started |
| [Web frontend](apps/web/) | TBD | Consolidated dashboard and chat panel | Not started |

## Architecture (target)

```mermaid
flowchart LR
  UI[Web frontend] --> GW[API / AI gateway]
  GW --> AG[BrokerBridge agents]
  AG --> MCPG[MCP gateway]
  MCPG --> Z[Zerodha adapter]
  MCPG --> A[Angel One adapter]
  MCPG --> D[DhanHQ adapter]
  MCPG --> U[Upstox adapter]
  MCPG --> P[Paper broker<br/>default]
  AG --> OBS[Traces, evals, cost]
```

## Repository layout

```
apps/        product slices (s1-portfolio, s2-insights, s3-orders, web)
deploy-kit/  reusable one-click deploy template (Terraform + GitHub Actions) for AWS, GCP, Azure
labs/        small daily exercises
docs/        problem statement, plan, architecture, runbooks
adr/         architecture decision records
journal/     one entry per cohort day
content/     LinkedIn drafts, diagrams, demo scripts
```

## 100-day progress

Start: **Mon 14 Dec 2026**. Finish: **Tue 23 Mar 2027**. Full plan: [docs/100-days-plan.md](docs/100-days-plan.md).

| Phase | Days | Focus | Status |
|-------|------|-------|--------|
| 0 | 1 to 5 | Launch, accounts, guardrails, problem statement | Next |
| 1 | 6 to 25 | Agents and MCP from first principles | |
| 2 | 26 to 43 | AWS Bedrock AgentCore (S1) | |
| 3 | 44 to 61 | GCP ADK, Cloud Run, Agent Engine (S2) | |
| 4 | 62 to 78 | Azure Foundry + Agent Framework in .NET (S3) | |
| 5 | 79 to 92 | Multi-cloud, governance, FDE drills | |
| 6 | 93 to 100 | Polish, demo day, launch | |

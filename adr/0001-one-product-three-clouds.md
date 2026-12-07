# 0001: Build one product (BrokerBridge) in three slices, one per cloud
Status: accepted
Date: 2026-12-07

## Context
The 100-day FDE cohort needs hands-on depth on AWS Bedrock AgentCore, GCP (Cloud Run, Vertex AI Agent Engine) and Microsoft Foundry, plus a public portfolio. Three unrelated demos would be weaker evidence than one coherent product.

## Options considered
1. Three separate BFSI solutions (KYC assistant, advisor copilot, payments ops agent).
2. One product, BrokerBridge, split into slices: S1 broker adapters + unified portfolio (AWS), S2 wealth insights (GCP), S3 order assistant and risk guard in .NET (Azure).

## Decision
Option 2.

## Consequences
- Good: one story for LinkedIn and interviews; forces real cross-cloud integration (MCP and A2A between slices); mirrors an FDE problem of integrating several third-party APIs behind one safe interface.
- Bad: slices depend on each other, so S1's common schema must be stable early; trading adds regulatory constraints (SEBI retail algo rules), so order placement is deferred to Phase 4 and gated by human approval and paper trading by default.

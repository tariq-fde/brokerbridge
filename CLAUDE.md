# Project rules for Claude Code

## Context
BrokerBridge is a broker-agnostic trading and wealth frontend over Indian broker APIs, built in public during a 100-day FDE cohort. The full plan is in docs/100-days-plan.md. Check the current journal entry in journal/ to see which day we are on.

## Safety and data
- This is a public repo. Never add secrets, broker API keys or access tokens, client names, or real portfolio data. Use synthetic data only.
- Broker order tools default to the `paper` broker. Live order placement requires an explicit per-user flag AND human approval of each order.
- Never generate buy/sell recommendations. The assistant explains data and executes the user's own decisions.
- Assume SEBI retail algo rules apply to order APIs: static egress IP, OAuth/2FA, rate limits, audit trail.
- Do not use code, data or designs from the owner's employers or their clients.

## Engineering
- Default language: Python 3.12 with uv. Use C#/.NET for S3 (Azure) and TypeScript for the web app.
- Broker adapters implement one common schema (holdings, positions, funds, orders, quotes); broker quirks stay inside the adapter.
- MCP servers separate read, validate and write tools; write tools require explicit confirmation and are audit-logged.
- Every agent has: typed tool schemas, structured logging, OpenTelemetry traces, an eval suite under evals/, and a README with a Mermaid architecture diagram.
- Infra is Terraform only (Bicep allowed on Azure with an ADR). No click-ops. Tag every resource project=brokerbridge.
- Every deploy path has a matching destroy path. CI to cloud uses OIDC federation only.
- Keep PRs small: one lab or one feature per PR.

## Working style
- Explain new concepts briefly before writing code for them; the owner is an experienced architect learning hands-on.
- After each day's work, update journal/day-NNN.md and the progress table in README.md.

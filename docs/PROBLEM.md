# BrokerBridge: problem statement (draft, finalise on Day 4)

## User
- Primary: Indian retail investors with accounts at two or more brokers.
- Secondary: independent advisors who help family or clients across brokers.

## Pain today
- <fill in on Day 4: e.g. no consolidated view of holdings, P&L, cash and risk; switching apps to act; different login flows and data formats>

## Success metric (with baseline)
- <e.g. time to answer "what is my total exposure to IT stocks across brokers": baseline X minutes, target under 10 seconds>

## v1 scope
- Read-only consolidated portfolio across a paper broker and at least one real broker.

## Out of scope (v1)
- Autonomous trading, investment recommendations, derivatives strategies.

## Data needed
- Synthetic portfolios for public demos; personal accounts for private testing only.

## Risks
- Regulatory: SEBI retail algo framework (static IP, 2FA, audit, rate limits) for order APIs.
- Security: broker tokens are per-user and expire daily; must never reach logs or prompts.
- Broker API limits and differences in data formats.

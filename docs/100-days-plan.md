# 100 Days FDE: Build, Deploy and Share Production AI Agents

> A self-run, build-first cohort to go from **Technical Architect with GenAI knowledge** to **Forward Deployed Engineer (FDE) and AI Solutions Architect**, with Claude Code as your coworker and a public build log on LinkedIn.

**Start:** Day 1 is **Mon 14 Dec 2026**. Day 100 is **Tue 23 Mar 2027**.
**Daily budget:** minimum 2 hours every day, split across short blocks (not continuous). Days marked (big build) need more than 2 hours. They do not fall exactly on weekends, so swap them with a neighbouring day to suit your week.
**Rule #1:** every day ends with something **committed, deployed or published**. No reading-only days.

---

## 1. North star and definition of done

By Day 100 you will have:

| # | Outcome | Evidence |
|---|---------|----------|
| 1 | Built and deployed **agents and MCP servers on all three clouds** | Live endpoints on AWS Bedrock AgentCore, GCP Cloud Run / Vertex AI Agent Engine and Microsoft Foundry Agent Service |
| 2 | A reusable **"one-click deploy" kit** | A public GitHub template where `make deploy CLOUD=aws|gcp|azure` (or one GitHub Actions run) stands up an agent with an MCP server, auth, memory, observability and evals |
| 3 | **BrokerBridge**, a broker-agnostic trading and wealth frontend built in 3 slices (one per cloud) from your own business idea, built the way an FDE would: discovery, scoping, build, deploy, measure | One repo with a README, architecture diagram, ADRs and eval report per slice, plus a 2 to 3 minute demo video per slice |
| 4 | **A public FDE brand** | 30+ LinkedIn posts, 1 long-form article, 1 public demo day recording, an updated headline and Featured section |
| 5 | **FDE interview readiness** | 5 mock customer-discovery sessions, 3 system-design write-ups, a 1-page "how I deploy agents in regulated industries" point of view |

**What an FDE actually does (your target behaviours):** sit with a customer, find the real problem, scope a narrow, valuable slice, build and deploy it fast in *their* environment, prove it works with numbers, and feed what you learned back into the product. This plan trains each of those behaviours, not just the technology.

---

## 2. Your starting point (from your resume)

You are not starting from zero. You are starting from a strong architect base with a hands-on gap.

**Strengths to lean on**
- 14+ years building enterprise platforms; strong in **.NET 8, microservices, Kafka, Camunda, DDD, BFF**.
- **BFSI domain depth**: wealth management, account opening and CIP, RTGS/NEFT/SWIFT payments, card and wallet payments. This is your differentiator. Most FDE candidates cannot speak "KYC, suitability, audit trail" fluently.
- Already designing **MCP server architectures** (read / validate / gated-write tools, per-user OAuth, audit trail) and **governed multi-agent platforms** on GCP with human approval gates.
- AI governance vocabulary: prompt-injection defence, DLP, golden datasets, red-teaming, HITL.
- Cloud breadth: GCP (Vertex AI, Cloud Run, Apigee), AWS (EKS), Azure (Functions, App Service, Entra ID), Terraform, GitHub Actions, Azure DevOps.

**Gaps this plan closes**
| Gap | How we close it |
|-----|-----------------|
| Python and TypeScript hands-on (most agent SDKs are Python first) | Build every Phase 1 artefact in Python, mirror one in C# so you keep your .NET edge |
| AWS AgentCore, Strands Agents, Foundry Agent Service, Vertex AI Agent Engine are new | One dedicated phase per cloud, each ending with a deployed capstone |
| Evals, observability and cost as code (not just as governance docs) | An eval harness from Day 10 that every project must pass in CI |
| Public portfolio | You cannot show client work (Schwab, LPL). Everything here is built on **synthetic data and your own ideas** so it can be public |
| FDE "customer motion" | Weekly discovery drills, scoping docs and demo practice |

> **Confidentiality guardrail:** never use code, data, prompts, architecture diagrams or names from current or past clients in this project or on LinkedIn. Re-imagine problems generically ("a wealth platform", "a broker-dealer") and generate synthetic data.

---

## 3. How we work together (you + Claude Code)

### 3.1 Roles
- **You:** product owner and architect. You bring the business idea, make decisions, own cloud accounts and credentials, run deployments, record demos and post on LinkedIn.
- **Claude (this project):** coworker. Scaffolds repos, writes and reviews code, IaC and pipelines, writes tests and evals, drafts ADRs, READMEs, diagrams and LinkedIn posts, and explains anything you want to go deeper on.

### 3.2 Where the work runs
| Work | Where |
|------|-------|
| Planning, docs, post drafts, reviews | Threads in this project |
| Code | A GitHub monorepo (see 3.3) attached to this project, so I can open PRs you review and merge |
| Deployments that need your cloud credentials | **Your machine**, via Claude Code locally or a Remote Control session I start on your device, or via GitHub Actions using OIDC federation (no long-lived keys anywhere) |

I never need your cloud secrets in chat. Credentials stay in your local CLI profiles or in GitHub OIDC trust relationships.

### 3.3 Repository layout
Use one monorepo, `tariq-fde/brokerbridge`. It holds both the product and your cohort journal:

```
brokerbridge/
├── README.md                 # cohort overview, progress table, links to posts
├── CLAUDE.md                 # standing instructions for Claude Code (see 3.5)
├── journal/                  # one file per day: day-001.md ...
├── adr/                      # architecture decision records
├── labs/                     # small daily exercises (phase 1)
│   ├── 01-tool-calling/
│   ├── 02-mcp-python/
│   └── ...
├── deploy-kit/               # the reusable one-click deploy template (grows every phase)
│   ├── agent/                # cloud-neutral agent core
│   ├── mcp-servers/
│   ├── evals/
│   ├── infra/aws/  infra/gcp/  infra/azure/   # Terraform modules
│   └── .github/workflows/
├── apps/                     # the product slices (Section 7)
│   ├── s1-portfolio/         # broker adapters + unified portfolio (AWS)
│   ├── s2-insights/          # wealth insights copilot (GCP)
│   ├── s3-orders/            # order assistant and risk guard, .NET (Azure)
│   └── web/                  # frontend
├── docs/                     # PROBLEM.md, architecture, runbooks
└── content/                  # LinkedIn drafts, diagrams, demo scripts
```

### 3.4 The daily loop (2 hours, split into blocks)
Your 2 hours do not need to be continuous. Split them into 2 to 4 blocks, for example a 30-minute morning block, a 60-minute evening build block and a 30-minute late block. Each block should end with a commit so you can pick up cleanly.
- **Block A, plan and learn (about 30 min):** steps 1 and the "explain first" part of step 2. Good for a commute or a morning slot.
- **Block B, build (about 60 min):** the core of step 2. This is the one block that needs focus.
- **Block C, ship and share (about 30 min):** steps 3 to 5.

1. **Plan (10 min):** open `journal/day-NNN.md` from the template (Section 10.1). Write today's single outcome.
2. **Build (80 min):** pair with Claude Code. Ask it to explain before it writes when the topic is new to you.
3. **Ship (15 min):** commit, push, and deploy if the day calls for it. CI must be green.
4. **Reflect (10 min):** fill in "what broke, what I learned, cost today".
5. **Share (5 min):** on post days, ask Claude for a draft from your journal and edit it in your own voice.

### 3.5 `CLAUDE.md` starter (put in repo root)
```markdown
# Project rules for Claude Code
- This is a public learning repo. Never add secrets, broker API keys or tokens, client names or real portfolio data. Use synthetic data only.
- Broker order tools default to the paper broker. Live order placement needs an explicit per-user flag and human approval.
- Default language: Python 3.12 with uv. Use TypeScript or C# only when the lab says so.
- Every agent must have: typed tool schemas, structured logging, OpenTelemetry traces, an eval suite under evals/, and a README with an architecture diagram (Mermaid).
- Infra is Terraform only. No click-ops. Every resource is tagged project=brokerbridge and day=<n>.
- Every deploy path must have a matching destroy path.
- MCP servers separate read, validate and write tools; write tools require explicit confirmation and are audit-logged.
- Explain new concepts briefly before writing code for them.
- Keep PRs small: one lab or one feature per PR.
```

### 3.6 Definition of done for any build
- [ ] Runs locally with one command
- [ ] Deploys with one command or one workflow run, and destroys with one
- [ ] Auth is not "public and open" (API key at minimum, OAuth/IAM by Phase 2)
- [ ] Eval suite passes in CI with a recorded score
- [ ] Traces visible in the cloud's observability tool
- [ ] README: problem, architecture diagram, how to run, eval results, cost per 1,000 requests
- [ ] Journal entry written

---

## 4. Setup and guardrails (Days 1 to 3)

### 4.1 Accounts and tools
| Item | Notes |
|------|-------|
| Claude Code + Anthropic API key (or Claude via Bedrock / Vertex AI / Foundry) | Using Claude through each cloud is itself a lesson in model access per cloud |
| AWS account | Separate from any employer account. Enable Bedrock model access in one region (e.g. us-east-1 or us-west-2) |
| GCP project | Billing account, enable Vertex AI, Cloud Run, Artifact Registry, Secret Manager |
| Azure subscription | Create a Microsoft Foundry project and resource group |
| GitHub | Public monorepo, Actions enabled |
| Local | Python 3.12 + `uv`, Node 22, .NET 8/9 SDK, Docker, Terraform, `aws`, `gcloud`, `az`, `gh` CLIs, VS Code |

### 4.2 Cost guardrails (do these on Day 2, before any deploy)
- **Budgets with alerts** on each cloud at e.g. USD 25, 50, 100 per month.
- Tag everything (`project=brokerbridge`). Run a `make destroy` at the end of each lab unless it is a live demo.
- Prefer scale-to-zero (Cloud Run, AgentCore Runtime, Container Apps).
- Use smaller models for evals and iteration (e.g. Claude Haiku), larger ones only for final runs.
- Weekly "cost review" journal line: spend per cloud.

### 4.3 Security guardrails
- GitHub Actions to cloud via **OIDC federation** only (AWS IAM role trust, GCP Workload Identity Federation, Azure federated credentials).
- Secrets in AWS Secrets Manager / GCP Secret Manager / Azure Key Vault. Never in `.env` files committed to git.
- Enable GitHub secret scanning and push protection on the repo.

---

## 5. Reference architecture you will build three times

Every cloud phase implements the same cloud-neutral shape. This is the core of your FDE "deploy anywhere" story.

```mermaid
flowchart LR
  U[User / Channel<br/>Web, Slack, Teams, API] --> GW[API / AI Gateway<br/>auth, rate limit, DLP]
  GW --> AG[Agent Runtime<br/>planner + tools loop]
  AG --> M[(Memory<br/>short & long term)]
  AG --> LLM[Model access<br/>Claude via Bedrock / Vertex / Foundry]
  AG --> MCPG[MCP Gateway / Tool registry]
  MCPG --> MCP1[MCP: read tools]
  MCPG --> MCP2[MCP: validate tools]
  MCPG --> MCP3[MCP: gated write tools<br/>HITL approval]
  MCP1 & MCP2 & MCP3 --> SYS[(Systems of record<br/>synthetic DBs, APIs)]
  AG --> OBS[Observability<br/>OTel traces, cost, evals]
  ID[Identity<br/>per-user OAuth, workload identity] -.-> GW & AG & MCPG
```

| Layer | AWS | GCP | Azure |
|-------|-----|-----|-------|
| Agent framework | Strands Agents, Claude Agent SDK, LangGraph | Google ADK, Claude Agent SDK, LangGraph | Microsoft Agent Framework (.NET and Python), Claude Agent SDK |
| Agent hosting | Bedrock AgentCore Runtime | Cloud Run, Vertex AI Agent Engine | Foundry Agent Service (hosted agents), Azure Container Apps |
| MCP hosting | AgentCore Runtime (MCP mode) | Cloud Run | Container Apps / Functions |
| Tool gateway | AgentCore Gateway (turns APIs and Lambdas into MCP tools) | Apigee / API Gateway | Azure API Management (AI gateway, MCP) |
| Identity | AgentCore Identity + Cognito / Entra / Okta | IAM, Workload Identity, Identity Platform | Entra ID, managed identity |
| Memory | AgentCore Memory | Agent Engine Memory Bank / Firestore | Foundry threads, Cosmos DB |
| Observability | AgentCore Observability + CloudWatch | Cloud Trace / Logging | Application Insights + Foundry tracing |
| Models | Bedrock (Claude, Nova, others) | Vertex AI Model Garden (Gemini, Claude) | Foundry models (GPT, Claude, others) |

> Services in this space change monthly. On the first day of each cloud phase, ask Claude to check the latest docs and release notes and update this table before you build.

---

## 6. The 100-day plan

Seven phases. Each week has a theme, daily build targets, a weekend build, and a LinkedIn post cadence (about 3 a week).

### Phase 0: Launch (Days 1 to 5)
| Day | Build / do | Output |
|-----|-----------|--------|
| 1 | Create repo, `CLAUDE.md`, journal template, README progress table. Write your "why FDE" statement | Repo live. **Post #1: "Day 1 of 100: becoming a self-made FDE"** |
| 2 | Cloud accounts, budgets, tags, OIDC from GitHub to all three clouds | `adr/0001-credentials-and-oidc.md` |
| 3 | Local toolchain; call Claude via the Anthropic API, Bedrock, Vertex AI and Foundry from one Python script | `labs/00-hello-four-endpoints` |
| 4 | Write the BrokerBridge problem statement and one scope doc per slice (see Section 7) | `docs/PROBLEM.md`, `apps/*/SCOPE.md` |
| 5 (big build) | Mock discovery with Claude playing a multi-broker investor and an advisor. Read each broker's API docs and list the differences in a comparison table | Discovery notes, `docs/broker-api-comparison.md`. **Post #2: why I am building a broker-agnostic frontend** |

### Phase 1: Agent and MCP fundamentals, hands-on (Days 6 to 25)
Goal: write agents and MCP servers from first principles before using managed platforms, so you can debug anything later.

**Week 2 (Days 6 to 12): Agents from scratch**
- D6: Raw tool-calling loop with the Anthropic SDK (no framework). Understand messages, tool_use, tool_result, stop reasons.
- D7: Structured outputs, retries, timeouts, token and cost accounting per run.
- D8: Same agent with the **Claude Agent SDK**; compare with your hand-rolled loop.
- D9: Same agent in **LangGraph** (state machine view). Write ADR: when to use which.
- D10: **Eval harness v1**: golden dataset (20 cases), pass/fail checks plus LLM-as-judge, runs in GitHub Actions.
- D11 to 12 (big build): S1 "walking skeleton": portfolio agent + a fake broker with 2 tools (holdings, positions) + evals, running locally.
- Posts: "Agents are just a loop", "Why I wrote evals before features".

**Week 3 (Days 13 to 19): MCP deep dive**
- D13: MCP server in Python (FastMCP): tools, resources, prompts. Test with MCP Inspector and Claude Code.
- D14: Transports: stdio vs Streamable HTTP. Run the server over HTTP in Docker.
- D15: The **read / validate / gated-write** pattern you already design at work, built in public on synthetic data, with an audit log.
- D16: MCP auth: OAuth 2.1 flow for remote MCP servers, per-user tokens.
- D17: Same MCP server in **C#** with the official .NET MCP SDK (keeps your .NET edge visible).
- D18 to 19 (big build): S1 broker adapters as MCP servers over a common schema: the fake broker plus one real broker (read-only, sandbox or your own account). Agent consumes them over HTTP.
- Posts: "MCP explained by an architect", "Read, validate, write: a safe MCP tool pattern for BFSI".

**Week 4 (Days 20 to 25): Production concerns**
- D20: Prompt-injection and tool-poisoning red-team tests added to the eval suite.
- D21: OpenTelemetry tracing for agent steps and tool calls; view locally in Jaeger or Langfuse.
- D22: Memory: short-term (conversation) vs long-term (facts, preferences). Implement a simple store.
- D23: Human-in-the-loop approval for write tools (approval queue + resume).
- D24: Multi-agent basics: supervisor + 2 specialists; agent-to-agent (A2A) protocol overview.
- D25 (big build): **Phase 1 retro** + `deploy-kit/agent` and `deploy-kit/evals` extracted as reusable modules.
- Post: "20 days in: what I got wrong about agents".

### Phase 2: AWS, Bedrock AgentCore (Days 26 to 43)
Goal: deploy S1 (broker adapters + unified portfolio) to AgentCore with Runtime, Gateway, Identity, Memory and Observability, all through Terraform and one GitHub Actions workflow.

- D26: Refresh the AWS row of Section 5 from current docs. Bedrock model access, IAM baseline.
- D27: **Strands Agents** hello world; compare with Claude Agent SDK.
- D28: Deploy the agent to **AgentCore Runtime** with the starter toolkit, then redo it in Terraform.
- D29: Deploy your MCP server to **AgentCore Runtime in MCP mode**; connect Claude Code to it.
- D30: **AgentCore Gateway**: expose a REST API (OpenAPI) and a Lambda as MCP tools; put your MCP server behind it.
- D31: **AgentCore Identity**: inbound auth with Cognito (or Entra/Okta), outbound OAuth to a third-party API on the user's behalf.
- D32 to 33 (big build): **AgentCore Memory** for session and long-term memory in S1 (user preferences, broker links, past questions).
- D34: **Observability**: traces and metrics in CloudWatch; dashboard for latency, tokens, cost, tool errors.
- D35: Guardrails: Bedrock Guardrails for PII and denied topics; map to your governance checklist.
- D36: One-click deploy: `deploy-kit/infra/aws` module + `deploy-aws.yml` workflow (plan on PR, apply on merge, OIDC).
- D37: Load test (e.g. k6 or Locust); record p50/p95 latency and cost per 1,000 requests.
- D38: Run evals against the deployed endpoint in CI (post-deploy gate).
- D39 to 40 (big build): S1 v1.0 polish: README, diagram, ADRs, 2 to 3 minute demo video.
- D41: FDE drill: write a 1-page "customer deployment runbook" for AgentCore in a regulated broker-dealer (VPC, KMS, audit, static egress IP).
- D42: Cost review and teardown of non-demo resources.
- D43: **Phase 2 retro**.
- Posts (6): AgentCore architecture explained, Gateway turning APIs into MCP, identity for agents, demo video, cost breakdown, lessons learned.

### Phase 3: GCP, ADK, Cloud Run and Agent Engine (Days 44 to 61)
Goal: build S2 (wealth insights copilot) on GCP, and port one S1 broker MCP server to Cloud Run to prove portability.

- D44: Refresh the GCP row. Enable APIs, Artifact Registry, Workload Identity Federation from GitHub.
- D45: **Google ADK** hello world; tools, sessions, callbacks. Compare to Strands and Claude Agent SDK.
- D46: Deploy an MCP server to **Cloud Run** with IAM-authenticated invocation.
- D47: ADK agent on Cloud Run consuming the MCP server (service-to-service auth).
- D48: Port one S1 broker MCP server to Cloud Run unchanged. Write ADR on what had to change.
- D49 to 50 (big build): S2 discovery + walking skeleton on ADK (allocation, concentration, P&L views).
- D51: Deploy S2 to **Vertex AI Agent Engine**; sessions and Memory Bank.
- D52: Claude on Vertex AI vs Gemini for the same task: quality, latency, cost comparison with your eval suite.
- D53: Data grounding: RAG over synthetic documents (Vertex AI Search or pgvector on Cloud SQL / AlloyDB).
- D54: **A2A**: S2 insights agent calls S1 portfolio agent across clouds (AWS to GCP).
- D55: Apigee or API Gateway in front of agents: quotas, keys, logging.
- D56 to 57 (big build): One-click deploy: `deploy-kit/infra/gcp` + `deploy-gcp.yml`.
- D58: Observability in Cloud Trace; eval gate post-deploy.
- D59: FDE drill: mock discovery with Claude as a skeptical CISO; write the security FAQ.
- D60: S2 v1.0 polish + demo video.
- D61: **Phase 3 retro**.
- Posts (6): ADK vs Strands vs Claude Agent SDK, MCP on Cloud Run, cross-cloud A2A, Claude vs Gemini eval results, demo, retro.

### Phase 4: Azure, Microsoft Foundry and Agent Framework (Days 62 to 78)
Goal: build S3 (order assistant and risk guard) on Azure in **.NET** (your home turf), connected to the broker MCP servers on AWS and GCP. This is the first phase with write tools: paper trading by default, static egress IP, HITL on every order.

- D62: Refresh the Azure row. Foundry project, model deployments, Entra app registrations, federated credentials for GitHub.
- D63: **Microsoft Agent Framework** in C#: agent with tools; same in Python for comparison.
- D64: **Foundry Agent Service**: create an agent with built-in tools; connect a remote MCP server (your Cloud Run one).
- D65: Host your C# MCP server on **Azure Container Apps** with managed identity and Entra auth.
- D66: **Azure API Management** as AI gateway: token rate limits, semantic caching, MCP exposure, logging.
- D67 to 68 (big build): S3 discovery + walking skeleton: intent to proposed order basket, pre-trade checks, paper broker fills.
- D69: Multi-agent workflow in Agent Framework (sequential, handoff, group chat) with HITL step.
- D70: Teams or web channel for S3, plus the BrokerBridge web frontend wired to all three slices.
- D71: Content Safety and prompt shields; map to your governance checklist.
- D72: Application Insights + Foundry tracing; evals in Foundry and in your own harness, compare.
- D73: One-click deploy: `deploy-kit/infra/azure` + `deploy-azure.yml` (Bicep is fine here if you prefer, write the ADR).
- D74 to 75 (big build): S3 v1.0 polish + demo video.
- D76: FDE drill: "customer has only Azure and strict data residency in India". Adapt the design; write the decision memo.
- D77: Cost review across all three clouds.
- D78: **Phase 4 retro**.
- Posts (5): .NET devs can build agents too, Foundry + MCP, APIM as AI gateway, demo, three-cloud cost comparison.

### Phase 5: FDE mastery, multi-cloud and governance (Days 79 to 92)
Goal: turn three builds into one coherent, opinionated platform and practise the customer side of the job.

- D79: `deploy-kit` v1: one interface, three targets. `make deploy CLOUD=aws|gcp|azure SOLUTION=s1`.
- D80: Shared governance pack: threat model (STRIDE for agents), OWASP Top 10 for LLM apps mapping, data classification, audit log schema.
- D81: Red-team day: run an automated attack suite (prompt injection, data exfiltration through tools, jailbreaks) against all three; fix and publish results.
- D82: Eval maturity: regression dashboards, drift checks, cost and latency SLOs.
- D83: Agent observability standard: one OTel schema across clouds.
- D84 to 85 (big build): **Interop capstone**: a supervisor agent that discovers and uses tools and agents across all three clouds via MCP and A2A.
- D86: FDE drill: full mock engagement. Claude plays a wealth-management COO. 45-minute discovery, then a scoping doc with success metrics.
- D87: Build the 2-day proof of concept from D86 using `deploy-kit` (time-boxed, this is the FDE muscle).
- D88: Present the PoC as you would to an exec: 10-minute demo + ROI slide.
- D89: System-design write-ups (3): "agent platform for a bank", "MCP gateway for 500 internal APIs", "multi-tenant agent hosting".
- D90: Write your point of view: **"How to deploy agents in regulated industries"** (LinkedIn article).
- D91 to 92 (big build): Buffer and catch-up.
- Posts (4): governance pack, red-team results, mock engagement story, the article.

### Phase 6: Portfolio, demo day and launch (Days 93 to 100)
- D93: Repo polish: top-level README as a portfolio landing page, progress table, all demo videos linked.
- D94: LinkedIn profile refresh: headline, About, Featured (repo, article, demo day video), skills.
- D95: Record **Demo Day**: 20-minute walkthrough of BrokerBridge (all three slices) and the deploy kit.
- D96: Mock FDE interviews with Claude (technical, customer scenario, behavioural). Write feedback.
- D97: Target list: FDE / AI solutions roles and companies; tailor your resume to the new portfolio.
- D98: Write the "100 days" retrospective: numbers (commits, deploys, posts, eval scores, spend).
- D99: Plan the next 100 (open-source contribution, certification, speaking).
- D100: **Launch post** with Demo Day video, repo and article.

---

## 7. The product: BrokerBridge, a broker-agnostic trading and wealth frontend

All 100 days build **one product** in three slices, one slice per cloud. This gives you a single, coherent portfolio story instead of three unrelated demos, and it is a real FDE problem: integrate several third-party systems that each behave differently, behind one safe interface.

**Repo:** `tariq-fde/brokerbridge` (working name, rename freely).

**Problem statement (draft):** Indian retail investors and advisors often hold accounts at several brokers (Zerodha, Angel One, DhanHQ, Upstox). Each has its own app, API, login flow and data format, so nobody sees one consolidated view of holdings, P&L, risk and cash, and acting across brokers means switching apps. BrokerBridge gives one frontend and one AI assistant over all of them, with read-first access and every order gated by explicit human approval.

### 7.1 Slices

| | Slice | Cloud | What it does | Key capabilities exercised |
|-|-------|-------|--------------|----------------------------|
| S1 | **Broker adapters + unified portfolio** | AWS AgentCore | One MCP server per broker behind a common schema (holdings, positions, funds, orders, quotes); a portfolio agent that answers "what do I own across all brokers, and how is it doing?" | Adapter pattern, MCP read/validate tools, AgentCore Gateway, Identity (per-user broker OAuth), Memory |
| S2 | **Wealth insights copilot** | GCP | Allocation, concentration and sector exposure, tax-lot and capital-gains views, plain-language "what changed this week", goal tracking | RAG over market and company data, factuality evals, Agent Engine, Claude vs Gemini comparison, cross-cloud A2A to S1 |
| S3 | **Order assistant and risk guard** (.NET) | Azure | Turns intent ("trim IT exposure to 20%") into a proposed order basket, runs pre-trade risk and rule checks, and sends orders only after the user approves each one | Gated-write MCP tools, HITL approval, multi-agent workflow, APIM gateway, Content Safety, full audit trail |
| UI | **Frontend** | Any (start on Cloud Run or Azure Static Web Apps) | Web app (Next.js or Angular, your call) with a consolidated dashboard and a chat panel | BFF pattern, streaming agent responses, auth |

### 7.2 Design rules specific to trading
- **Read first, write last.** Phases 1 to 3 are read-only. Order placement only arrives in Phase 4, behind human approval.
- **Paper trading by default.** Build a `paper` broker adapter that simulates fills, and make it the default everywhere. Live orders are a per-user opt-in flag, and never used in demos.
- **Regulatory awareness (India).** SEBI's retail algo trading framework (in force from 1 April 2026) covers broker APIs: order APIs generally need a whitelisted static IP, 2FA/OAuth login, rate limits and audit trails, and higher-frequency strategies need exchange registration. In the cloud that means a fixed egress IP (AWS NAT Gateway with Elastic IP, GCP Cloud NAT with a reserved IP, Azure NAT Gateway). Re-check each broker's current rules before Phase 4. BrokerBridge is an **assistant with human approval, not an autonomous trading bot.**
- **Credentials.** Users' broker tokens live only in the cloud identity / secrets service, are scoped per user, and expire daily as the brokers require. Never in logs, prompts or the repo.
- **Use what exists.** Zerodha already publishes an official Kite MCP server. Study it on Day 13 and decide in an ADR whether to wrap it or build your own adapter for a uniform schema.
- **No advice.** The assistant explains data and executes the user's own decisions. Add a disclaimer and an eval that checks it never gives buy/sell recommendations.
- **Synthetic first.** Phase 1 runs on a fake broker with generated portfolios so you can post screenshots publicly. Your real accounts are only for private testing.

### 7.3 Problem docs to write on Day 4
Create `docs/PROBLEM.md` and one `apps/<slice>/SCOPE.md` per slice with: user, pain today, success metric (with a baseline number), v1 scope, out of scope, data needed, risks (regulatory, security, broker API limits).

## 8. LinkedIn playbook

**Positioning line (draft):** *Technical Architect (14 yrs, BFSI) building and deploying production AI agents on AWS, GCP and Azure in public. 100 Days to FDE.*

**Cadence:** 3 posts a week (about 35 total), 1 long-form article (Day 90), 1 video (Day 95).

**Post formats to rotate**
1. **Build log:** "Day N: I deployed X. Here is the one thing that broke and how I fixed it." + screenshot or diagram.
2. **Architect's explainer:** one diagram, five bullets, one opinion.
3. **Comparison:** same task on three clouds or three frameworks, with a table of numbers.
4. **Demo:** 60 to 90 second screen recording.
5. **Lesson / opinion:** something you changed your mind about.

**Rules**
- Show numbers: latency, cost, eval scores, lines of IaC.
- Link the repo in the first comment, not the post body.
- Use a consistent tag: `#100DaysFDE`, plus 2 to 3 topical tags (#AgenticAI #MCP #AWS).
- Never name employers' clients or show their systems.
- I draft from your journal; you always edit for your own voice before posting.

**Post template**
```
Day {N}/100 of becoming a Forward Deployed Engineer.

{Hook: one surprising sentence}

What I built: {1 to 2 lines}
What broke: {1 line}
What I learned: {1 to 3 bullets}
Numbers: {latency / cost / eval score}

{Diagram or screenshot}

Repo in comments. #100DaysFDE #AgenticAI #MCP
```

---

## 9. Skills checklist (tick as you go)

**Agent engineering**
- [ ] Hand-written tool-calling loop
- [ ] Claude Agent SDK, Strands, ADK, Microsoft Agent Framework, LangGraph
- [ ] Memory (short and long term), HITL, multi-agent, A2A
- [ ] Structured outputs, retries, cost tracking

**MCP**
- [ ] Python, TypeScript and C# servers
- [ ] stdio and Streamable HTTP transports
- [ ] OAuth for remote servers, per-user identity
- [ ] Hosted on AgentCore Runtime, Cloud Run and Container Apps
- [ ] Behind AgentCore Gateway and APIM

**Production**
- [ ] Terraform for all three clouds, OIDC CI/CD, one-click deploy and destroy
- [ ] OTel tracing, dashboards, cost per request
- [ ] Evals in CI, post-deploy gates, red-team suite
- [ ] Guardrails: Bedrock Guardrails, Azure Content Safety, custom DLP

**FDE**
- [ ] 5 discovery drills, 3 scoping docs, 3 demo videos
- [ ] 1 time-boxed 2-day PoC
- [ ] 3 system-design write-ups, 1 POV article

---

## 10. Templates

### 10.1 Daily journal (`journal/day-NNN.md`)
```markdown
# Day NNN: <title>
**Phase:** <n> | **Date:** <yyyy-mm-dd> | **Hours:** <h>

## Today's single outcome
## What I built (links to commits / PRs / endpoints)
## What broke and how I fixed it
## What I learned
## Cost today (AWS / GCP / Azure / API)
## Tomorrow
## Post? (yes/no + hook)
```

### 10.2 ADR (`adr/NNNN-title.md`)
```markdown
# NNNN: <decision>
Status: proposed | accepted | superseded
Context:
Options considered:
Decision:
Consequences (good / bad):
```

### 10.3 Weekly review (every Sunday)
- Outcomes vs plan, and what slipped
- Spend vs budget
- Posts published and best-performing one
- One thing to stop, start, continue

---

## 11. Rules of the cohort

1. **Build first, read second.** Read docs only to unblock today's build.
2. **Ship daily.** A small deployed thing beats a large local one.
3. **Same architecture, three clouds.** Portability is the lesson.
4. **Evals before features.** No eval, no merge.
5. **Destroy what you do not demo.** Watch the budget weekly.
6. **Synthetic data only.** Protect your employer and clients.
7. **Buffer is built in.** Days 91 to 92 absorb slips. If you fall more than 5 days behind, cut scope (drop a solution's stretch items), do not extend the deadline.
8. **Your voice on LinkedIn.** Claude drafts, you decide.

---

## 12. How to start (Day 1 kickoff checklist)

- [x] Start date (Mon 14 Dec 2026) and daily hours (2 hours, split) confirmed.
- [x] Product chosen: BrokerBridge (Section 7).
- [ ] Create `tariq-fde/brokerbridge` on GitHub and attach it to this project so Claude can open PRs.
- [ ] Decide how deployments run: Claude Code on your machine, a Remote Control session, or GitHub Actions with OIDC (recommended: all three, OIDC for anything repeatable).
- [ ] Ask Claude: "Start Day 1" in a new thread.

---

### Sources consulted for current service names (Dec 2026)
- [Amazon Bedrock AgentCore developer guide and release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.md)
- [Deploy MCP servers in AgentCore Runtime](https://docs.aws.amazon.com/zh_tw/bedrock-agentcore/latest/devguide/runtime-mcp.html)
- [Unite MCP servers through AgentCore Gateway](https://aws.amazon.com/de/blogs/machine-learning/transform-your-mcp-architecture-unite-mcp-servers-through-agentcore-gateway/)
- [Host MCP servers on Cloud Run](https://docs.cloud.google.com/run/docs/host-mcp-servers?hl=ja)
- [Codelab: ADK agent using an MCP server on Cloud Run](https://codelabs.developers.google.com/codelabs/cloud-run/use-mcp-server-on-cloud-run-with-an-adk-agent)
- [Codelab: Build, secure and deploy an MCP server on Google Cloud](https://codelabs.developers.google.com/secure-mcp-server-gcp)
- [Single-agent AI system using ADK and Cloud Run](https://docs.cloud.google.com/architecture/single-agent-ai-system-adk-cloud-run?authuser=2)
- [What's new in Microsoft Foundry, Build 2026](https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-build-2026/)
- [Foundry Agent Service at Build 2026](https://devblogs.microsoft.com/foundry/agent-service-build2026/)
- [Foundry Agent Service: MCP tools](https://learn.microsoft.com/sr-latn-rs/azure/ai-foundry/agents/how-to/tools/model-context-protocol)
- [Introducing Microsoft Agent Framework](https://azure.microsoft.com/blog/introducing-microsoft-agent-framework/)
- [SEBI retail algo trading rules from April 2026 (Fyers)](https://support.fyers.in/portal/en/kb/articles/what-are-the-new-sebi-rules-for-retail-algo-trading-from-april-01-2026)
- [Zerodha: overview of NSE circular on the retail algo framework](https://zerodha.com/z-connect/general/a-comprehensive-overview-of-nses-circular-on-the-new-retail-algo-trading-framework)
- [Angel One: SmartAPI access changes from 1 April 2026](https://www.angelone.in/news/market-updates/what-s-changing-in-angel-one-s-smartapi-access-from-april-1-2026)
- [Zerodha Kite MCP server (official)](https://github.com/zerodha/kite-mcp-server)

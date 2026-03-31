# Lease Manager — Workflow Plan

An automated commercial lease management pipeline that tracks lease expirations, calculates rent escalations, generates renewal proposals, analyzes lease terms for compliance, and produces portfolio-level reports. Uses python3 for real NPV/escalation math, jq for lease data aggregation, and memory MCP for portfolio history.

## Agents

| Agent | Model | Role |
|---|---|---|
| **lease-parser** | claude-haiku-4-5 | Parses lease documents into structured JSON — extracts key dates, rent schedules, escalation clauses, options, tenant/landlord obligations |
| **date-tracker** | claude-haiku-4-5 | Monitors critical dates (expirations, option windows, notice deadlines), generates urgency-ranked alerts, flags missed deadlines |
| **escalation-calculator** | claude-sonnet-4-6 | Calculates CPI-based and fixed-rate rent escalations, NPV analysis of renewal vs relocation, amortization schedules using python3 |
| **negotiation-briefer** | claude-sonnet-4-6 | Produces renewal negotiation briefs — market comps, leverage points, recommended terms, BATNA analysis, counter-offer strategies |
| **portfolio-reporter** | claude-sonnet-4-6 | Aggregates portfolio-level metrics — total rent obligations, upcoming expirations, vacancy risk, budget forecasts, compliance status |

## Phase Pipeline

```
1. parse-leases           → Extract structured data from all lease files
2. check-critical-dates   → Scan for upcoming deadlines and missed notices
3. calculate-escalations  → Run rent escalation and NPV math
4. assess-lease-action    → Decision: renew / renegotiate / terminate / holdover
   ├─ renew       → generate-renewal-brief
   ├─ renegotiate → generate-renewal-brief (with negotiation focus)
   ├─ terminate   → generate-termination-notice
   └─ holdover    → generate-holdover-memo
5. generate-renewal-brief → Draft renewal proposal with market comps and terms
6. review-brief           → Decision: approve / rework / reject
   ├─ rework → generate-renewal-brief (max 2 attempts)
   └─ reject → assess-lease-action
7. generate-portfolio-report → Aggregate portfolio summary and compliance report
```

### Scheduled Workflows
- **daily-critical-dates**: Every morning at 7 AM — scan for deadlines within 90 days
- **monthly-rent-roll**: 1st of each month — generate full rent roll with escalation tracking
- **quarterly-portfolio-review**: 1st of Jan/Apr/Jul/Oct — comprehensive portfolio analysis

## Decision Contracts

### assess-lease-action
```yaml
required_fields: [verdict, reasoning, urgency]
# verdict: renew | renegotiate | terminate | holdover
# urgency: immediate | 30-day | 60-day | 90-day
```

### review-brief
```yaml
required_fields: [verdict, reasoning]
# verdict: approve | rework | reject
```

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| filesystem | @modelcontextprotocol/server-filesystem | Read/write lease data files, reports, configs |
| memory | @modelcontextprotocol/server-memory | Track lease portfolio history, market baselines, negotiation outcomes |
| sequential-thinking | @modelcontextprotocol/server-sequential-thinking | Complex lease term analysis and negotiation strategy |
| github | gh-cli-mcp | Create issues for lease action items (renewals, terminations, compliance) |

## Data Model

### Input Files (data/)
- `leases/` — Individual lease JSON files (one per lease)
  - `lease-suite-100.json` — Lease terms, dates, rent schedule, clauses
  - `lease-suite-200.json`
  - `lease-suite-310.json`
  - `lease-warehouse-a.json`
  - `lease-retail-1.json`
- `portfolio-config.json` — Portfolio-level settings (entity info, reporting prefs, escalation indices)
- `market-comps.json` — Market comparable rent data by submarket

### Output Files (reports/)
- `critical-dates-alert.json` — Urgency-ranked list of upcoming deadlines
- `critical-dates-alert.md` — Human-readable critical dates report
- `rent-roll.json` — Current rent roll with escalation history
- `rent-roll.md` — Formatted rent roll report
- `escalation-schedule.json` — Projected escalations for all leases
- `renewal-brief-{lease-id}.json` — Renewal proposal for specific lease
- `renewal-brief-{lease-id}.md` — Human-readable renewal brief
- `termination-notice-{lease-id}.md` — Termination notice draft
- `holdover-memo-{lease-id}.md` — Holdover analysis memo
- `portfolio-summary.json` — Aggregate portfolio metrics
- `portfolio-summary.md` — Executive portfolio report
- `compliance-report.md` — Lease compliance status across portfolio

## Sample Data

A mid-size commercial real estate portfolio with 5 leases:

1. **Suite 100** — Office, 5,000 SF, $32/SF, 3% annual escalation, expires 2026-09-30 (6 months out — renewal window open)
2. **Suite 200** — Office, 3,200 SF, $28/SF, CPI escalation, expires 2026-06-15 (2.5 months — URGENT, 90-day notice deadline approaching)
3. **Suite 310** — Office, 1,800 SF, $35/SF, fixed 2.5% escalation, expires 2027-03-01 (11 months — routine monitoring)
4. **Warehouse A** — Industrial, 12,000 SF, $14/SF, CPI escalation capped at 4%, expires 2026-05-31 (2 months — CRITICAL, notice period may have passed)
5. **Retail Unit 1** — Retail, 2,400 SF, $45/SF + 6% of gross sales over $500K, 3.5% annual escalation, expires 2026-12-31 (9 months — option to renew, 180-day notice window)

Portfolio entity: Meridian Properties LLC, Austin TX.

## Directory Structure

```
examples/lease-manager/
├── PLAN.md
├── README.md
├── CLAUDE.md
├── .ao/
│   └── workflows/
│       ├── agents.yaml
│       ├── phases.yaml
│       ├── workflows.yaml
│       ├── mcp-servers.yaml
│       └── schedules.yaml
├── data/
│   ├── leases/
│   │   ├── lease-suite-100.json
│   │   ├── lease-suite-200.json
│   │   ├── lease-suite-310.json
│   │   ├── lease-warehouse-a.json
│   │   └── lease-retail-1.json
│   ├── portfolio-config.json
│   └── market-comps.json
└── reports/
    └── .gitkeep
```

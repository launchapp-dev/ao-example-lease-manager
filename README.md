# Lease Manager

Automated commercial lease management pipeline — tracks lease expirations, calculates rent escalations, generates renewal proposals, and produces portfolio-level reports.

## What It Does

- **Daily critical date monitoring** — scans all leases for upcoming deadlines (renewals, terminations, notice periods) and creates GitHub issues for urgent items
- **Rent escalation calculations** — applies CPI and fixed-rate escalations using python3, produces rent roll with 5-year projections
- **Renewal negotiation briefs** — generates market-comp-backed proposals with BATNA analysis and recommended terms
- **Portfolio reporting** — aggregates WALT, expiration schedules, vacancy risk, and compliance status
- **Multi-path decisions** — routes leases to renew / renegotiate / terminate / holdover workflows based on urgency and market analysis

## Sample Portfolio

Meridian Properties LLC, Austin TX — 5 active leases across office, industrial, and retail:

| Lease | Tenant | SF | $/SF | Expiration | Status |
|-------|--------|-----|------|------------|--------|
| Suite 100 | Apex Consulting | 5,000 | $32 | 2026-09-30 | Renewal window open |
| Suite 200 | BlueSky Technologies | 3,200 | $28 | 2026-06-15 | **URGENT — notice deadline Mar 17** |
| Suite 310 | Pinecrest Advisory | 1,800 | $35 | 2027-03-01 | Routine monitoring |
| Warehouse A | TexOps Distribution | 12,000 | $14 | 2026-05-31 | **CRITICAL — notice deadline passed** |
| Retail Unit 1 | Vida Natural Foods | 2,400 | $45 | 2026-12-31 | Option window Jul 5 |

## Quick Start

```bash
# 1. Set up environment
cp .env.example .env
# Edit .env with your GITHUB_TOKEN

# 2. Start the AO daemon
ao daemon start --autonomous

# 3. Run the full lease management pipeline
ao queue enqueue \
  --title "lease-manager" \
  --description "Full portfolio review — parse leases, check critical dates, calculate escalations, generate renewal briefs" \
  --workflow-ref lease-management

# 4. Watch it run
ao daemon stream --pretty

# 5. View results
ls reports/
cat reports/critical-dates-alert.md
cat reports/rent-roll.md
cat reports/portfolio-summary.md
```

## Workflows

| Workflow | Description | Schedule |
|----------|-------------|----------|
| `lease-management` | Full pipeline — parse, analyze, brief, report | On demand |
| `daily-critical-dates` | Scan for deadlines within 90 days | Daily at 7 AM |
| `monthly-rent-roll` | Rent roll update with escalation tracking | 1st of month |
| `quarterly-portfolio-review` | Full portfolio analysis | Jan/Apr/Jul/Oct 1 |

## Agents

| Agent | Model | Role |
|-------|-------|------|
| **lease-parser** | claude-haiku-4-5 | Parses lease JSON into normalized schema |
| **date-tracker** | claude-haiku-4-5 | Monitors critical dates, generates urgency alerts |
| **escalation-calculator** | claude-sonnet-4-6 | CPI/fixed escalations, NPV analysis, amortization |
| **negotiation-briefer** | claude-sonnet-4-6 | Renewal briefs with market comps and BATNA |
| **portfolio-reporter** | claude-sonnet-4-6 | Portfolio aggregation, compliance reports |

## AO Features Demonstrated

- **Scheduled workflows** — daily, monthly, and quarterly automation
- **Multi-agent pipeline** — specialized agents for parsing, tracking, calculating, and reporting
- **Command phases** — python3 for real financial math (NPV, escalations, amortization)
- **Decision contracts** — lease-action routing with urgency fields
- **Phase routing** — branches to renew/renegotiate/terminate/holdover based on analysis
- **Memory MCP** — tracks negotiation history and market baselines across runs
- **GitHub MCP** — creates issues for lease action items and compliance tasks

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `GITHUB_TOKEN` | Yes | GitHub PAT for creating lease action issues. Scopes: `repo`. Get at [github.com/settings/tokens](https://github.com/settings/tokens) |

## Data

Edit `data/leases/*.json` with your actual lease data. The pipeline expects:

- `lease_id` — unique identifier
- `tenant_name`, `suite`, `rsf` — tenant and space info
- `lease_start`, `expiration_date` — key dates
- `monthly_rent`, `base_rent_per_sf_annual` — rent amounts
- `escalation_type` — `"fixed"` or `"cpi"`
- `escalation_rate` — annual rate (e.g., `0.03` for 3%)
- `renewal_notice_days`, `renewal_notice_deadline` — notice requirements

Update `data/portfolio-config.json` with your entity name and financial assumptions.
Update `data/market-comps.json` with current market data for your submarket.

## Output

| File | Description |
|------|-------------|
| `reports/critical-dates-alert.md` | Urgency-ranked deadline alerts |
| `reports/rent-roll.md` | Current rent roll with escalation projections |
| `reports/escalation-schedule.json` | 5-year forward escalation model |
| `reports/renewal-brief-{id}.md` | Renewal negotiation brief per lease |
| `reports/portfolio-summary.md` | Executive portfolio summary |
| `reports/compliance-report.md` | Compliance status across portfolio |

# Lease Manager — Agent Instructions

This is a commercial lease management pipeline for Meridian Properties LLC, Austin TX.

## Project Structure

```
lease-manager/
├── data/
│   ├── leases/          # Input: one JSON file per lease
│   ├── parsed/          # Generated: normalized lease data (created by parse-leases phase)
│   ├── portfolio-config.json   # Entity settings, WACC, CPI rate
│   └── market-comps.json       # Market comparable rent data by submarket
└── reports/             # Output: all generated reports
```

## Key Facts

- **Entity**: Meridian Properties LLC, Austin TX
- **Portfolio**: 5 active leases — 3 office, 1 industrial, 1 retail
- **Critical situation**: Warehouse A notice deadline has passed (2026-03-03) — treat as highest priority
- **Reporting date**: 2026-03-31 (use this as "today" for date calculations)

## Escalation Math

For **fixed** escalations:
```
new_rent = current_rent * (1 + escalation_rate)
```

For **CPI** escalations:
```
new_rent = current_rent * (1 + min(max(cpi_rate, cpi_floor), cpi_ceiling))
```

Where `cpi_rate` comes from `portfolio-config.json` (currently 3.5%).

NPV formula for renewal vs relocation:
```python
# Use standard DCF with WACC from portfolio-config.json (8%)
npv = sum(cf / (1 + wacc)**t for t, cf in enumerate(cash_flows))
```

## GitHub Issues

Create issues in the repo specified in `portfolio-config.json` under `github_repo`.
Label issues: `lease-action`, plus urgency level (`critical`, `urgent`, `high`, `medium`).

## Decision Rules

The `assess-lease-action` phase uses this logic:
1. **holdover** — expiration_date has passed and no renewal signed
2. **terminate** — notice deadline passed with no tenant response (document legal risk)
3. **renegotiate** — market rent > current rent by 15%+ (landlord has leverage)
4. **renew** — good tenant, market rent within 10%, approaching window

## File Naming

- Parsed leases: `data/parsed/{lease_id}.json`
- Renewal briefs: `reports/renewal-brief-{lease_id}.md`
- Termination notices: `reports/termination-notice-{lease_id}.md`
- Holdover memos: `reports/holdover-memo-{lease_id}.md`

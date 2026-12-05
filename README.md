# The Green Dashboard Paradox - A Business Analyst Case Study

## Problem
Dashboard showed all SLAs met - green across the board. But top 10 customers were leaving.

## What I Did
- Analyzed 100 tickets in Excel, split by segment (Enterprise vs SMB)
- Found Enterprise customers (58% of volume) wait 292 min avg vs SMB 115 min - 2.5x gap
- Found SLA clock stops at "assigned" not "resolved" - so dashboard was hiding real wait
- Root Cause: 40% delay from L1 to L2 Handover Delay

## Business Impact
- Dashboard Shows: $0 at risk
- Actual Risk: ~$12,000/month (estimated - 10 accounts x ~$1,200/month)

## Recommendations
1. Redefine SLA around Customer Wait Time (until closed)
2. Give Enterprise its own queue
3. Add handover checklist between L1 and L2

## Files In This Repo
- Excel File - Raw data + Analysis
- Dashboard - Charts A, B, C
- Report PDF - Full Case Study Report
- Business Questions - Case study questions given by Guidance Director

## Key Lesson
Dashboard wasn't wrong - it was measuring the wrong moment.

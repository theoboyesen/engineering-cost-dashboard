# Weekly Cost Report — Week of 2026-04-01

## Summary

| Metric | Value |
|--------|-------|
| **Month-to-Date Spend** | $37.42 |
| **Projected Month-End** | $45.00 |
| **Monthly Budget** | $50.00 |
| **Budget Utilization** | 74.8% |
| **Week-over-Week Change** | +6% |

---

## Top Services by Spend

| Rank | Service | MTD Spend | % of Total | Trend |
|------|---------|-----------|------------|-------|
| 1 | Amazon EC2 | $18.75 | 50% | ↑ |
| 2 | Amazon RDS | $12.47 | 33% | → |
| 3 | Amazon S3 | $6.20 | 17% | ↓ |

---

## Active Alerts

- [x] Cost alarm triggered at 80% budget threshold (>$40)
- [ ] Budget exceeded (>$50)

---

## Actions Taken This Week

1. Reviewed EC2 usage and identified over-provisioned instance sizes  
2. Rightsized compute workload (reduced instance size where possible)  
3. Removed unused storage objects in S3 to reduce storage costs  

---

## Dashboard Screenshots

- Engineering Dashboard: `screenshots/engineering-dashboard.png`  
- Executive Summary: `screenshots/executive-dashboard.png`  

---

## Next Week Focus

- Implement automated instance scheduling (shutdown during idle hours)  
- Evaluate use of reserved instances or savings plans for EC2  
- Continue monitoring cost anomaly alerts and adjust thresholds if needed  
# 📊 IT Helpdesk Performance Dashboard

An interactive 4-page Power BI dashboard that tracks IT helpdesk performance: SLA compliance, ticket volume, resolution time, customer satisfaction and agent workload.

> Practice project built on *synthetic (made-up) data*.

## 🔑 Highlights
- *20,000 tickets* from Jan 2025 to Nov 2026
- *Star schema* data model with a dedicated Date table
- *DAX measures* including SLA %, Reopen %, Avg CSAT and YoY change
- *4 report pages* with slicers for year, team and category

## ❓ Business Questions
- Are tickets being resolved within SLA?
- Which categories miss SLA the most?
- How does ticket volume change over time?
- How is the workload spread across teams and agents?

## 📌 Key Metrics
| Metric | Value |
|---|---|
| Total Tickets | 20,000 |
| Open Tickets | 25 |
| SLA Met | 82.4% |
| Avg CSAT | 3.91 / 5 |
| Avg Resolution Time | 12.97 hours |
| Reopen Rate | 5.4% |

## 💡 Key Insights
- *Network and VPN* has the lowest SLA compliance (79.1%)
- Network and VPN tickets roughly *doubled in July and August 2026*
- Ticket volume (Jan–Nov) stayed *almost flat* from 2025 to 2026

## 🗂️ Report Pages
1. *Overview* – KPIs, monthly trend, tickets by category and city
2. *SLA* – SLA % and resolution time by category and city
3. *Team* – agent workload and scorecard
4. *Ticket Details* – ticket-level list with filters

## 🛠️ Tools
Power BI Desktop · Power Query · DAX · Data Modelling

## 📁 Folder Structure
- data/ – CSV files
- powerbi/ – Power BI project and DAX measures

## ▶️ How to Open
1. Download and extract the repository
2. Open powerbi/IT_Helpdesk.pbip in Power BI Desktop
3. Click *Refresh*

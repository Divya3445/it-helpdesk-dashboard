<div align="center">

# 📊 IT Helpdesk Performance Dashboard

*A 4-page Power BI report on SLA compliance, ticket trends, customer satisfaction and agent workload*

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0B2545?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-13807F?style=for-the-badge)

</div>

> ℹ️ Practice project built on *synthetic (made-up) data*.

---

## 🎯 Objective
To help an IT helpdesk see whether tickets are resolved on time, where it is falling behind and how work is spread across the team.

## 📌 Key Numbers

| 🎫 Tickets | 📂 Open | ✅ SLA Met | ⭐ CSAT | ⏱️ Avg Resolution | 🔁 Reopen |
|:---:|:---:|:---:|:---:|:---:|:---:|
| *20,000* | *25* | *82.4%* | *3.91 / 5* | *12.97 hrs* | *5.4%* |

## 💡 Key Insights
- 🔴 *Network and VPN* has the lowest SLA compliance (*79.1%*)
- 📈 Network and VPN tickets roughly *doubled in July and August 2026*
- ➖ Ticket volume (Jan–Nov) stayed *almost flat* from 2025 to 2026

## 🖼️ Dashboard Preview

### 1️⃣ Overview
KPIs, monthly trend and tickets by category
![Overview](images/screenshot%201.png)

### 2️⃣ SLA
SLA % by category and city, resolution time and reopen rate
![SLA](images/screenshot%202.png)

### 3️⃣ Team
Agent workload and scorecard
![Team](images/screenshot%203.png)

### 4️⃣ Ticket Details
Ticket-level list with category filter
![Ticket Details](images/screenshot%204.png)

## 🧩 Data Model
Star schema: *fact_ticket* linked to *category, **employee, **agent* and *date* tables.

## 🚀 Recommendations
- Find the cause of the July–August network spike
- Track Network and VPN SLA every week
- Review reopened tickets to reduce repeat work

## 📁 Repository Structure

| Folder | Contents |
|---|---|
| Powerbi/ | Power BI file |
| data/ | CSV files |
| images/ | Dashboard screenshots |
| Report/ | [Project report](Report/IT_Helpdesk_Project_Report.pdf) |

## ▶️ How to Open
Download Powerbi/IT_Helpdesk.pbix and open it in *Power BI Desktop*.

---

<div align="center">

*Divya Ubhale*
[LinkedIn](https://linkedin.com/in/divyaubhale) · [GitHub](https://github.com/Divya3445)

</div>

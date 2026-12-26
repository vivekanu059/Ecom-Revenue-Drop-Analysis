# E-Commerce Retention & Delivery SLA Investigation (100K+ Orders)

> **Focus:** Product Operations · Growth Analytics · Root Cause Analysis  
> **Action Playbook:** [Product & Ops Retention Playbook (SLA Mitigation + A/B Experiments)](docs/RETENTION_PLAYBOOK.md)

An end-to-end SQL + Python investigation across **100,000+ e-commerce orders (9 relational tables)** modeled into a **Star Schema** to answer one core question: *Is marketplace growth driven by loyal repeat customers, or masked by constant new-user acquisition?*

---

## Key Findings
* **High Delivery Completion, Severe Churn:** While **~97.8%** of orders were delivered successfully, only **~5–7%** of customers returned to place a second order after Month 1 (**93–95% Month-1 churn**).
* **Acquisition Treadmill:** Revenue growth was almost entirely acquisition-driven rather than retention-driven, creating unsustainable CAC dependency.
* **Operational Bottleneck:** Late deliveries (`actual_delivery > estimated_delivery`) and lack of post-purchase re-engagement disproportionately depressed repeat-purchase rates.

---

## Investigation-to-Action Workflow

```mermaid
flowchart LR
    A["9 Raw Relational Tables<br/>(100K+ Orders)"] --> B["Star Schema Modeling<br/>(Fact Orders + Dim Customers/Products)"]
    B --> C["T-SQL & Python Cohort Analysis<br/>(97.8% Delivery vs 5-7% M1 Retention)"]
    C --> D["Root-Cause Segmentation<br/>(Delivery SLA Delay, Category, Payment)"]
    D --> E["Product Ops Action:<br/>Automated SLA Delay Alerts"]
    D --> F["PM Growth Experiment:<br/>Day-7 Reorder Nudge A/B Test"]
```

---

## Recommended Product & Ops Actions
*(Full specs, SQL segments, and guardrail metrics in [docs/RETENTION_PLAYBOOK.md](docs/RETENTION_PLAYBOOK.md).)*

1. **Ops — Delivery SLA Breach Mitigation:** Trigger proactive delay notifications and an automated apology voucher when `actual_delivery - estimated_delivery > 2 days` to protect repeat-purchase trust.
2. **Product — Day-7 Second-Order Activation A/B Test:** Test a personalized "Buy Again" / Day-7 reorder incentive for first-time buyers in high-repeat categories, targeting a lift in Month-1 retention from **~6% → 10–12%** while guarding gross margin.

---

## Tech Stack
* **Data Modeling & SQL:** MS SQL Server (T-SQL), Star Schema (Draw.io ERD)
* **Analytics & Visualization:** Python (Pandas, Seaborn), Interactive KPI Dashboard (HTML/JS)

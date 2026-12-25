# Product & Ops Retention Playbook — E-Commerce Revenue Drop Analysis

**Context:** Analysis of 100,000+ historical e-commerce orders across 9 tables revealed **97.8% delivery completion** but only **5–7% Month-1 customer retention**.  
**Goal:** Move from observational cohort reporting to concrete **Product Operations** and **Product Management** interventions.

---

## 1. Root-Cause Segmentation Framework
To isolate *why* 93–95% of first-time buyers do not return after Month 1, cohort retention is segmented across three operational dimensions:
1. **Delivery SLA Variance (`actual_delivery_date - estimated_delivery_date`):** Compare Month-1 repeat rate for on-time orders (`<= 0 days`) vs. delayed orders (`> 2 days`).
2. **Product Category Repeatability:** Separate one-off durable goods (furniture/electronics) from high-frequency consumables (health, beauty, household).
3. **Order Value & Payment Friction:** Check whether installment/boleto or high-freight-ratio orders correlate with one-and-done behavior.

---

## 2. Product Operations Intervention: Delivery SLA Recovery Loop
| Trigger Condition | Automated Ops Action | Owner | Success Metric |
| :--- | :--- | :--- | :--- |
| Order carrier scan delayed `> 24h` past dispatch SLA | Send proactive SMS/WhatsApp ETA update (before user contacts Support) | Product Ops + Logistics | `-25%` "Where is my order?" (WISMO) tickets |
| `actual_delivery > estimated_delivery + 2 days` | Auto-issue `5%` next-order credit valid for 14 days | Product Ops + CRM | Repeat rate of delayed cohort matches on-time baseline |

---

## 3. Product Management A/B Experiment Proposals

### Experiment A: Day-7 Personalized Reorder Nudge
* **Hypothesis:** First-time buyers in consumable/high-repeat categories forget the platform after delivery; a Day-7 personalized reorder reminder with free shipping on Order #2 will lift Month-1 retention.
* **Design:** 50% Control (no post-delivery nudge) vs. 50% Variant (Day-7 email/push with 14-day free-shipping voucher).
* **Primary Metric:** **Month-1 Repeat Purchase Rate** (Target: `6% → 10%`).
* **Guardrail Metrics:** Net Contribution Margin per Order, Unsubscribe/Spam Report Rate (`< 0.5%`).

### Experiment B: 1-Click "Buy Again" Module on Home Screen
* **Hypothesis:** Reducing search friction for returning users who previously rated an order `4–5 stars` will increase 30-day repeat conversion.
* **Design:** 50% Control (standard category feed) vs. 50% Variant (top-of-page "Reorder your essentials" card).
* **Primary Metric:** **30-Day Returning Session-to-Order Conversion Rate**.
* **Guardrail Metric:** Page Load Latency (`< 200ms` delta), Cart Abandonment Rate.

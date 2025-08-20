# aws-cost-budget

Monitor AWS spending using **AWS Cost Budgets** with alerts when thresholds are exceeded.

---

## 📌 Overview
Create a monthly cost budget to track AWS usage and receive notifications when approaching limits.
![Workflow Diagram](budget.png)

---

## 🛠 Steps
1. Sign in as IAM user with Billing permissions.
2. Navigate to **Budgets** → **Create budget** → **Cost budget**.
3. Set budget name, period, start date, and amount (e.g., $15).
4. Optional: Filter by linked accounts, services, or tags.
5. Configure alerts (e.g., 80% threshold) to email/SNS.
6. Review and create the budget.
---

## 📸 Screenshot
![Budget Setup](budget-creation.png)
![Workflow Configure](budget-overview.png)
---

## 🔗 Reference
[AWS Docs – Create a Cost Budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html)


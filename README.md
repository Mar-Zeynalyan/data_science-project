# Telco Customer Churn Analysis

An exploratory data analysis (EDA) project investigating the key drivers of customer attrition in the Telco dataset, identifying high-risk customer segments, and proposing actionable retention strategies.

## Project Overview
Customer retention is critical for telecom businesses, as acquiring new customers is significantly more expensive than retaining existing ones. This project analyzes **7,032 customer records** to understand **why** customers leave, validate feature relationships through visualization, and lay the groundwork for predictive modeling.

* **Baseline Churn Rate:** **26.58%** (1,869 out of 7,032 customers left; ~1 in 4 customers cancels their service).
* **Retention Rate:** **73.42%** (5,163 customers stayed).
* **Class Imbalance Note:** Due to the ~73% vs. 27% split, accuracy alone is misleading for future modeling—metrics such as **Recall, Precision, F1-score, and ROC-AUC** should be prioritized.

---

## Feature Engineering
To better capture customer behavior and risk profiles, the following features were created:
* `tenure_group` — Categorical grouping of customer tenure (from new 0–1 yr customers to long-term clients).
* `streaming_count` — Total number of streaming services subscribed to by the customer.
* `num_services` — Overall count of active add-on services.
* `has_security_or_support` — Binary indicator for having `OnlineSecurity` or `TechSupport`.
* `has_family` — Binary indicator for customers with a partner or dependents (`Has Partner/Dependents` vs. `Solo`).
* `is_auto_pay` — Binary indicator for automatic payment methods vs. manual payments.
* `charge_diff_from_avg` — Difference between a customer's monthly charge and the dataset average.
* `is_high_risk_profile` — Composite flag identifying customers who simultaneously meet high-risk criteria (`Month-to-month` contract, `Fiber optic` internet, and `Electronic check` payment).

---

## Key Findings

1. **Contract Type & Tenure (Lack of Commitment):**
   * **Month-to-month** customers have the highest churn rate, while long-term contracts (1–2 years) drastically reduce attrition.
   * New customers (**0–12 months**) churn at a much higher rate than long-tenure customers.
2. **Payment Method:**
   * Customers paying manually (especially via **Electronic check**) churn significantly more often than those using **automatic payments**.
3. **Internet Service & Monthly Charges:**
   * **Fiber optic** users and customers with higher monthly bills (**$70–$100**) show elevated churn compared to low-cost plans (**$20–$30**).
4. **Add-on Services & Support:**
   * Customers **without** `OnlineSecurity` or `TechSupport` leave at a much higher rate than those who have at least one of these services.
   * Bundling more add-on services generally correlates with stronger customer loyalty.
5. **Family Status & High-Risk Segment:**
   * **Solo** customers churn more often than those with partners or dependents.
   * The engineered **`is_high_risk_profile`** segment shows a substantially higher churn rate than the rest of the customer base, confirming it as a strong predictive signal.

---

## Important Analytical Considerations
* **Correlation vs. Causation:** High churn among `Electronic check` or `Fiber optic` users does not automatically mean those products directly cause churn—they may be linked to pricing, service quality, or customer expectations that need further investigation.
* **Derived Totals (`TotalCharges`):** `TotalCharges` is directly tied to `tenure` and `MonthlyCharges`, so long-tenure customers naturally accumulate much higher totals regardless of their current satisfaction. This multicollinearity should also be considered when training predictive models.

---

## Conclusion & Business Recommendations
Customer churn is strongly driven by **lack of commitment** (month-to-month contracts, short tenure), **manual payments**, and **specific service combinations** (Fiber optic + Electronic check). 

From a business standpoint, the clearest retention priorities are:
1. **Incentivize Annual Contracts:** Offer targeted discounts or perks to new customers (**0–1 yr**) and **high-risk profile** users to encourage switching from month-to-month to annual contracts.
2. **Promote Automatic Payments:** Reduce friction and monthly "decision points" by encouraging customers to switch from manual methods (like Electronic check) to auto-pay.
3. **Bundle Security & Support:** Include or discount `OnlineSecurity` and `TechSupport` in core packages to strengthen customer engagement and loyalty.

---

## Tools Used
* **Python** (Pandas, NumPy)
* **Data Visualization:** Matplotlib, Seaborn

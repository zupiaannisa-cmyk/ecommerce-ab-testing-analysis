# Case Study: E-Commerce Landing Page A/B Test Evaluation
**Tools:** Python (Pandas, NumPy, Statsmodels, Matplotlib)  
**Project Files:** [Python Analysis Notebook](ecommerce_ab_test_analysis.ipynb)

## 1. Executive Summary & Business Recommendation
An e-commerce company ran a 22-day A/B experiment on **~294,000+ user sessions** to evaluate whether a newly designed landing page could outperform the existing page in driving purchases.

* **Core Finding:** The new landing page (`treatment` group) achieved a **11.88% conversion rate**, compared to **12.04%** for the existing page (`control` group). A two-proportion Z-test yielded a **p-value of 0.19** ($p > 0.05$), confirming that the observed difference is **not statistically significant**.
* **Business Decision (No-Go Recommendation):** **Do not launch the new landing page.** Rolling out the redesign would fail to lift revenue while incurring unnecessary engineering deployment and maintenance costs. Resources should instead be redirected toward higher-impact checkout friction experiments.

---

## 2. Visual Evidence & Statistical Results

![A/B Test Conversion Results](ab_test_conversion_results.png)

| Experiment Group | Total Clean Users | Conversions | Conversion Rate (%) | 95% Confidence Interval |
| :--- | :---: | :---: | :---: | :---: |
| **Control (Old Page)** | ~145,274 | ~17,489 | **12.04%** | [11.87%, 12.21%] |
| **Treatment (New Page)** | ~145,310 | ~17,264 | **11.88%** | [11.71%, 12.05%] |

* **Z-Statistic:** `-1.31`
* **P-Value:** `0.190` (Failed to reject the null hypothesis $H_0$)

---

## 3. Data Quality & Methodology
Before conducting hypothesis testing, rigorous data validation was performed to prevent skewed results:

1. **Randomization Integrity Check:** Identified and removed **~3,894 mismatched records** where `treatment` users were inadvertently served the `old_page` (or vice versa) due to routing glitches.
2. **Deduplication:** Filtered out duplicate `user_id` entries to ensure each unique visitor was evaluated once, resulting in **~290,584 clean user records**.
3. **Hypothesis Testing:** Applied a two-tailed, two-proportion Z-test ($\alpha = 0.05$) and computed 95% confidence intervals to quantify uncertainty around conversion estimates.

---

## 4. Next Steps for the Product Team
1. **Audit Experiment Routing Logs:** Investigate the logging mismatch (~1.3% of traffic) with Data Engineering to ensure clean randomization in future tests.
2. **Conduct Qualitative User Research:** Run session recordings or exit surveys on the checkout funnel to identify why users drop off before completing payment, rather than relying solely on landing page UI changes.

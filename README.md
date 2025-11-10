# A-B-testing
This project demonstrates a complete A/B testing workflow for email sign-ups, including pre-test analysis, experiment design, statistical testing (t-test, chi-square), and result interpretation. It shows how to evaluate treatment effectiveness, calculate required sample size, and ensure reliable, unbiased results


# A/B Test Project: Email Sign-Ups

## Project Overview
This project demonstrates a complete A/B testing workflow for evaluating a new email sign-up experience. It includes **pre-test analysis**, **experiment design**, **statistical testing**, and **result interpretation** to ensure reliable conclusions.  

The analysis covers:
- Pre-test traffic and conversion trends  
- Sample size estimation and experiment planning  
- Implementation of A/A tests for validation  
- Statistical testing (t-test, chi-square)  
- Visualization of control vs treatment performance  
- Confidence interval and uplift calculations  

---

## Objective
- Evaluate whether the treatment version improves email sign-up rates.  
- Ensure unbiased and statistically significant results.  
- Demonstrate best practices in A/B testing, from planning to interpretation.  

---

## Pre-Test Analysis

### 1. Traffic Trend Analysis
- **Goal:** Ensure stable baseline traffic before the experiment.  
- **Method:** Daily visitor count visualization.  
- **Result:** Traffic was consistent, with most days close to the average visitor count.  

### 2. Daily Sign-Up Rate Analysis
- **Goal:** Check if baseline user behavior was stable.  
- **Result:** Daily sign-up rates were around 10%, confirming stable pre-test behavior.  

---

## Experiment Design

### Sample Size Estimation
- **Baseline conversion rate:** 10%  
- **Expected lift:** +10% (i.e., 11%)  
- **Significance level (α):** 0.05  
- **Power:** 80%  

| Group | Sample Size |
|-------|-------------|
| Control | 15,000 |
| Treatment | 15,000 |
| Total | 30,000 |

### Experiment Duration Estimation
| Daily Users | Days Required |
|------------|---------------|
| 1,000 | 30 |
| 2,000 | 15 |
| 5,000 | 6 |
| 10,000 | 3 |

> **Recommendation:** A 14-day experiment is the sweet spot balancing speed and statistical reliability.

---

## A/A Test (Sanity Check)
- **Purpose:** Validate the A/B testing platform.  
- **Results:**  
  - Control vs Control: Sign-up rates ~10.15% vs ~9.88%  
  - Chi-Square p-value = 0.448 → No significant difference  
- **Conclusion:** Randomization is working; platform is reliable.  

---

## A/B Test Results (Feb 01 – Feb 14, 2022)

| Group | Sample Size | Sign-Ups | Sign-Up Rate |
|-------|-------------|-----------|--------------|
| Control | 14,942 | 1,428 | 9.56% |
| Treatment | 15,139 | 1,632 | 10.78% |

### Statistical Tests
1. **Chi-Square Test:**  
   - χ² = 12.312, p-value = 0.000 → Statistically significant difference  

2. **Two-Sample T-Test for Proportions:**  
   - t-statistic = 3.509, p-value = 0.000 → Significant uplift  

### Confidence Interval
- **95% CI for absolute difference:** (0.54%, 1.91%)  
- **Relative Lift:** 5.65% – 19.95%  

**Conclusion:** The treatment version significantly outperforms the control, both statistically and practically.

---

## Key Insights
- Pre-test trends confirmed stable traffic and user behavior.  
- A/A test validated the testing platform and randomization.  
- Treatment consistently achieved higher conversion rates.  
- Statistical analysis confirms the uplift is real, not due to chance.  

---

## Tools & Techniques
- Python & Jupyter Notebook  
- Data visualization: Matplotlib / Seaborn  
- Statistical analysis: SciPy, Chi-Square Test, Two-Sample T-Test  
- Sample size & power analysis for A/B testing  

---

## Next Steps
- Roll out the treatment version based on statistically significant uplift.  
- Monitor post-rollout metrics to ensure sustained improvement.  
- Extend the methodology to other features or experiments.  

---

## Author
**Nitesh Kumar** – Data Analysis & A/B Testing  


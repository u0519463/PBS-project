# PBS Utah | Predicting Future Major Donors

**Individual Data Science Portfolio Project | IS 6813 Capstone**  
**Tools:** R, R Markdown, data.table, ggplot2, XGBoost, ranger, rpart, logistic regression  
**Project sponsor:** PBS Utah

## Project at a Glance

**Can historical giving behavior help PBS Utah identify its next major donors before they reach major-gift status?**

PBS Utah faces an estimated **$2 million annual budget gap**, making donor cultivation and effective use of fundraising staff time especially important. I developed an individual predictive analytics workflow to identify existing donors most likely to reach **$1,200 or more in credited giving in the next fiscal year**. The result is a ranked prospecting approach designed to support—not replace—the judgment of PBS Utah's Major Gifts officers.

This project demonstrates how I translate a fundraising question into a measurable prediction problem, prepare complex transactional data, compare models against an operationally realistic baseline, and turn technical results into decisions a sponsor can evaluate.

## Business Problem and Value

Major Gifts officers have limited time and must choose which donors to contact. Major donors represent approximately **1% of the donor file but 19% of revenue**, making effective prospect prioritization valuable.

My analysis addresses three practical questions:

1. Which existing donors are most likely to cross the **$1,200 annual credited-giving threshold** next year?
2. Does machine learning identify promising prospects more effectively than simply ranking donors by last year's giving?
3. How can the fundraising team use a ranked list responsibly, given rare events and uncertainty?

**Potential business value:** Prioritize outreach, surface promising people outside existing officer portfolios, and test whether data-informed cultivation generates additional major gifts. The analysis estimates ranking usefulness; it does **not** claim proven incremental fundraising revenue.

## My Individual Contributions

- **Problem framing:** Defined a prospect as a prior donor who had not reached $1,200 in the current fiscal year, and defined the outcome as reaching $1,200 or more the following year.
- **Data preparation:** Integrated current and legacy payments with soft credits and donor history. Constructed fiscal-year records at the individual-donor level.
- **Feature engineering:** Developed historical giving, recency, consistency, recurring-payment, donor-advised-fund (DAF), campaign, engagement, and household-related predictors.
- **Leakage prevention:** Used information available at the prediction date rather than fields that reflect subsequent activity.
- **Model development:** Compared logistic regression, decision trees, random forests, XGBoost, and a rank-based ensemble.
- **Evaluation:** Used forward-in-time validation and an untouched FY2026 holdout, reporting precision-recall AUC, ROC-AUC, and top-100/500/1,000 donor capture.
- **Business interpretation:** Assessed operational list sizes, first-time versus returning major donors, expansion beyond officer portfolios, and uncertainties affecting real-world use.

## Key Findings

### 1. Soft credits are essential to identifying major donors

Many major donors give through donor-advised funds, IRA-related channels, or other arrangements recorded as **soft credits**. When determining whether someone reached $1,200 in annual *credited* giving, relying on direct payments alone would miss most major-donor years in the project data.

**Business implication:** PBS Utah should include properly attributed soft credits when defining major-donor outcomes and creating prospecting features, while avoiding double-counting revenue.

### 2. Giving history is more informative than broad demographic or engagement signals

The most useful signals were the amount, timing, and consistency of prior credited giving, including soft-credit and DAF history. Campaign and Passport engagement information contributed relatively little after giving history was considered.

**Business implication:** Build a strong, reliable giving-history foundation before adding more complex engagement variables.

### 3. XGBoost led cross-validation, but the simple baseline was competitive

XGBoost performed best in cross-validation. On the FY2026 holdout, the selected model offered **modest improvement** over a simple ranking based on the prior year's giving, particularly among the first several hundred contacts. By approximately 1,000 prospects, the approaches performed similarly.

**Business implication:** Model complexity is worthwhile only if it improves the decisions an officer can actually make. Prior-year giving remains a useful, low-cost benchmark and possible fallback.

### 4. Prioritization is more useful than a generic accuracy score

Only roughly **one in 2,000** candidate prospect-years became major donors in the following year. In that setting, overall classification accuracy is misleading. I evaluated **PR-AUC and donor capture in top-ranked lists**, which align better with the limited capacity of a Major Gifts team.

**Business implication:** Evaluate models at practical outreach capacities—such as lists of 125, 500, or 1,000 people—instead of relying on abstract model metrics alone.

## Methodology

| Stage | Individual work |
| --- | --- |
| Business understanding | Defined major-donor prospecting as a next-fiscal-year ranking problem |
| Data preparation | Reconciled transactions and soft credits; created donor-year records |
| Feature engineering | Built giving, recency, tenure, DAF, campaign, and household features |
| Baselines | Random selection, last year's giving, and highest giving in the last three years |
| Modeling | Logistic regression, decision tree, random forest, XGBoost, and ensemble |
| Validation | Rolling forward-in-time cross-validation; final FY2026 holdout |
| Evaluation | PR-AUC, ROC-AUC, top-k capture, segment comparisons, and bootstrap uncertainty |
| Business application | Ranked prospect lists and recommendations for controlled outreach testing |

## Interview Discussion: Decisions and Tradeoffs

**Why use a time-based split rather than a random train/test split?**  
The purpose is to predict a *future* fiscal year. Training on later periods could give an unrealistically optimistic result. Rolling validation and a final held-out year better resemble actual deployment.

**Why not optimize accuracy?**  
Future major donors are extremely rare. A model predicting that nobody becomes a major donor could achieve high accuracy while being useless. PR-AUC and capture among the top prospects measure a more meaningful outcome.

**Why compare against last year's giving?**  
Fundraising officers already have access to historical giving. A sophisticated model should demonstrate enough improvement over this inexpensive rule to justify ongoing use.

**How was donor-credit attribution handled?**  
I distinguished payments from soft credits and included both in the *credited giving* target while recognizing that soft credits should not be treated as additional revenue.

**What would I do before production deployment?**  
Confirm the sponsor's exact fiscal-year and household definitions, audit source-data availability and permissions, compare prospect lists with officer knowledge, and run a controlled cultivation experiment to measure incremental gifts.

## Limitations and Next Steps

- The individual modeling notebook documents the use of **synthetic data**; results should not be presented as verified outcomes on live donor records.
- The model scores **previous donors**, not the full universe of people who have never donated.
- There are fewer than 100 newly qualifying major donors per year, making performance estimates uncertain.
- There were insufficient events to build a reliable separate model for donors giving **$5,000 or more**.
- Predictive ranking does not demonstrate that contacting a particular donor *causes* additional giving.
- Next steps include validating sponsor definitions, testing household-level outcomes, comparing with other team approaches, and conducting a controlled outreach evaluation.

## Portfolio Notebook

**Individual modeling notebook:** `PBS_Utah_Major_Donor_Model_Updated.Rmd` — *PBS Utah: Predicting Future Major Donors*.

The notebook includes the project framing, documented data preparation, model code, charts, validation results, limitations, and recommendations.

This is an **individual portfolio** of my analytical work on the PBS Utah project. The separate collaborative sponsor deliverables are available in the [PBS Utah Group Project repository](https://github.com/u0519463/Group-PBS-Project).

## Reproducibility and Data Privacy

The notebook is written in **R Markdown** and uses R packages including `data.table`, `lubridate`, `ggplot2`, `rpart`, `ranger`, and `xgboost`. It expects authorized input files to be supplied separately, typically in a local `data/` directory.

**Project datasets, donor-level exports, generated prospect lists, and confidential information are deliberately excluded from this GitHub portfolio.** Access to underlying data requires separate authorization from the sponsor. The notebooks may not run end-to-end without those inputs.

---

**Project focus:** Responsible predictive modeling, practical benchmark comparisons, transparent limitations, and actionable fundraising decision support.

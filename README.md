# Peloton Subscription Churn Analysis

An evidence-based investigation of why subscribers of a fitness app cancel, and what the membership team should do about it.

**Observation window:** July 2024 to December 2025
**Data:** 4,200 customers and 30,525 unique customer-month usage records
**Tools:** Python, pandas, NumPy, Matplotlib, SciPy, statsmodels, lifelines

---

## 1. Business problem

Peloton's app offers on-demand workouts and live classes on monthly and annual plans. Cancellations have been climbing, and leadership wants to know why members are leaving and what to do about it before next year's budget is set.

This project answers three questions:

1. How does churn change over calendar time and subscription tenure?
2. Which customer attributes, behaviours and acquisition channels are linked to cancellation?
3. Do the reasons customers give for cancelling match what their behaviour shows?

The output is a short, evidence-backed recommendation with specific actions and a plan to measure whether they work.

---

## 2. Repository contents

| File | Description |
|---|---|
| `Churn_analysis_Peleton_annotated.ipynb` | Full analysis notebook: cleaning, churn definitions, segmentation, engagement analysis, cancellation reasons, statistical validation, regression and survival analysis. Each phase ends with a written summary. |
| `Peloton_Churn_Stakeholder_Deck.pptx` | Seven-slide stakeholder deck with charts, built from the notebook findings. |
| `data/subscriptions.csv` | One row per customer (4,200 rows, 11 columns). |
| `data/usage.csv` | One row per customer per month (30,685 raw rows, 6 columns). |
| `README.md` | This file. |

The notebook loads data with relative paths, so place the two CSV files in a `data/` folder next to the notebook.

---

## 3. What I did

### 3.1 Data cleaning

I checked for repeated records, inconsistent labels and missing values before any analysis.

| Issue | Finding | How I handled it |
|---|---|---|
| Duplicate usage records | 160 exact duplicate rows in `usage.csv` | Removed them (30,685 to 30,525 rows). Each customer-month now appears once. |
| Inconsistent labels | Plan tier appeared in six spellings (`Basic` and `basic`, and so on) | Standardised to lower case: `basic`, `plus`, `premium`. |
| Missing cancellation date | Blank for 2,432 active customers | Kept as null. A blank date is meaningful for active subscribers. |
| Missing cancellation reason | 382 cancelled customers (21.61% of cancellations) skipped the reason | Kept as "Not specified" and left in the denominator rather than dropped. |
| Missing activity minutes | 503 usage rows have no `minutes_active`; 448 of them record at least one workout | Left as null. Filling with zero would create false inactivity. I used completed workouts as the primary engagement measure instead. |
| Date logic | Checked for cancellations before signup and any dates after 2025-12-31 | None found. Assertions in the notebook enforce this. |

No customers were dropped, so every later denominator ties back to 4,200 customers and 1,768 cancellations.

### 3.2 Churn and tenure definitions

- **Churned:** `churned == 'yes'` with a cancellation date on or before 2025-12-31.
- **Observed tenure:** days from signup to cancellation, or to 2025-12-31 for active customers. Active customers are right-censored, meaning they are still subscribed and their tenure will keep growing.
- **Monthly churn rate:** cancellations in a calendar month divided by customers subscribed for any part of that month.
- **First 90-day churn:** cancellation within days 0 to 89 of signup, restricted to customers who signed up at least 90 days before the end of the data. This keeps recent signups from making churn look artificially low.
- **Subsequent 90-day churn:** cancellation in the 90 days after the signup month, for customers still active at the end of that month and with a full 90-day follow-up window.

### 3.3 How I accounted for tenure

Recent signups have had less time to cancel, so raw churn percentages across groups would be misleading. I handled this in four ways:

1. **Fixed observation windows with eligibility cutoffs.** Early churn comparisons only include customers with a complete 90-day follow-up, so every customer has the same opportunity to cancel.
2. **Same-tenure comparisons.** Churn is measured in 30-day intervals of subscription age, with a life-table adjustment for censored customers, so annual and monthly plans are compared at the same tenure stage.
3. **Stratification by plan type.** Channel, device and engagement effects are checked separately within monthly and annual plans, because plan type is the largest confounder.
4. **Survival analysis.** Kaplan-Meier curves, a log-rank test and person-time incidence rates use every customer's exact observed time at risk and treat active customers as censored.

### 3.4 Exploration and combining usage with subscriptions

- Churn by plan type, plan tier, acquisition channel, device and age group, all on the same first 90-day basis.
- Usage joined to subscriptions at the customer-month level (30,525 merged records), then reduced to one signup-month row per customer (4,200 rows).
- Signup-month workouts grouped into No activity, Low (1 to 2), Medium (3 to 5) and High (6 or more), and compared with churn in the following 90 days. The measurement month and the outcome window do not overlap.
- Support contact and class bookings examined overall and within workout-engagement groups, to see whether they add anything beyond general activity.

### 3.5 Cancellation reasons

Self-reported reasons were compared with actual behaviour (signup-month workouts), and broken down by plan type, acquisition channel and tenure stage. Missing reasons were kept in the denominator throughout.

### 3.6 Statistical validation

- Two-proportion z-tests and a chi-square test of independence, with Holm adjustment across the three primary p-values.
- Wilson confidence intervals for rates and Newcombe intervals for differences in proportions.
- A logistic regression (binomial GLM with HC3 robust standard errors) adjusting for engagement, plan type, channel, age group, device, support tickets and class bookings.
- Kaplan-Meier curves, a log-rank test and days 300 to 359 person-time incidence rates to validate the annual-plan finding.

---

## 4. Key findings

### Overall pattern

Mean monthly churn is 5.36%, ranging from 3.90% (August 2024) to 7.03% (November 2025). By subscription age, about 42.5% of all 1,768 cancellations happen in the first 90 days and another 20.2% in days 300 to 359. Together those two windows hold about 63% of cancellations.

### The top 3 factors associated with churn

| Factor | Evidence | Holds after accounting for tenure and plan? |
|---|---|---|
| **Low early engagement** | Subsequent 90-day churn is 30.91% for customers with no signup-month workouts versus 8.87% for those with six or more. | Yes. The step-down appears in both plans (monthly 47.40% to 13.58%, annual 5.60% to 0.58%) and survives regression adjustment (odds ratio 5.02 for no activity vs. High, 95% CI 3.45 to 7.32). |
| **Promotional acquisition** | First 90-day churn is 28.36% for Promo Offer versus 10.02% for Referral. | Yes. Among monthly subscribers the gap is 43.90% vs. 15.17%, plan mix is similar across channels (about 62 to 65% monthly), and the Promo odds ratio is 2.78 versus Organic (95% CI 2.18 to 3.55). |
| **Annual plan lifecycle** | At days 330 to 359, 42.54% of at-risk annual subscribers cancelled versus 4.31% of monthly subscribers. | Yes. Kaplan-Meier curves show annual survival holding above about 0.9 until day 300, then falling steeply. Person-time rates are 427.70 vs. 69.25 cancellations per 100 person-years (about 6.2 times higher). 75.4% of all annual cancellations fall in this window. |

### Statistical validation

| Comparison | Result |
|---|---|
| No activity vs. High engagement | Difference of 22.04 percentage points (95% CI 16.82 to 27.58); z = 9.70 |
| Acquisition channel vs. early churn | Chi-square = 94.22 on 4 df; Cramer's V = 0.155 |
| Promo vs. Referral | Difference of 18.34 percentage points (95% CI 14.12 to 22.24) |
| Annual vs. monthly early churn | 2.52% vs. 26.94%; difference of -24.42 percentage points (95% CI -26.33 to -22.47) |
| Annual vs. monthly survival | Log-rank statistic = 320.29 |

All three primary tests remain significant after Holm adjustment.

### Factors that matter less

- **Plan tier:** early churn ranges only from 17.66% (Basic) to 19.67% (Premium).
- **Age group:** four of five groups fall within a 2-point band; none is significant in the regression.
- **Device:** Web users churn less than Android users (13.74% vs. 19.86%), a modest signal that persists in the regression.
- **Class bookings:** the association shrinks to under 2 points once workout level is held constant, so bookings mostly track general activity.
- **Support contact:** associated with lower churn in monthly plans but not a clean signal, and no difference in annual plans.

### Data versus customer-stated reasons

- "Not using enough" is the top reason (32.24% of all cancellations, 41.13% of those who gave a reason). The data agrees: these customers averaged 2.39 signup-month workouts versus 3.74 for those citing price.
- Price is a Promo Offer issue: 28.42% of Promo cancellations cite price versus 12.22% for Organic. Annual cancellations do not cite price more than monthly ones (16.75% vs. 18.65%), and price is not cited more near the anniversary (16.34% vs. 18.00%).
- Technical issues are cited more by annual cancellers (13.30% vs. 7.56%) and near days 300 to 359 (15.36% vs. 7.00%), but the counts are small.
- No stated reason explains the annual anniversary spike. This is the main open question.

---

## 5. Recommendation

**Decision:** run two near-term retention experiments and one targeted investigation of annual-plan cancellations.

**Priority 1: Improve onboarding for low-engagement subscribers.**
Customers with no signup-month workouts churn at 30.91% over the next 90 days, and 41% of new customers complete two workouts or fewer in their first month. Test personalised first-week workout plans, a simple first-class prompt, and reminders for users who have completed fewer than three workouts.
- Primary KPI: subsequent 90-day churn on comparable eligible cohorts.
- Leading KPI: share of new members completing at least three workouts during onboarding.
- Guardrail: notification opt-outs and complaints.

**Priority 2: Retain monthly Promo Offer customers.**
Their first 90-day churn is 43.90% versus 15.17% for Referral monthly customers, and 28.42% of Promo cancellations cite price. Test clearer post-promotion pricing communication and an onboarding path tailored to promotion-acquired members.
- Primary KPI: first 90-day churn for new monthly Promo subscribers.
- Guardrails: revenue per acquired subscriber and conversion to paid plans.

**Priority 3: Investigate annual cancellations before the first anniversary.**
Annual cancellations spike at days 300 to 359. Review renewal journeys and collect structured cancellation feedback, then test value summaries and timely renewal communications.
- Primary KPI: cancellations around the first anniversary among age-matched annual cohorts.
- Supporting KPI: annual renewal rate, once real renewal records are available.

**How to measure success:** randomise eligible members into treatment and control groups, use the same time horizons and plan-type strata as in this analysis, pre-specify success and guardrail metrics, and judge retention and revenue together rather than optimising activity alone.

---

## 6. Limitations

- **Observational data.** Every finding is an association, not proof of cause. Only randomised tests can show whether an intervention works.
- **Signup-month exposure is unequal.** Engagement is measured per calendar month, so customers who join late in a month have less time to work out.
- **No renewal data.** A cancellation date is not necessarily a failed renewal, so the cause of the annual anniversary spike cannot be established.
- **Missing reasons.** 21.61% of cancellations have no stated reason, and reasons are self-reported.
- **Survivor effect.** The engagement analysis excludes 151 customers (3.6%) who cancelled within their signup month.
- **Approximate interval rates.** The 30-day interval estimates use a life-table approximation, which is why the Kaplan-Meier and person-time checks were added.
- **No interaction terms** in the regression, so engagement is assumed to have the same odds ratio in both plan types.
- **Late-2025 churn** is measured on an ageing base because there are no signups after October 2025.

---

## 7. How to run

1. Clone the repository and place `subscriptions.csv` and `usage.csv` in a `data/` folder.
2. Install the dependencies:

```bash
pip install pandas numpy matplotlib scipy statsmodels lifelines jupyter
```

3. Open `Churn_analysis_Peleton_annotated.ipynb` in Jupyter and run all cells from top to bottom. The notebook includes assertions that check row counts and key totals (4,200 customers, 1,768 cancellations, 30,525 usage rows), so any mismatch will stop the run.

---

## 8. Stakeholder deck

`Peloton_Churn_Stakeholder_Deck.pptx` summarises the findings in seven slides: title, executive summary, churn timing, engagement, acquisition channel, annual anniversary, and recommendations. Charts are native PowerPoint charts and can be edited directly.

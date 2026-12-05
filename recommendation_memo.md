# Customer Segmentation & Recommendation Memo

## Purpose
This analysis groups customers using observable account and behavior fields and creates a transparent, rule-based churn-risk score. It is a prioritization aid, not a predictive machine-learning model.

## Dataset overview
- Records: 15
- Fields: 11
- Customers marked as churned in the supplied sample: 7 (46.7%)
- Important limitation: this is a small sample (15 records), so findings should be treated as illustrative and not generalized to the full customer base.

## Segmentation approach
Each customer is assigned a score from 0 to 100 using these rules:
- Tenure of 6 months or less: +30 points; 7–12 months: +15 points.
- Month-to-month contract: +25 points.
- 4 or more support tickets: +25 points; 2–3 tickets: +10 points.
- Monthly charges of 100 or more: +10 points.
- The score is capped at 100.

Risk bands:
- Low: 0–29
- Medium: 30–59
- High: 60–100

The score uses tenure, contract type, support-ticket count, and monthly charges. It does not use the Churn label, customer ID, gender, age, payment method, or total charges to calculate risk. The existing Churn label is used only to describe whether a customer is already marked as churned in the source data.

## Risk distribution
- High risk: 5
- Medium risk: 2
- Low risk: 8

## Customer segment counts
- Loyal / stable: 5
- High-risk / already churned: 5
- Low-risk / developing: 3
- Needs attention: 2

## Recommendations
1. **High-risk active customers:** prioritize a personal retention contact; review unresolved support issues; explain suitable contract options without pressuring the customer.
2. **Needs-attention customers:** follow up on support interactions, check service satisfaction, and share relevant help resources.
3. **Loyal / stable customers:** focus on service consistency and relevant loyalty recognition; avoid unnecessary discounting.
4. **Low-risk / developing customers:** provide onboarding tips and self-service guidance to help them get value from the service.
5. **Already churned customers:** analyze their recorded reasons where available and consider a respectful feedback or win-back process.

## Validation and edge-case checks
- Risk scores are bounded between 0 and 100.
- Every row receives exactly one risk level and one customer segment.
- Missing or unexpected values should be checked before applying the rules to a larger dataset.
- A customer with zero tickets, long tenure, and a long-term contract receives no points from those rules.
- A customer can have a high score even if the source label says `No`; the score is a rule-based warning, not a claim that churn has occurred.

## Limitations
- Only 15 rows are present in this supplied sample.
- Thresholds are illustrative business rules, not statistically optimized.
- The score is not calibrated as a probability and should not be described as “90% likely to churn.”
- Validate the thresholds with a larger, representative dataset and business stakeholders before operational use.

## Files
- `analysis.ipynb`: reproducible analysis notebook.
- `customer_segments.csv`: segment table for review.
- `scored_customer_data.csv`: supplied records with risk score and segment fields.
- `README.md`: setup and run instructions.

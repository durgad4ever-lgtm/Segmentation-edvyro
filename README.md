# Customer Segmentation and Recommendation Model

This project completes an introductory, explainable customer-segmentation task using the supplied customer churn sample CSV.

## Files
- `analysis.ipynb` — notebook with data checks, segmentation, risk scoring, validation, and summary.
- `customer_segments.csv` — compact segment table.
- `scored_customer_data.csv` — full sample with calculated score and labels.
- `recommendation_memo.md` — business interpretation and recommendations.
- `customer_churn_sample.csv` — original supplied dataset.

## Run
Open `analysis.ipynb` in Google Colab or Jupyter Notebook. The notebook reads `customer_churn_sample.csv` from the same folder.

Required packages: `pandas`, `matplotlib`.

## Risk score rules
- Tenure <= 6 months: +30; tenure 7–12 months: +15.
- Month-to-month contract: +25.
- Support tickets >= 4: +25; 2–3 tickets: +10.
- Monthly charges >= 100: +10.
- Score is capped at 100.

Risk bands: Low 0–29, Medium 30–59, High 60–100.

This is a transparent prioritization heuristic, not a machine-learning prediction or calibrated churn probability. The supplied dataset contains only 15 records, so conclusions are illustrative.

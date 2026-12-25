# Credit Card Default Prediction

**Question:** Which customers are likely to default next month?

**Data:** UCI Default of Credit Card Clients (30,000 customers, Taiwan, 2005).
Default rate: 22.12%.

**Tools:** Python (pandas, matplotlib, statsmodels, scikit-learn)

## Key findings
- Default rate jumps from 34% (1 month late) to 69% (2 months late).
- Low-limit customers default more (an association, not proof of cause).
- A 0.25 cutoff catches 49% of defaulters, against 32% at 0.5.
- Adding more payment history barely improved results.

## Recommendation
Contact customers at the first missed month.

## For Indian lenders
Early follow-up could help in unsecured lending. The model would need
to be rebuilt and tested on Indian data.

## Limitations
Old, non-Indian data; about half of defaulters are still missed.

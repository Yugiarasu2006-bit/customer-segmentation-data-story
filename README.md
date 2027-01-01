# Customer Segmentation: RFM Data Story

## The story: three different paths to the next purchase

We analyzed **2,400 customers** and **29,045 transaction lines** from a synthetic 2025 online store dataset supplied for this task. To avoid counting refunds as purchases, return invoices (invoice numbers beginning with `R` or negative quantities) were excluded from recency and frequency. Monetary value is positive sales less the absolute value of returns. We used **1 January 2026** as the snapshot date, log-transformed the RFM features, standardized them, and clustered customers with K-means.

We chose **k = 3** after comparing k=2 through k=8: three clusters have the highest silhouette score (**0.418**) and the inertia curve's main elbow is around three. The model was fit on the three scaled RFM features; the PCA chart is only a two-dimensional view of those clusters. Segment numbers are assigned consistently by ordering clusters from highest to lowest average net monetary value.

| Segment | Customers | Avg. recency (days) | Avg. invoices | Avg. net spend |
|---|---:|---:|---:|---:|
| **1 — Loyal high-value repeat buyers** | 1,021 (42.5%) | 75 | 10.1 | ₹29,764 |
| **2 — Lapsed occasional shoppers** | 999 (41.6%) | 223 | 3.6 | ₹6,357 |
| **3 — Recent low-spend starters** | 380 (15.8%) | 27 | 1.6 | ₹2,849 |

### Three actions to test

1. **Segment 1 — Protect loyalty without discounting everyone.** Offer early access, a replenishment reminder, or a relevant cross-category bundle to these frequent, high-value buyers. Track repeat purchase rate and contribution margin against a holdout group.
2. **Segment 2 — Run a measured win-back.** Send a personalized reminder featuring a previously purchased category, with a limited free-shipping incentive only for customers who do not respond to the first message. Compare reactivation and net revenue with a no-contact holdout.
3. **Segment 3 — Turn a first purchase into a habit.** Within 30 days of their recent order, send a helpful follow-up and a complementary-product recommendation. Test a modest second-order incentive against a content-only message; measure second purchase within 60 days.

### Limitations

This is a **synthetic, one-year** dataset, not evidence about real customers. RFM ignores profit margin, product mix, seasonality, household context, and marketing consent. K-means imposes roughly spherical groups on log-scaled numerical features; a good silhouette is not proof that these segments are commercially distinct. Segment means can be pulled upward by a few large spenders. Treat the actions as hypotheses, validate them with randomized tests, and refresh the segments as new transactions arrive.

## Reproduce the analysis

The notebook loads the included CSVs from `data/`, builds RFM, compares the elbow and silhouette measures for k=2–8, profiles the selected segments, and plots them using PCA.

```bash
python -m pip install -r requirements.txt
jupyter notebook customer_segmentation.ipynb
```

### Data

`data/online_store_transactions.csv` and `data/customers_profile.csv` are the synthetic practice files supplied with the VirtualWorks Data Science internship task. They describe no real person or listing and were provided for portfolio use. The transaction file has 29,045 invoice lines; the profile file has 2,400 customer records.

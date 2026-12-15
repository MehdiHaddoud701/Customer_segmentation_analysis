# Customer Segmentation for Churn Analysis

Segmentation of 10,000 bank customers with K-Prototypes (mixed numeric and categorical data) to find where churn concentrates and which customer groups deserve which action.

## Results

| Segment | Profile | Customers | Churn % (95% CI) | Share of all churners |
|---|---|---|---|---|
| 0 | High salary (~151k), 2.1 products | 21.4% | 13.0 (11.6-14.5) | 13.6% |
| 1 | Longest tenure (6.4), balance ~140k, 1.1 products, 41.7% active | 22.2% | 23.1 (21.4-24.9) | 25.2% |
| 2 | Newer (tenure 3.6), balance ~101k, 1.1 products | 23.0% | 21.7 (20.1-23.5) | 24.5% |
| 3 | Low salary (~50k), 2.1 products | 21.4% | 10.6 (9.4-12.0) | 11.1% |
| 4 | Older (~59), 68.7% active, 1.4 products | 12.1% | **43.0 (40.3-45.9)** | **25.5%** |

Overall churn: 20.4% (2,037 of 10,000).

![Churn rate by segment](images/churn_by_segment.png)

**Key findings**

1. **Segment 4** (older customers) churns at 43.0% against 20.4% overall. It is 12% of customers but 25.5% of churners.
2. Inside segment 4, churn sits mostly with **inactive customers**: 83.3% (378 customers) vs 24.7% for active ones (830). They account for about 61% of the segment's churners.
3. **Segments 1 and 2** (single-product) churn at near-average rates that cannot be told apart, but together hold about half of all churners.
4. **Segments 0 and 3** (about 2.1 products) have the lowest churn. About 60% of their balances are imputed, and imputed-balance customers churn less (13.8% vs 24.1%), so part of this effect may come from that flag.
5. Segments differ on salary, tenure, balance, products and activity. Geography does not separate them.

### Illustrative impact scenarios

Assumptions, not measured results. They show how the segments translate into volumes; a real estimate needs a controlled test with a holdout group.

| Scenario | Customers targeted | Assumed churn reduction | Churners avoided | Overall churn |
|---|---|---|---|---|
| Personal outreach to inactive customers in segment 4 | 378 | 10 pts | ~38 | 20.4% to 20.0% |
| Cross-sell / activity campaign for segments 1 and 2 | 4,515 | 3 pts | ~135 | 20.4% to 19.0% |

## Method

1. **Prepare** (`01_data_prep.ipynb`): validated three-way merge (one-to-one, many-to-one), checks for duplicates and nulls.
2. **Imputed balances:** 36.2% of customers share one `Balance` value equal to the column mean. They are flagged with `BalanceImputed` and kept, because their churn differs from the rest (chi-square p < 0.001, Cramér's V = 0.12) and dropping them would bias the churn comparison.
3. **Cluster** (`02_segmentation.ipynb`): numeric features standardised, categoricals matched by value (K-Prototypes). `Churned` is excluded from the features and used only to describe the segments, so the analysis is not circular.
4. **Choose k:** the cost curve has no clear elbow (5-9% gain per extra cluster). Seed stability (ARI over 5 seeds): 0.40, 0.48, 0.61 for k = 4, 5, 6. k = 5 was kept because k = 6 mostly splits one k = 5 segment; the trade-off is documented.
5. **Alternative check:** Gower distance + DBSCAN on a 2,000-customer sample, with `eps` taken from the k-distance curve and compared with the K-Prototypes segments (ARI). Results table in notebook 02, section 7. K-Prototypes was kept: one fit on all 10,000 customers, every customer assigned to a segment.
6. **Profile and test:** segment profiles, churn per segment with 95% Wilson intervals, activity breakdown, scenario analysis.

## Data

Three files, joined on `CustomerId` and `LocationId` (not included in the repo, they contain customer names).

| Column | Description |
|---|---|
| `Gender`, `Age`, `Salary`, `Tenure` (0-10), `Balance`, `NumProducts`, `HasCreditCard` | Customer attributes, as provided |
| `IsActive` | Active-account flag, as provided |
| `Geography` | Country (6 values) |
| `Churned` | Target (0/1). Not used for clustering |
| `BalanceImputed` | Derived flag: balance equals the repeated column-mean value |

## Repository

```
01_data_prep.ipynb       load, validate, flag imputed balances
02_segmentation.ipynb    k selection, segments, churn analysis, DBSCAN check, scenarios
images/                  churn_by_segment.png (created by notebook 02)
data/                    git-ignored: raw/ and generated files
requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
```

Put `account.csv`, `location.csv` and `raw_data.xlsx` in `data/raw/`, then run `01_data_prep.ipynb` followed by `02_segmentation.ipynb`. The k-selection and stability cells take several minutes. Seeds are fixed (`SEED = 42`); segment numbers are arbitrary labels, so check them against the profile table if library versions differ.

## Limitations

- **`IsActive` timing is unknown.** If it is recorded after a customer leaves, the inactive-churn link in segment 4 is partly an artifact.
- **Imputed balances** are inferred from the data (a repeated value equal to the mean), not confirmed.
- **`Salary` and `Tenure` look flat** (roughly uniform); their influence on the segments was not tested.
- **Moderate stability:** ARI of 0.48 at k = 5 means fuzzy segment boundaries.
- Findings are associations, the suggested actions are hypotheses, and the dataset appears synthetic.
- The Gower + DBSCAN comparison uses a 2,000-customer sample.
- Segments describe customer types; they do not predict which individual will churn.

## Next steps

- Supervised churn model: dummy baseline, logistic regression, gradient boosting; PR-AUC and recall at top-k; test `Segment` as a feature.
- Sensitivity: re-fit without `Salary` / `Balance` and compare with ARI.
- FAMD or UMAP for a 2D view of the segments; Gower + DBSCAN on the full data (memory-heavy).
- A/B test of the segment actions.

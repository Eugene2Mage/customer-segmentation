# Customer Segmentation

Grouping mall customers by income and spending behaviour so marketing can target each group differently.

![Customer segments](customer_segments.png)

## Problem
What types of customers visit the mall, and how should marketing treat each type?

## Data
- **Source:** [Mall Customer Segmentation Data on Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python), a mock dataset made for learning
- **Size:** 200 customers, 5 columns (ID, gender, age, annual income, spending score)
- **Quality:** no missing values
- The data file isn't included in this repository. Download it from the link above and place it in a `data/` folder.

## Why not accuracy?
There is no target column, so there is no "right answer" to score against. This is unsupervised learning, where the model finds groups on its own. I judged the result on three things instead: how well separated the groups are (silhouette score), whether they stay the same when the model is re-run (stability), and whether each group can be described and acted on.

## Approach
1. Checked the data for missing values and explored the variables.
2. Scaled income and spending score so neither dominates the distance calculation.
3. Ran k-means for k = 2 to 8 and compared inertia and silhouette scores.
4. Chose k = 5, where the silhouette score peaked and the drop in inertia flattened.
5. Profiled each group by age, income and spending score.
6. Checked stability by re-running with three other random seeds.

| k | Inertia | Silhouette |
|---|---|---|
| 2 | 269.7 | 0.321 |
| 3 | 157.7 | 0.467 |
| 4 | 108.9 | 0.494 |
| **5** | **65.6** | **0.555** |
| 6 | 55.1 | 0.540 |
| 7 | 44.9 | 0.528 |
| 8 | 37.2 | 0.455 |

## Results

| Group | Customers | Avg age | Avg income (k$) | Avg spending score | Name |
|---|---|---|---|---|---|
| A | 39 | 33 | 87 | 82 | Top customers |
| B | 35 | 41 | 88 | 17 | Cautious high earners |
| C | 22 | 25 | 26 | 79 | Enthusiastic spenders |
| D | 23 | 45 | 26 | 21 | Budget-conscious |
| E | 81 | 43 | 55 | 50 | Average shoppers |

- **Silhouette score:** 0.555 at k = 5, the highest of the values tried.
- **Stability:** re-running with three other random seeds gave an adjusted Rand index of 1.0 each time, meaning the same groups were found every time.
- **Age:** age was not used to build the groups, but it differs between them. The enthusiastic spenders are the youngest (about 25), while the cautious high earners and budget-conscious customers are older (41 and 45).
- **Gender:** the share of women ranged from 46% to 61% across groups. The differences are small, so I didn't read anything into them.

## Insight

The largest group is the average shoppers, about 40% of customers, so even small improvements there reach the most people. The cautious high earners (high income, low spending, average age 41) are the clearest opportunity: they can afford to spend more but don't, so personalised offers or premium services are worth testing first. The top customers should be protected with loyalty rewards, while the budget-conscious group needs low-cost value offers and is unlikely to repay heavy marketing.

| Group | Suggested action to test |
|---|---|
| Top customers | Loyalty rewards and early access to keep them |
| Cautious high earners | Personalised or premium offers to lift spending |
| Enthusiastic spenders | Promotions and bundles, while watching how sustainable their spending is |
| Budget-conscious | Low-cost discounts and value offers |
| Average shoppers | Small upgrades and cross-selling, since this is the biggest group |

## Limitations
- This is a mock dataset of 200 customers, so the groups may not match a real mall's customers. The perfect stability score reflects a small, clean dataset and may not hold on real data.
- There is no ground truth, so the groups are judged on separation, stability and usefulness, not accuracy.
- Only income and spending score were used to build the groups. Age and gender were left out to keep them easy to explain, though age differs between the groups.
- The marketing actions are suggestions to test, not proven results.

## How to run
1. Download the data from the Kaggle link above and place `Mall_Customers.csv` in a `data/` folder.
2. Install the libraries: `pip install pandas scikit-learn matplotlib`
3. Open `notebook.ipynb` and run all cells.

## Tools
Python, pandas, scikit-learn, matplotlib
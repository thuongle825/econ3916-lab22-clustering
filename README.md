# econ3916-lab22-clustering
# Clustering Economies with K-Means

## Objective
I grouped 209 economies by 10 World Bank development indicators with K-Means, and compared the groups with the World Bank's four income groups.

## Methodology
- I loaded a saved copy of the World Development Indicators (downloaded 4 October 2026), dropped the 47 World Bank aggregates, and kept the 209 economies with at least 6 of the 10 indicators.
- I filled each missing value with its column's median and recorded every filled value in an `_imputed` column. The Gini index had the most gaps: 18.2% of its values are the median.
- I standardized the indicators with `StandardScaler` so each has mean 0 and standard deviation 1. Without this, GDP per capita, whose standard deviation is about 2,000 times infant mortality's, would decide the clusters almost alone.
- I fitted K-Means with K=4, `k-means++` starting centroids, one start and seed 42, and checked that each centroid equals its cluster's mean.
- I compared K from 2 to 10 with the elbow (WCSS) and the silhouette score.
- I drew the clusters on the first two principal components.
- I cross-tabulated the clusters against the World Bank's income groups.
- I wrote a prompt asking an AI for a function that chooses K by silhouette, and checked its output against my own numbers.

## Key Findings
- K=4 gave clusters of 53, 11, 51 and 94 countries. The 11-country cluster stood out on unemployment (22.4%) and the Gini index (47.7), not on income.
- The silhouette was highest at K=2 (0.2729), against 0.2065 at K=4. K=4's small lead over K=3 came from the one start with seed 42, not from the data. Even the highest silhouette is far below 1, so the groups overlap a lot.
- The two principal components keep 54.8% of the variance, so the chart leaves out almost half of the spread K-Means used.
- The clusters agree with the income groups at the ends: 50 of the 51 countries in the richest cluster are High income, and 47 of the 53 in the poorest are Low or Lower-Middle income. The 94-country middle cluster mixes 50 Upper-Middle with 27 High-income economies, and 15 of those 27 had at least one value filled with the median, which pulls them toward the middle of the data.
- My prompt worked in 1 round: the AI's function matched all my silhouettes (0% apart) and chose K=2 for K from 2 to 10 and K=4 for K from 3 to 10. When I changed one setting, `n_init='auto'` to `n_init=10`, the choice for K from 3 to 10 moved to 5.

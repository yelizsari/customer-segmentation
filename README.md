# Customer Segmentation: RFM and K-Means

Two ways of grouping the same customers, put side by side: rule based RFM
segments and k-means clustering.

**Data.** Online Retail II (UCI), the 2010-2011 sheet.

**Approach.**
1. **RFM.** Recency, frequency and monetary value per customer, each scored
   1 to 5 with quintiles, then mapped to named segments (champions, loyal,
   at risk, hibernating and so on).
2. **K-means.** The same metrics scaled and clustered, with the elbow method
   used to pick k. Run twice, once with `StandardScaler` and once with
   `MinMaxScaler`, to see how much the scaling choice moves the clusters.
3. Clusters plotted on recency against frequency and compared with the RFM
   segments.

**The point.** RFM is readable and a business team can act on it immediately,
but the cut-offs are arbitrary. K-means finds the groups that are actually in
the data, but they need naming before anyone can use them. Comparing the two
shows where they agree and where the rule based cut-offs split a group the data
does not.

**Run it.** Put `online_retail_II.xlsx` in `data/` and open
`rfm_kmeans_segmentation.ipynb`. Requires pandas, numpy, scikit-learn,
yellowbrick and matplotlib.

# Challenges of Unsupervised Learning
In unsupervised learning there are no labels for the data. Therefore, the goal of unsupervised learning is usually to cluster data into groups that are similar. Unsupervised learning is challenging because there is no ground truth, making it difficult to have metrics to assess clustering results. In addition molecular and protein structures are often modular, made up of substructures or protein domains that can be mixed and matched. In this situation there is no good way to cluster molecules/proteins that may share some components and differ in others. The best clustering may depend on what the label for the data ends up being, but we are usually doing unsupervised learning in cases where we do not know the label.
# Visualizations: PCA vs tSNE vs UMAP
It can be helpful to visualize the data so that we can assess the size and shape of any clusters. However our data is usually multidimensional and not possible to visualize. We previously discussed how PCA can reduce dimensionality to a user determined number of components, with 2 or 3 components we can plot our data for visualization. 
# Clustering methods
## K-Means
## Affinity Propagation
## DBSCAN and HDBSCAN
## BIRCH
## Butina
# Comparing clustering and metrics
# Example Code
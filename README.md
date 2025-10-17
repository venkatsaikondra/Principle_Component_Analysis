steps for Dimentionality reduction using PCA(Principle Component Analysis) for unsupervised learning

1.Standardize the d-dimensional dataset.

2.Construct the covariance matrix.

3.Decompose the covariance matrix into its eigenvectors and eigenvalues.

4.Sort the eigenvalues by decreasing order to rank the corresponding eigenvectors.

5.Select k eigenvectors, which correspond to the k largest eigenvalues, where k is the dimension-
ality of the new feature subspace (𝑘<=d ).

6.Construct a projection matrix, W, from the “top” k eigenvectors.

7.Transform the d-dimensional input dataset, X, using the projection matrix, W, to obtain the
new k-dimensional feature subspace.
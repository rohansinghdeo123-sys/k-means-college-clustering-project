I recently completed a K-means clustering project as part of my machine
learning learning journey.

In this unsupervised learning project, I grouped universities into two
clusters using numerical college features. The dataset included public/private
labels, but I excluded those labels while fitting the clustering model and used
them only afterward to understand the result.

Key steps:
- Explored tuition, undergraduate population, room and board cost, and
  graduation-rate patterns
- Identified and corrected an invalid graduation-rate value
- Fitted a two-cluster K-means model without using the known labels
- Inspected cluster centers and evaluated the resulting groups
- Compared raw-feature and standardized-feature clustering

One of my biggest takeaways was that feature scaling changes the geometry of a
clustering problem. In unsupervised learning, it is important to interpret
clusters in the context of the question being studied rather than treating a
known label as the only definition of success.

GitHub repository:
https://github.com/rohansinghdeo123-sys/k-means-college-clustering-project

#MachineLearning #Python #DataScience #KMeans #Clustering #UnsupervisedLearning

# K-Means Clustering of Universities

This is a course-based practice project completed as part of my Python for Data
Science and Machine Learning learning journey.

The goal is to use K-means clustering to group universities into two clusters.
The known public/private labels are excluded while fitting the model and used
only afterward for learning-focused evaluation.

## Project Workflow

- Load and inspect the college dataset
- Explore tuition, undergraduate population, room and board cost, and
  graduation rate
- Identify and correct an invalid graduation rate for `Cazenovia College`
- Fit K-means using all numerical rows and no private/public labels
- Inspect cluster centers
- Map arbitrary cluster IDs for evaluation only
- Compare raw-feature clustering with an optional standardized-feature run

## Model Evaluation

Primary course-style clustering with raw features:

- Best label-aligned accuracy: 0.779
- Adjusted Rand Index: 0.227
- Silhouette score: 0.560

Optional clustering with standardized features:

- Best label-aligned accuracy: 0.523
- Adjusted Rand Index: -0.012
- Silhouette score: 0.229

The comparison demonstrates that feature scaling changes the geometry used by
K-means. Cluster interpretation should be guided by the project question, not
only by agreement with an existing label.

## Files

- `02-K Means Clustering Project - LinkedIn Ready.ipynb`
- `College_Data`
- `requirements.txt`

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

## Note

This is a learning project based on a course exercise. I am sharing it to
document my progress and demonstrate my understanding of unsupervised learning,
cluster evaluation, data cleaning, and feature scaling.

# Computational Model & Shape Analysis

This folder contains the Jupyter Notebook used to explore computational approaches for identifying shape similarities and differences across historical silhouette portraits from the Smithsonian Open Access collection.

The notebook investigates different methods of representing silhouette outlines numerically, grouping similar shapes, evaluating cluster configurations and visualising representative portraits.

## Notebook

**`03-silhouettes.part4.ipynb`**

The notebook documents the exploratory computational workflow, including coordinate-based clustering, shape feature extraction and hierarchical clustering.

## Methodology

### 1. Dataset Collection and Preparation

The silhouette dataset was obtained from the Hugging Face dataset repository:

[visualizedata/revolutionary_silhouettes](https://huggingface.co/datasets/visualizedata/revolutionary_silhouettes)

- Load the Revolutionary Silhouettes dataset.
- Extract the x and y coordinate features representing each portrait outline.
- Convert the coordinate data into a Pandas DataFrame.
- Remove one row (index 1823) during the later data preparation stage.
- Prepare the coordinate matrix for computational analysis.

The resulting coordinate dataset contains 1,833 silhouettes, each represented by 473 coordinate pairs, producing 946 numerical dimensions per silhouette.

### 2. Coordinate-Based Preprocessing

The coordinate pairs are reshaped into individual silhouette outlines.

The overall mean of the coordinates is calculated and subtracted from the data to centre the shapes around a common coordinate reference.

This provides a consistent basis for comparing the numerical outlines.

This notebook uses overall coordinate centring rather than individual Procrustes alignment.

### 3. K-means Clustering

K-means clustering is applied to group silhouettes according to their coordinate-based shape representations.

The notebook explores different cluster configurations, including:

- Initial clustering with k = 8.
- Additional experiments with k = 4, 6, 8, 10, 12, 14, 16, 18 and 20.
- Calculation of cluster assignments and cluster centres.
- Visual comparison of cluster averages and representative silhouettes.

The notebook also generates visual pages showing representative silhouettes closest to their respective cluster centres.

### 4. Cluster Evaluation

Two evaluation measures are explored:

**Inertia:** Measures the within-cluster sum of squared distances. Lower values indicate more compact clusters.

**Silhouette Score:** Measures how well observations fit within their assigned clusters compared with neighbouring clusters. Higher values indicate better separation.

The notebook records the following silhouette scores for the coordinate-based K-means experiments:

| Number of clusters (k) | Silhouette score |
|---:|---:|
| 4 | 0.198 |
| 6 | 0.201 |
| 8 | 0.135 |
| 10 | 0.127 |
| 12 | 0.143 |
| 14 | 0.122 |
| 16 | 0.109 |
| 18 | 0.106 |
| 20 | 0.082 |

### 5. Hu Moments: Alternative Shape Representation

An alternative approach to representing silhouette shapes is explored using Hu Moments and OpenCV.

- Convert each silhouette outline into a binary image.
- Calculate image moments.
- Extract seven Hu Moment descriptors per silhouette.
- Apply logarithmic transformation to the descriptors.
- Standardise the resulting feature matrix using StandardScaler.
- Apply K-means clustering to the transformed shape features.

For the eight-cluster experiment, the notebook reports a silhouette score of approximately 0.321.

This provides an alternative representation of shape similarity to the original coordinate-based approach.

### 6. Hierarchical Clustering

The notebook also explores Agglomerative Clustering using Ward's linkage method.

- Reconstruct the silhouette coordinate matrix.
- Centre the coordinates using the overall mean.
- Apply hierarchical clustering with eight clusters.
- Calculate cluster sizes and the overall silhouette score.
- Identify representative silhouettes closest to each cluster's average coordinate vector.
- Generate visual pages displaying the representative silhouettes within each cluster.

The recorded eight-cluster experiment produces a silhouette score of approximately 0.162.

## Computational Outputs

The notebook generates:

- K-means cluster assignments.
- Cluster centres and average silhouette representations.
- Visual pages of representative silhouettes.
- Cluster size and shape-dimension summaries.
- Inertia and silhouette score comparisons.
- Hu Moment feature representations.
- Alternative hierarchical clustering results.

## Technologies and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Pillow (PIL)
- Hugging Face Datasets
- Scikit-learn
- OpenCV

## Role in the Overall Project

This notebook documents the exploratory computational work behind the Silhouette Project.

It investigates how historical portrait outlines can be transformed into numerical representations and compared using different clustering and shape-analysis techniques.

The experiments provide a computational foundation for understanding silhouette similarity, evaluating alternative representations and developing the project's broader visual exploration.

**Note:** This notebook documents exploratory experiments and alternative clustering approaches. The final six-cluster analysis, Procrustes alignment, distance classifications and other reported project findings are documented separately in the final project methodology and associated research materials.

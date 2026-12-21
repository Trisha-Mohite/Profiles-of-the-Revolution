# Do All These People Look the Same?
### Exploring Shape, Similarity and Clustering in Revolutionary-Era Silhouettes

**Project 02 | Data Visualization**

## Abstract

This project explores 1,833 historical silhouettes from the Smithsonian Open Access collection to investigate how similar or different their shapes really are.

By transforming silhouette outlines into numerical representations and applying computational methods, the project identifies six shape-based clusters and examines how individual silhouettes compare with their respective cluster averages. The findings are translated into an interactive visual exploration and a memory-matching game, allowing audiences to discover patterns of similarity through both analysis and play.

## Project Goals

- Explore shape variations across 1,833 historical silhouettes.

- Transform silhouette outlines into measurable numerical data.

- Apply unsupervised machine learning algorithms to identify recurring shape patterns.

- Use clustering algorithms to group silhouettes based on shape similarity.

- Measure how individual silhouettes differ from their cluster averages.

- Translate computational findings into accessible visualisations and an interactive experience.

## Live Websites

- **Main and final website:** https://trisha-mohite.github.io/Project-02/
- **Smithsonian presentation version:** https://trisha-mohite.github.io/Project-02/Presentation/

## Project Screenshots

### 1. Project Homepage
![Project Homepage](Screenshots/Image01.png)

### 2. Interactive Memory Game
![Memory Game](Screenshots/Image02.png)

### 3. Data and Methodology
![Data and Methodology](Screenshots/Image03.png)

### 4. Six Silhouette Clusters
![Silhouette Clusters](Screenshots/Image04.png)

### 5. Game Difficulty and Distance
![Game Difficulty](Screenshots/Image05.png)

## Methodology

### 1. Data Collection

The project uses 1,833 silhouettes from the Smithsonian Open Access Revolutionary-era collection.

The silhouettes were prepared for computational analysis by extracting their outline coordinates.

### 2. Shape Representation and Preprocessing

Each silhouette was represented using 473 boundary points, with an x-coordinate and y-coordinate for each point, resulting in 946 numerical dimensions per silhouette.

Procrustes alignment was applied to standardise the outlines by reducing differences in position, orientation and scale, allowing shape similarities to be compared more meaningfully.

3. Machine Learning and K-means Clustering

Unsupervised machine learning was used to identify groups of silhouettes with similar numerical shape representations.

The K-means clustering algorithm was applied to group silhouettes according to their shape characteristics.

Different cluster configurations (k = 5, 6 and 8) were explored. Six clusters (k = 6) were selected for the final analysis.

The resulting grouping was also compared with hierarchical clustering using Ward's method, with approximately 82% agreement in the validation comparison.

### 4. Cluster Analysis

The final analysis identified six shape-based groups

The cluster names are descriptive interpretations of recurring visual patterns, not labels assigned by the clustering algorithm.

### 5. Distance and Similarity Analysis

The distance between each silhouette and its assigned cluster centre was calculated to understand how closely it resembled the average shape of its group.

Mean and standard deviation thresholds (μ ± σ) were used to classify silhouettes into four similarity categories:

- Very Similar
- Similar
- Unusual
- Very Unusual

Approximately 60–70% of silhouettes fall within one standard deviation of their respective cluster centres.

Lorenz curve and Pareto analysis were also used to examine the distribution of distances. A Gini coefficient of approximately 0.15 indicated relatively low concentration, with no pronounced 80/20 dominance.

### 6. Interactive Memory Game

The distance measurements were translated into three difficulty levels:

- **Easy:** The farthest third of silhouettes from their cluster centres.
- **Medium:** The middle third.
- **Hard:** The closest third to their cluster centres.

Players flip cards and match identical silhouette images. The game demonstrates how recognising shapes becomes more challenging as the silhouettes become increasingly similar to their cluster averages.

## Key Findings

- The 1,833 silhouettes can be organised into six recurring shape-based groups.
- Many silhouettes are relatively close to their cluster averages, while others have more distinctive outlines.
- Variations in hair, headwear, facial profiles and proportions contribute to visible differences.
- Computational clustering reveals patterns that may not be immediately apparent when viewing silhouettes individually.
- The interactive game translates these findings into an accessible experience of visual similarity and recognition.

Historical interpretations of these visual features are treated as hypotheses informed by visual inspection and historical context, rather than direct outputs of the clustering algorithm.

## Repository Structure

- **index.html** — Main and final interactive website.
- **data.json** — Data used by the main website.
- **Reference.jpg** — Background/reference image used by the main website.
- **Presentation/** — Smithsonian presentation website and its supporting assets.
- **images/** — Silhouette image collection.
- **Research & Analysis/** — Research charts, visualisations, sketches and analytical outputs.
- **Model/** — Jupyter Notebook and computational model documentation.
- **Screenshots/** — Five screenshots documenting the project.
- **Sketches/** — Original design sketches, if retained separately.
- **.github/workflows/** — GitHub Actions configuration for deployment.

## Tools and Technologies

Python, Jupyter Notebook, NumPy, Pandas, Scikit-learn, SciPy, OpenCV, K-means clustering, machine learning, HTML, CSS, JavaScript and GitHub Pages.

## AI Usage and Acknowledgement

AI tools were used as supplementary assistance during the development of this project.

Their use included:
- Explaining programming concepts, computational methods and notebook outputs.
- Assisting with code troubleshooting and debugging.
- Supporting the organisation and refinement of written documentation and presentation materials.
- Helping clarify the communication of analytical findings and interactive design decisions.

I guided the models with specific written instructions, and for revisions I gave tightly scoped prompts asking them to change only the listed items and to report exactly what they changed. I kept backups, tested the site in the browser, and reviewed outputs against the project data, deciding which suggestions to keep, change or reject. AI did not replace my research, methodological decisions, interpretation of results or evaluation of the final visualisation, and I remain responsible for the project's analysis and outcomes.

AI assistance did not replace my research, methodological decisions, interpretation of results or evaluation of the final visualisation. Computational outputs and written content were reviewed against the project data and analysis.



## Credits

**Historical image collection:** Smithsonian Open Access, Revolutionary-era silhouettes.

**Project:** Project 02 — Data Visualization.

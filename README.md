**Air Quality Clustering with K-Means**
This project is analyzing a dataset using unsupervized machine learning to identify pollution patterns in hourly air quality sensor data from an Italian city. 

**Motivation**
Analyzing this dataset will help researchers to figure out when air pollution is the riskiest. It can help them identify the air pollution patterns and determine solutions to help eliminate air pollution. 

**Dataset Information**
This dataset comes from the UCI Machine Learning Repository and was collected by De Vito et al. between March 2004 and February 2005. The data was collected in a polluted area of an Italian city.

**What I Analyzed**
- CO sensor vs. CO reference: showed a strong linear relationship, confirming the cheap sensor tracks real pollution levels reliably
- Temperature vs. NO2: revealed that NO2 concentrations are higher at lower temperatures, suggesting colder months have worse air quality
- CO distribution: right-skewed — most hours have low CO, with occasional spikes
- Temperature distribution: unimodal but asymmetric, spanning 0–40°C, hinting at seasonal structure the clustering might uncover

**What I found/produced**
- PC1 explains 57.6% of variance; PC2 explains 20.7% — together 78.3%
- Cluster 1 (high pollution) separates clearly on the right side of the PC1 axis
- Clusters 0 and 2 overlap in the cooler/lower-PC1 region, reflecting that winter conditions are more variable in terms of air quality
- A temperature color overlay confirms that PC1 captures a seasonal signal — warmer observations cluster to the right, cooler to the left
- After applying StandardScaler, every feature had equal norm (~83.3), ensuring all 12 variables contribute equally to clustering.
- Tested k = 1 through 12 and plotted the normalized k-means objective function J. The curve shows a clear elbow at k = 3, where adding more clusters yields diminishing returns.

**How to Run**
- Use pands, numpy, matplotlib, and scikit-learn
- instal with: pip install pandas numpy matplotlib scikit-learn
- jupyter notebook Sarah_Rapier_Project_1.ipynb

**Key Results**
- Cooler months have significantly higher pollution, likely driven by heating emissions and atmospheric conditions that trap pollutants close to the ground
- Summer conditions (Cluster 2) show more consistent, moderate air quality
- Winter conditions (Clusters 0 and 1) are more variable — some clean nights, some heavily polluted hours
- The cheap sensors track real CO levels reliably (strong linear relationship with reference instruments)
- 21.7% of variance is lost in the 2D projection, so some cluster overlap in the plot may mask cleaner separation in the full 12D space
- <img width="1076" height="375" alt="Screenshot 2026-05-17 at 11 03 46 PM" src="https://github.com/user-attachments/assets/2b7ee612-1b06-4967-99b7-e874fa9897a6" />

**Skills Demonstrated**
- Python: (pandas, NumPy, matplotlib, scikit-learn)
- Data cleaning & preprocessing: handling missing values, sentinel values, irrelevant columns
- Standardization: StandardScaler for distance-based algorithms
- Unsupervised learning: K-Means clustering, Lloyd's algorithm
- Dimensionality reduction: PCA for visualization and variance analysis
- Data visualization: scatterplots, histograms, elbow plots, PCA cluster plots
- Statistical reasoning: interpreting variance explained, cluster centroids, and Euclidean distance
- Communication: translating quantitative findings into public health insights


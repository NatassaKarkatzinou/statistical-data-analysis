# Principal Component Analysis (PCA) 
*Car Preference Dataset*

---

## Objective
The goal of this analysis is to apply **Principal Component Analysis (PCA)** to customer preference data for cars from three price groups:**A (high)**, **B (medium)**, and **C (low)** and to interpret the underlying structure of consumer decision patterns.
Each of the 45 respondents rated the importance of four characteristics (on a 1–10 scale):  

**x₁:** Safety, **x₂:** Environment, **x₃:** Innovation, **x₄:** Prestige  

---

## Statistical Background

**Principal Component Analysis (PCA)** is a dimensionality reduction technique that transforms possibly correlated variables into a smaller number of **uncorrelated principal components** (PCs). Each $PC$ is a **linear combination** of the original features and is ordered by how much **variance** it explains:

$$
PC_j = a_{j1}x_1 + a_{j2}x_2 + \dots + a_{jp}x_p
$$

where:
- $a_{ji}$ are the **loadings**, showing how strongly each variable contributes to the component.
- $PC_j$ are the **principal components**, ordered so that $PC_1$ explains the largest portion of variance.


We use PCA to:
1) reduce dimensionality (summarize the $p$ preference variables into 2 components for plots),  
2) understand latent “preference axes” (e.g. in this problem *safety/environment* vs *prestige/innovation*),  
3) visualize group structure (e.g. groups A/B/C) in the **PC score** space.


### Preprocessing
Althought data might be on the **same scale**, we still typically **standardize** them (mean = 0, std = 1) to give each variable equal weight:

- Let $X\in\mathbb{R}^{n\times p}$ be the data matrix with rows = observations $(y_i, i=1,...,n)$ and columns = variables $(x_i, i = 1,...,p)$ 
- **Center and scale** columns:

$$
Z_{ij}=\frac{X_{ij}-\bar X_j}{s_j}, \quad \bar X_j=\frac{1}{n}\sum_{i=1}^n X_{ij}, \quad s_j=\sqrt{\frac{1}{n-1}\sum_{i=1}^n (X_{ij}-\bar X_j)^2}
$$  

This makes PCA on the **correlation matrix** (recommended when units/scales differ or to equalize influence).



### Mathematical calculations
**Covariance (or correlation) matrix** of standardized data:
   
$$
S=\frac{1}{n-1}Z^\top Z \in \mathbb{R}^{p\times p}
$$  

**Eigen-decomposition**:

$$
S = V \Lambda V^\top,\quad
\Lambda=\mathrm{diag}(\lambda_1,\ldots,\lambda_p), \quad 
\lambda_1\ge \cdots \ge \lambda_p,\quad
V=[v_1,\ldots,v_p]
$$  

- $v_k$ = eigenvector (loadings) for PC$k$,
- $\lambda_k$ = variance explained by PC$k$.

**Scores** (coordinates of each customer in PC space):

$$
\text{Scores} = Z V = 
\begin{bmatrix}
\text{PC1} & \text{PC2} & \cdots & \text{PC}p
\end{bmatrix}
$$  

**Explained variance ratio**:

$$
EVR_k = \frac{\lambda_k}{\sum_{j=1}^p \lambda_j},\qquad
\text{Cumulative EVR}=\sum_{j=1}^k EVR_j
$$  
 


### How many PCs to keep?
Common rules:
- **Scree plot**: choose $k$ at the “elbow” where added components yield diminishing returns.
- **Cumulative variance**: keep enough PCs to reach, e.g., 80\% of total variance.
- **Kaiser rule** (on correlation matrix): keep PCs with eigenvalue $>1$.

For e.g. $p=4$, plotting **PC1 vs PC2** usually suffices for a clear 2D visualization.

---

## Method

1. **PCA Implementation**  
   - Standardize the feature matrix (*Safety*, *Environment*, *Innovation*, *Prestige*).  
   - Apply PCA using both **analytical computation** and **`sklearn.decomposition.PCA`** to cross-check results.  
   - Compute eigenvalues, eigenvectors, and explained variance ratios.

3. **Visualization**  
   - Produce a **scree plot** showing the percentage of variance explained by each component.  
   - Create a **biplot** to visualize how customers and variables are positioned in the PCA space.    

4. **Classification of a New Customer**  
   - Project the new profile $x = [8, 4, 5, 4]$ onto the PCA components.  
   - Compare its location to group centroids to predict the most likely **price group**.


## Results

- The **first two principal components** explained more than **80% of the total variance**,  
  indicating that most of the variability in preferences can be summarized in a 2D plane.

<p align="center">
  <img src="figures/PCA-elbow-plot.png" width="45%">
  <img src="figures/PCA-biplot.png" width="45%">
</p>

- The **biplot** revealed clear group separation:  
  - Group **A (high price)** customers associate strongly with *Prestige* and *Innovation*.
  - Group **B (medium price)** customers prioritize *Environment*. 
  - Group **C (low price)** customers are not conserned at all about *Innovation* and *Prestige*.  

- The new customer $(8, 4, 5, 4)$ was projected near the **Group A** region.


## Conclusions

- PCA successfully reduced the four correlated preference dimensions into **two interpretable components**.  
- The first principal component reflects **technological and status orientation** (prestige and innovation), while the second reflects **practical and ecological concerns** (safety and environment).  
- Visual inspection and component loadings suggest a clear separation among customer groups.  
- PCA proved to be a useful exploratory tool for understanding **consumer behavior** and segmenting markets.

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---


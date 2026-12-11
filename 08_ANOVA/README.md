# ANOVA
*Folic Acid Levels in Bypass Patients dataset*

---

## Objective

This study investigates whether **different artificial respiration systems** used in bypass patients lead to statistically significant differences in **folic acid levels** in red blood cells.  
The dataset contains measurements from **22 patients**, each assigned randomly to one of **three treatment groups**.

---

## Statistical Background

**Analysis of Variance (ANOVA)** is a statistical method used to test whether multiple independent groups have **equal population means**.

It partitions the total variability into:
- **Between-group variability**: explained by differences between group means

$$
\mathrm{SS_{between}} = \sum_{i=1}^{k} n_i\,(\bar Y_i-\bar Y)^2
$$

- **Within-group variability**: random variation within each group.

$$
\mathrm{SS_{within}} = \sum_{i=1}^{k}\sum_{j=1}^{n_i} (Y_{ij}-\bar Y_i)^2
$$


- **Total**: $$\mathrm{SS_{total}}=\mathrm{SS_{between}}+\mathrm{SS_{within}}$$

Mean squares and degrees of freedom:  

$$
\mathrm{MS_{between}}=\frac{\mathrm{SS_{between}}}{k-1},\qquad
\mathrm{MS_{within}}=\frac{\mathrm{SS_{within}}}{N-k}
$$  



The hypotheses are:

$$
H_0 : \mu_1 = \mu_2 = \mu_3  
\quad \text{vs.} \quad  
H_1 : \text{at least one } \mu_i \text{ differs.}
$$

The **F statistic** compares the ratio of between-group to within-group variance:

$$
F = \frac{MS_\text{between}}{MS_\text{within}}
$$

If $F$ is sufficiently large, we reject $H_0$.

**Effect size measures** quantify how much of the total variance is explained by group membership:

$$
\eta^2 = \frac{SS_\text{between}}{SS_\text{total}}, \qquad
\omega^2 = \frac{SS_\text{between} - (k-1)MS_\text{within}}{SS_\text{total} + MS_\text{within}}
$$

**Assumptions of ANOVA:**
1. Independent observations  
2. Normally distributed residuals  
3. Equal variances across groups (homoscedasticity)

---

## Method

1. Exploratory analysis
2. **Analytical computation**
3. **Verification with `statsmodels`:**


## Results

ANOVA summary:

$$ F(2,19)=3.45, \quad p=0.0528 $$

Effect sizes: η² = 0.266, ω² = 0.182 → large effect despite borderline significance.

Diagnostics:

Residuals are centered around zero with roughly equal spread across groups.

Group C shows higher variance (mild heteroscedasticity).

Normality confirmed by the QQ plot: all points are almost aligned across the diagonal line. 


<p align="center">
   <img src="figures/box-plot.png" width="45%">
   <img src="figures/means-plot.png" width="45%">
   <img src="figures/residuals-fitted-values-plot.png" width="45%">
   <img src="figures/QQ-plot.png" width="45%">
</p>


## Conclusions
The ANOVA test did not reach statistical significance at α = 0.05.
There is no strong evidence that the respiration system affects folic acid levels.

However, the large effect size (η² ≈ 0.27) indicates a potentially meaningful biological influence.

Diagnostic tests confirm that the model assumptions (normality and approximate equal variances) are met.

A larger sample size could increase statistical power and yield clearer results.

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---


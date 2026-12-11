# Polynomial Regression 
*Children's Weight, Height, and Age dataset*

---

## Objective
The aim of this analysis is to model the relationship between children's **weight**, **height**, and **age**, and to determine whether a **polynomial regression** (up to degree 4) provides a better fit than simpler models.  

$$ weight = b_0 + b_1age + b_2height +b_3height^2 + b_4height^3 + b_5height^4 $$ 

Additionally, the analysis investigates whether including **gender** as an explanatory variable improves the model fit.

---

## Statistical Background

### Multiple Linear Regression with Polynomial Terms

A **multiple regression model** relates a response variable $Y$ to several predictors $X_1, X_2, \ldots, X_p$.  

$$ y = b_0 + b_1x_1^1 + b_2x_2^2 +b_3x_3^3 + b_4x_4^4 + \dots + b_px_p^p + \varepsilon, \qquad \varepsilon \sim N(0, \sigma^2)  $$ 

This model is a **polynomial regression**, but it remains a **linear model in the parameters** $\beta_0, \beta_1, \dots, \beta_p$.  
The term "polynomial" refers to the *functional form* in the variable *x_p*, not to the estimation method.

Such models can capture **nonlinear relationships**, while still allowing the use of the **ordinary least squares (OLS)** method for parameter estimation.

In matrix form, the model can be written as:

$$
\mathbf{y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}
$$

Here

$$
X =
\begin{bmatrix}
1 & \text{age}_1 & \text{height}_1 & \text{height}_1^2 & \text{height}_1^3 & \text{height}_1^4 \\
1 & \text{age}_2 & \text{height}_2 & \text{height}_2^2 & \text{height}_2^3 & \text{height}_2^4 \\
\vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\
1 & \text{age}_n & \text{height}_n & \text{height}_n^2 & \text{height}_n^3 & \text{height}_n^4
\end{bmatrix}
,\quad
\boldsymbol{\beta} =
\begin{bmatrix}
\beta_0 \\ \beta_1 \\ \beta_2 \\ \beta_3 \\ \beta_4 \\ \beta_5
\end{bmatrix}
$$

and $\boldsymbol{\varepsilon}$ is the vector of random errors.

**Polynomial regression allows us to capture nonlinear growth relationships while retaining all the statistical properties of linear regression models**.  
  
  
### Partial F-tests

In regression, we can test hypotheses at two levels:  

- **Model level**: $F-test$ tests whether the model as a whole explains a significant amount of variation in y.  
    “Do all β’s except β₀ equal zero?”
- **Individual parameter level**: $t-test$ tests if one coefficient (βᵢ) significantly differs from zero, holding others constant.  
    “Is β₂ significantly ≠ 0?”


In simple regression there’s only one slope parameter (β₁), thus the F-test and t-test both test the same null hypothesis ($H₀: β₁ = 0$) and $F = t^2$.

However, in multiple regression there are several β’s. t-tests test one coefficient while assuming all others stay constant in the model.This is checks individual predictor importance, but it doesn’t test groups of coefficients together.

**partial F-tests**

A partial F-test compares two nested models:

- The **reduced model** omits one or more predictors (simpler model).

- The **full model** includes them (more complex model).

For each comparison we test:  

$ H_0:$ The excluded variables’ coefficients are all $0$  -  The added term(s) have zero effect; the simpler (reduced) model is sufficient.  
$H_1:$ At least one excluded variable has $ \beta_i \neq 0 $ - At least one of the added term(s) has a non-zero effect; the larger (full) model fits significantly better. 


We compute a partial F-statistic from the reduction in residual sum of squares and compare it to an F-distribution:

$$ F = \frac{(SSR_{reduced}−SSR_{full}) / (p_{full}−p_{reduced})}  {SSR_{full} / (n−p_{full})} $$  

where:
- $SSR$: residual sum of squares
- $p$: number of parameters
- $n$: sample size

If **p-value < 0.05**, we **reject $H_0$** and keep the more complex model (the extra term matters).

If **p-value ≥ 0.05**, we **do not reject $H_0$**: the simpler model is adequate.  

---

### Method
We ill perform:

- **Exploratory Analysis:** Scatter plots of *Weight* vs *Height* and *Weight* vs *Age* to identify nonlinear growth patterns.

- **Model Building:** A series of polynomial models of increasing degree were fit using `statsmodels.OLS`.  
   Partial F-tests to compare nested models (degree 2 vs 3, 3 vs 4, etc.).

- **Model Diagnostics:**  Residual plots, Q–Q plots, and heteroscedasticity tests to evaluate model assumptions.

- **Transformation:** Due to variance heterogeneity, the dependent variable was log-transformed and the model re-estimated.

- **Prediction and Visualization:** Back-transformed predictions over a smooth height grid (holding age constant at its mean).


## Results

<p align="center">
  <img src="figures/age-weight-height-scatter-plots.png" width="70%">
  <img src="figures/observed-predicted-plot.png" width="35%">
  <img src="figures/residuals-fitted-plot.png" width="35%">
   <img src="figures/polynomial-fit-plot.png" width="70%">
</p>


- The **quartic polynomial model** (degree 4) significantly outperformed lower-degree models  (partial F-test, $p < 0.01$).

- The **Gender** variable did not significantly improve model fit ($p = 0.62$).

- The log-transformed model improved residual homogeneity, though the **Breusch–Pagan test** remained significant ($p < 0.001$), indicating remaining heteroscedasticity.



## Conclusions

- A **quartic polynomial regression** captures the nonlinear relationship between children's height and weight effectively.  
  Lower-degree models failed to describe the data adequately.

- While the residual variance increases with fitted values, this pattern is natural in growth data.  
  The **log-transformed model** stabilizes the variance and provides smoother predictions.

- The model describes the **expected weight** of a child as a function of height and age,  
  and can serve as a descriptive growth curve for this dataset.

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---




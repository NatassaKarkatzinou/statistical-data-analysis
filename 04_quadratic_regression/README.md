# Quadratic regression
*Glucose concentration in beer vs fermentation time dataset*

---
## Objective
In this problem we will fit data that exhibit a U curve with a quadratic regression model.

---

## Statistical background

Sometimes the relation between a predictor $X$ and a response $Y$ is not adequately described by a straight line.  
A simple extension of the linear model is to include a squared term in $X$, giving a **quadratic regression model**.

### Quadratic regression

$$
Y_i = \beta_0 + \beta_1 X_i + \beta_2 X_i^2 + \varepsilon_i,
\qquad 
\varepsilon_i \overset{iid}{\sim}  \mathcal{N}(0,\sigma^2),\ i=1,\dots,n
$$

### Estimation

We can write the model in matrix form with a design matrix containing $1$, $X$, and $X^2$:

$$
\mathbf{Y} = \mathbf{X}\boldsymbol{\beta} + \boldsymbol{\varepsilon} = 
\begin{bmatrix}
Y_1 \\
Y_2 \\
\vdots \\
Y_n
\end{bmatrix},
\quad
\mathbf{X}=
\begin{bmatrix}
1 & X_1 & X_1^2\\
1 & X_2 & X_2^2\\
\vdots & \vdots & \vdots \\
1 & X_n & X_n^2
\end{bmatrix}
$$

The least squares estimator of $\boldsymbol{\beta}=(\beta_0,\beta_1,\beta_2)^\top$ is

$$
\hat{\boldsymbol{\beta}} = (\mathbf{X}^\top\mathbf{X})^{-1}\mathbf{X}^\top\mathbf{Y}
$$

The estimated variance of the errors is

$$
s^2=\frac{\|\mathbf{Y}-\mathbf{X}\hat{\boldsymbol{\beta}}\|^2}{n-p},
\quad p=3\ \text{parameters}
$$

and the covariance matrix of $\hat{\boldsymbol{\beta}}$ is

$$
\mathrm{Var}(\hat{\boldsymbol{\beta}})=s^2(\mathbf{X}^\top\mathbf{X})^{-1}
$$

Thus a $100(1-\alpha)\%$ confidence interval for coefficient $\beta_j$ is

$$
\hat\beta_j \pm t_{1-\alpha/2,n-p}\,\mathrm{SE}(\hat\beta_j)
$$

where $\mathrm{SE}(\hat\beta_j)$ is the square root of the $j$th diagonal of the covariance matrix.

For a new point $x_0$ we form the row vector

$$
\mathbf{x}_0^\top=\begin{bmatrix}1 & x_0 & x_0^2\end{bmatrix}
$$

and the predicted mean is

$$
\hat y_0=\mathbf{x}_0^\top\hat{\boldsymbol{\beta}}
$$

Its standard error is

$$
\mathrm{SE}_{\text{mean}}(x_0)=
s\sqrt{\mathbf{x}_0^\top(\mathbf{X}^\top\mathbf{X})^{-1}\mathbf{x}_0}
$$

A $100(1-\alpha)\%$ **confidence interval for the mean** is

$$
\hat y_0 \pm t_{1-\alpha/2,n-p}\,\mathrm{SE}_{\text{mean}}(x_0)
$$

The standard error for a **prediction interval** of a single new observation at $x_0$ is

$$
\mathrm{SE}_{\text{pred}}(x_0)=
s\sqrt{1+\mathbf{x}_0^\top(\mathbf{X}^\top\mathbf{X})^{-1}\mathbf{x}_0}
$$

and the $100(1-\alpha)\%$ **prediction interval** is

$$
\hat{y}_0 \pm t_{1-\alpha/2,\,n-p} \times SE_{\text{pred}}
$$


### Interpretation & notes

- The **CI** is narrowest near $\bar X$ and widen as $x_0$ moves away, and answers:  
  > "If we repeated the experiment many times, where would the *average* response fall?"

- The **PI** is always wider than the CI (it includes both parameter uncertainty and future noise), and answers:  
  > "If we measured one *new* data point, where would that value likely fall?"

---

## Method

A certain brand of beer was analyzed to study the relationship between the **fermentation time ($X$, days)** and **glucose concentration ($Y$, g/L)**.

We assume the relationship can be modeled by a quadratic function:

$$
y = \beta_0 + \beta_1 x + \beta_2 x^2 + \varepsilon,
$$

where $\varepsilon \sim N(0, \sigma^2)$ represents random noise.

We will:
1. Produce a scatterplot of the data.  
2. Fit the quadratic regression model analytically (derive and calculate $\hat{\beta}_0$, $\hat{\beta}_1$, and $\hat{\beta}_2$).  
3. Verify the results using Python’s `statsmodels` library.  
4. Plot the fitted regression curve.  
5. Construct and visualize **confidence intervals** for the mean prediction.


## Results

$$
\hat y = 81.02 - 14.36x + 1.62x^2
$$

<p align="center"> <img src="figures/beer-plot.png" width="70%"> </p> 

## Conclusion
- The quadratic model captures the U-shaped relationship between fermentation time and glucose concentration.  
- The analytical and library-based solutions match exactly.  
- Confidence bands show the uncertainty of the fitted curve.

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---


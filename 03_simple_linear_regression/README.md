# Simple Linear Regression
*Copier & Wine Production Datasets*

## Objective
In this problem we study the simple linear regression fit or data that exhibit a linear behaviour.

---

## Statistical background

### Simple Linear Regression

A simple linear regression model assumes a relationship between a response variable $Y$ and a predictor variable $X$ of the form:

$$
Y_i = \beta_0 + \beta_1 X_i + \varepsilon_i
$$

where $\varepsilon_i \sim N(0, \sigma^2)$ are independent random error terms.

### Estimating the Coefficients (least squares)

The least-squares formulas for the slope and intercept are:

$$
\hat\beta_1 = \frac{\sum (X_i-\bar X)(Y_i-\bar Y)}{\sum (X_i-\bar X)^2}=\frac{S_{xy}}{S_{xx}},
\qquad 
\hat\beta_0 = \bar Y - \hat\beta_1 \bar X
$$
where

$$
\bar X=\frac{1}{n}\sum X_i,\quad 
\bar Y=\frac{1}{n}\sum Y_i\quad
S_{xx}=\sum (X_i-\bar X)^2,\quad 
S_{xy}=\sum (X_i-\bar X)(Y_i-\bar Y)
$$

The residual variance is estimated by

$$
s=\sqrt{\sigma^2}, \qquad \sigma^2 = \frac{1}{n-2}\sum (Y_i-\hat Y_i)^2
$$


### Prediction

Once we have $\hat\beta_0$ and $\hat\beta_1$, we can plug any new $x_0$ into

$$
\hat y_0 = \hat\beta_0 + \hat\beta_1 x_0
$$

to obtain a **point estimate** of the mean $Y$ at that $x_0$.  

Its standard error is

$$
SE_{mean}(x_0) = s\sqrt{\frac{1}{n}+\frac{(x_0-\bar X)^2}{S_{xx}}}
$$

A $100(1-\alpha)\%$ **confidence interval** (CI) for the mean is

$$
\hat y_0 \pm t_{1-\alpha/2, n-2}\,\mathrm{SE}_{\text{mean}}(x_0)
$$

where $t_{1-\alpha/2, n-2}$ is the $t$ critical value with $n-2$ degrees of freedom.


A **prediction interval** (PI) adds the irreducible observation noise:

$$
SE_{pred}(x_0) = s\sqrt{1 + \frac{1}{n}+\frac{(x_0-\bar X)^2}{S_{xx}}}
$$

$$
PI_{(1-a)}: \quad \hat y_0 \pm t_{1-a/2, n-2}SE_{pred}(x_0)
$$

### Interpretation & notes

- The **CI** is narrowest near $\bar X$ and widen as $x_0$ moves away, and answers:  
  > "If we repeated the experiment many times, where would the *average* response fall?"

- The **PI** is always wider than the CI (it includes both parameter uncertainty and future noise), and answers:  
  > "If we measured one *new* data point, where would that value likely fall?"


--- 

## Method

- Analytical least squares estimation of $\hat{\beta}_0$ and $\hat{\beta}_1$
- Visualization of regression lines and confidence intervals
- Comparison with `statsmodels` OLS results
- Prediction for new input values

## Results
For the copier dataset: 

$$
\hat y = -0.58 + 15.04x
$$

For the wine production dataset:

$$
\hat y = -1.03 + 0.05x
$$


<p align="center">
  <img src="figures/copier-plot.png" width="45%">
  <img src="figures/wine-plot.png" width="45%">
</p>

## Conclusions

Both datasets illustrate how simple linear regression can capture linear relationships between two quantitative variables.  
For the copier data, the relationship is strong and positive, indicating that servicing more copiers increases total time linearly.  
For the wine data, the fit is weaker, suggesting other factors influence wine production beyond cluster size.

We also compared analytical and library-based results, confirming perfect agreement between manual calculations and `statsmodels` outputs. 

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---


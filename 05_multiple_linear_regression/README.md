# Multiple Linear Regression
*Cement Composition vs Heat Evolution dataset*

---

## Objectives
Analysis of how the **chemical composition of cement clinkers** affects the **heat evolved** during setting.  
The task is to fit a **multiple linear regression model** and evaluate which variables contribute significantly.

---

## Statistical background

### Multiple Linear Regression
In many real-world applications, a response variable (for example, temperature, profit, etch.) depends on **several input variables** simultaneously.  
We assume a linear relationship between the response $y$ and $p$ predictors $x_1, x_2, \dots, x_p$:

$$
y_i = \beta_0 + \beta_1 x_{i1} + \beta_2 x_{i2} + \dots + \beta_p x_{ip} + \varepsilon_i,
\qquad i = 1, 2, \dots, n,
\qquad \varepsilon_i \sim \mathcal{N}(0, \sigma^2)
$$

The model can be written compactly in **matrix form** as:

$$
\mathbf{y} = \mathbf{X}\boldsymbol{\beta} + \boldsymbol{\varepsilon}
$$

where $\mathbf{X}$ is the $n\times(p+1)$ design matrix containing a column of 1’s (for the intercept) and all predictors.


### Estimation of the Coefficients (least squares)

The coefficients are estimated using the **least squares method**, which minimizes the sum of squared residuals:

$$
\min_{\boldsymbol{\beta}} \sum_{i=1}^{n}(y_i - \hat{y}_i)^2
  = \min_{\boldsymbol{\beta}} \|\mathbf{y} - \mathbf{X}\boldsymbol{\beta}\|^2
$$

The solution is obtained analytically as:

$$
\hat{\boldsymbol{\beta}} = (\mathbf{X}^\top \mathbf{X})^{-1} \mathbf{X}^\top \mathbf{y}
$$

Once we have $\hat{\boldsymbol{\beta}}$, the fitted (predicted) values are:

$$
\hat{y}_i = \hat{\beta}_0 + \hat{\beta}_1 x_{i1} + \hat{\beta}_2 x_{i2} + \dots + \hat{\beta}_p x_{ip}
$$



### Model Assessment

To assess how well the model fits the data, we use:

- **Coefficient of Determination** $R^2$:  
  the proportion of variability in $y$ explained by the model

$$
R^2 = 1 - \frac{SSE}{SST}, \qquad SSE = \sum_i (y_i - \hat{y}_i)^2, \quad SST = \sum_i (y_i - \bar{y})^2
$$

- **Adjusted $R^2$**:  
  a version of $R^2$ penalized for adding unnecessary variables.

- **t-tests** for individual coefficients:  
  each predictor $x_j$ is tested under $H_0: \beta_j = 0$ (no effect).  
  Large absolute t-values or small p-values indicate a significant predictor.

- **F-test** for overall significance:  
  tests whether *any* of the predictors are useful at all.
  
### Hypotheses in the Regression Output

When we fit a regression model, two levels of hypothesis testing are performed automatically:
an **overall model test** (the F-statistic) and **individual coefficient tests** (the t-statistics).


### The Overall Model Test: *F-statistic*

The F-test evaluates whether the model, as a whole, provides a better fit than a model with **no predictors**.

- $H_0$: $ \qquad \beta_1 = \beta_2 = \dots = \beta_p = 0, \quad $
  meaning that none of the predictors have any linear relationship with the response.

- $H_A$: $ \qquad \beta_j \neq 0 \qquad \qquad \qquad \qquad $ (at least one)

If the p-value of the F-statistic is small **(typically $p_{value}< 0.05$)**, we reject $H_0$ and conclude that **the model explains a significant amount of variation** in $y$.  
  
### Individual Regression Coefficients: t-Tests

While the overall **F-test** evaluates whether the regression model as a whole provides a better fit than a constant (intercept-only) model, the **t-tests** examine the contribution of **each individual predictor variable** to the model.


For each estimated coefficient $\hat{\beta}_j$ (including the intercept $\hat{\beta}_0$ and slopes $\hat{\beta}_1, \hat{\beta}_2, \dots, \hat{\beta}_p$), a **t-test** checks whether that parameter is significantly different from zero, after controlling for the other predictors. The null and alternative hypotheses are:

$$
H_0: \beta_j = 0
\qquad \text{vs.} \qquad
H_1: \beta_j \neq 0
$$

- If $p < 0.05$ we **reject $H_0$**, concluding that variable $x_j$ contributes significantly to explaining $y$.
- If $p \ge 0.05$, we **fail to reject $H_0$**, suggesting that $x_j$ may not add substantial explanatory power beyond the other variables.

### Relationship with the F-test

- In **simple linear regression** (one predictor), the t-test for $\beta_1$ and the overall model F-test are equivalent: $ F=t^2$
- In **multiple regression**, each t-test isolates the effect of one variable *holding all others constant*, while the F-test assesses the joint effect of several variables simultaneously.




---

## Method

The dataset `cement.txt` contains 13 observations with the following variables:

| Variable | Description |
|-----------|--------------|
| `x1` | 3CaO·Al₂O₃ |
| `x2` | 3CaO·SiO₂ |
| `x3` | 4CaO·Al₂O₃·Fe₂O₃ |
| `x4` | 2CaO·SiO₂ |
| `y`  | Heat evolved (cal/g) |

We assume the linear model:

$$
y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_3 x_3 + \beta_4 x_4 + \varepsilon, \quad \varepsilon \sim N(0, \sigma^2)
$$

and estimate $\boldsymbol{\beta}$ using **Ordinary Least Squares (OLS)**.

Specifically, we will:

1. Perform exploratory data analysis
2. Fit the **full multiple regression model**  
3. Evaluate variable significance using $F$- and $t$-tests  
4. Detect potential multicollinearity among predictors  
5. Create diagnostic plots:  
   - Predicted vs. Observed values  
   - Residuals vs. Fitted values  
   - Partial regression plots  
   - Normal Q–Q plot of residuals
6. Apply ANOVA to asses the performance of the redused model against the full one's


## Results

- The **full model** explains **98.2%** of the variance ($R^2 = 0.982$).  
- **ANOVA**: $F = 67.85$, $p = 0.000005$, confirming that including all predictors significantly improves the model compared to a single-variable (x₁-only) model.  
- **VIF values** indicate strong multicollinearity, especially between **x₂** and **x₄** ($r \approx -0.97$).  
- **Residual diagnostics** confirm linearity and approximate normality (Shapiro–Wilk $p = 0.89$).

<p align="center"> 
  <img src="figures/scatterplot-matrix-cement.png" width="70%"> 
  <img src="figures/predicted-observed values.png" width="45%"> 
  <img src="figures/cement_residuals_qq.png" width="45%">
</p>

---

## Conclusions

- The model successfully predicts heat evolution as a function of chemical composition.  
- **x₁ (3CaO·Al₂O₃)** and **x₂ (3CaO·SiO₂)** increase heat generation, whereas **x₃ (4CaO·Al₂O₃Fe₂O₃)** and **x₄ (CaO·SiO₂)** decrease it.  
- Despite high multicollinearity, the regression explains nearly all variance in heat evolution.  
- The results align with known thermochemical behavior of clinker components, confirming that composition strongly determines the setting heat of cement.

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---


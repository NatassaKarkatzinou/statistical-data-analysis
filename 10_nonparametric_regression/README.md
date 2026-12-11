# Nonparametric Regression for Nonlinear data

---

## Objective

The goal of this analysis is to **estimate a nonlinear regression function** using **nonparametric kernel methods**.  
Specifically, we implement and compare the **Nadaraya–Watson (NW)** and **Local Linear (LL)** estimators using a Gaussian kernel with a fixed bandwidth $h = 0.05$.  
Both estimators are applied to the dataset `nonlindata.mat` containing 51 data points $(x_i, y_i)$ generated from a nonlinear oscillating model with added noise.

---

## Statistical Background

### The Nonparametric Regression Model

We assume that the data follow:  

$$
Y = m(X) + \varepsilon,\qquad E[\varepsilon | X]=0, \quad Var(\varepsilon | X)=\sigma^2(X)
$$  

Unlike classical linear regression, we make **no parametric assumption** about the form of $m(x)$.  
Kernel methods estimate $m(x)$ directly from the data by weighting nearby observations more heavily than distant ones.


### Nadaraya–Watson Estimator

The **Nadaraya–Watson estimator** (1964) is given by:  

$$
\hat{m}_{NW}(x) = \frac{\sum_{i=1}^n K_h(x - x_i) \, y_i}{\sum_{i=1}^n K_h(x - x_i)}
$$  

where  

$$
K_h(u) = \frac{1}{h} K\!\left(\frac{u}{h}\right)
$$  

and $K(\cdot)$ is a kernel function. Here we are using a **Gaussian kernel**:  

$$
K(u) = \frac{1}{\sqrt{2\pi}} e^{-\frac{u^2}{2}}
$$  

The bandwidth $h$ controls the **degree of smoothing**:
- Small $h$: estimator follows the data closely (low bias, high variance).
- Large $h$: smoother curve (high bias, low variance).


### Local Linear Estimator

The **Local Linear estimator** (Fan & Gijbels, 1996) improves on NW by fitting a **local line** instead of a local constant.

At each point $x_0$, we minimize the weighted least squares problem:  

$$
\min_{\beta_0, \beta_1} 
\sum_{i=1}^n K_h(x_i - x_0) 
\big( y_i - \beta_0 - \beta_1(x_i - x_0) \big)^2
$$  

The estimated mean is:  

$$
\hat{m}_{LL}(x_0) = \beta_0(x_0) 
= \frac{S_2 T_0 - S_1 T_1}{S_0 S_2 - S_1^2}
$$  

where  

$$
S_j = \sum_{i=1}^n K_h(x_i - x_0)(x_i - x_0)^j,
\quad
T_j = \sum_{i=1}^n K_h(x_i - x_0)(x_i - x_0)^j y_i
$$  

This formulation reduces **boundary bias** and produces smoother, more stable estimates near the edges of the data range.

---

## Method

1. Define the **Gaussian kernel** function.
2. Compute both estimators on a dense grid of $x$ values:
   - For **NW**, apply the weighted mean formula directly.
   - For **LL**, compute the local linear coefficients at each grid point.
4. Use a fixed bandwidth $h = 0.05$.
5. Visualize both estimated curves on the same plot together with the data.


## Results

- Both the Nadaraya–Watson and Local Linear estimators capture the **oscillatory trend** of the data.
- The **Local Linear** estimator produces a slightly smoother curve near the boundaries due to reduced edge bias.
- The **bandwidth** $h=0.05$ provides a good compromise between bias and variance.
- Both estimators perform well given the small sample size ($n=51$).

A comparison plot shows that both curves almost overlap in the central region, with minor differences near the extremes.

<p align="center"> <img src="figures/Kernel regression-plot.png" width="70%"> </p>

---

## Conclusions

- Nonparametric regression provides a **flexible, data-driven alternative** to parametric models when the functional form is unknown.  
- The **Nadaraya–Watson estimator** is simple and intuitive but suffers from **bias at the boundaries**.  
- The **Local Linear estimator** corrects this issue by locally fitting a line, achieving **better accuracy and smoother results**.  
- Kernel-based estimators depend crucially on the **choice of bandwidth** $h$, which controls the smoothness of the resulting curve.

In this analysis, both methods successfully recovered the underlying nonlinear trend of the data, illustrating the power of kernel smoothing in statistical modeling.

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---


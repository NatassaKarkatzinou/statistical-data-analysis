# Word Length Analysis with Method of Moments (Lognormal Fit)
*Bill Clinton’s Inauguration Speech, 20th January 1997*

---

## Objective

This exercise investigates the **distribution of word lengths** in Bill Clinton’s 1997 Inauguration Speech.  
We explore whether word lengths can be described by a **lognormal probability distribution** and estimate its parameters using the **Method of Moments (MoM)**.

--- 

## Statistical Background

### Longnormal distribution

A positive random variable $X$ is *lognormally distributed* if $\ln X$ is normally distributed:

$$
X \sim \mathrm{Lognormal}(\mu, \sigma^2)
\quad\Longleftrightarrow\quad
\ln X \sim \mathcal N(\mu, \sigma^2)
$$

with probability density function

$$
f(x;\mu,\sigma)=\frac{1}{x\sigma\sqrt{2\pi}}e^{\bigg(-\frac{(\ln x-\mu)^2}{2\sigma^2}\bigg)},
\qquad x>0
$$



### **Method of Moments Estimation**

Let $\bar{x}$ and $s^2$ be the sample mean and variance of the observed word lengths.  
Matching these to the theoretical moments of the lognormal distribution gives:

$$
\hat{\mu} = \ln\left(\frac{\bar{x}^2}{\sqrt{s^2+\bar{x}^2}}\right), \qquad
\hat{\sigma}^2 = \ln\left(1+\frac{s^2}{\bar{x}^2}\right)
$$


---

## Method

1. **Load and clean the text**
   - Remove white spaces, clean the text from internal apostrophes
   - Extract words
   - Compute each word’s length in characters

2. **Compute sample statistics**
   - Mean $\bar{x}$, variance $s^2$, and number of words $n$

3. **Estimate lognormal parameters** using Method of Moments

4. **Visualize**
   - Histogram of word lengths (density form)
   - Overlay the fitted lognormal PDF

## Results

| Parameters | Symbol | Estimate |
|:----------|:-------|:---------|
| Sample mean | $\bar{x}$ | 4.50 |
| Sample variance | $s^2$ | 5.76 |
| MoM μ | $\hat\mu$ | 1.38 |
| MoM σ | $\hat\sigma$ | 0.50 |


<p align="center"> <img src="figures/wordlength_histogram.png" width="70%"> </p>


## Conclusion
The red curve shows the fitted **lognormal PDF** compared to the gray histogram of observed word lengths.

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---


# A/B Testing (Binary data)
*Click-Through Rate dataset*

---

## Objective
Perform an A/B test to evaluate whether the **experimental variant** increases the probability of a click compared to **control** (binary outcome, click $\epsilon {0,1}$).

---

## Statistical Background
We consider a binary response $X \in \{0,1\}$ (**click** or **no click**). For each group $g \in \{\text{con}, \text{exp}\}$:
- $X \mid g \sim \text{Bernoulli}(p_g)$ with conversion rate $p_g$.
- $H_0: p_{\text{exp}} = p_{\text{con}}$ (no effect)
- $H_1: p_{\text{exp}} \ne p_{\text{con}}$

**Two-proportion *z*-test (pooled)** compares $\hat p_{\text{exp}} - \hat p_{\text{con}}$ using a normal approximation with pooled variance under $H_0$. For large samples, this is accurate and standard in A/B testing. We also compute **Wilson CIs** for per-group rates and an **unpooled/Wald CI** for the difference.

**Assumptions** (typical for A/B testing): random assignment, independence, SUTVA (no interference), reliable measurement, and sufficient sample size for normal approximations.


## Estimators and Test Statistics

Let $n_{\text{con}}$ be the number of users in the control group and $x_{\text{con}}$ the number of clicks in that group.  
Similarly, let $n_{\text{exp}}$ and $x_{\text{exp}}$ be the number of users and clicks in the experimental group.



## Conversion Rates

The sample conversion rates are:

$$
\hat{p}_{\text{con}} = \frac{x_{\text{con}}}{n_{\text{con}}}, \qquad
\hat{p}_{\text{exp}} = \frac{x_{\text{exp}}}{n_{\text{exp}}}
$$

The **absolute lift** (difference in conversion) and **relative lift** are:

$$
\hat{\Delta} = \hat{p}_{\text{exp}} - \hat{p}_{\text{con}}, \quad \dfrac{\hat{\Delta}}{\hat p_{\text{con}}}
$$



## Two-Proportion *z*-Test

To test whether the two proportions differ significantly, we use the **two-proportion z-test**.  
  
The two-proportion z-test relies on the normal approximation to the sampling distribution of $\hat p_{\text{exp}} - \hat p_{\text{con}}$.
This approximation works very well when both groups have enough successes and failures, typically when:

$$
n_g \hat p_g \ge 5 \quad and \quad n_g(1- \hat p_g) \ge 5
$$

for each group $g$ (control and experimental).


### Pooled Conversion Rate

Under the null hypothesis $H_0: p_{\text{exp}} = p_{\text{con}}$, we estimate a single "pooled" conversion rate:

$$
\hat{p} = \frac{x_{\text{exp}} + x_{\text{con}}}{n_{\text{exp}} + n_{\text{con}}}
$$

### Standard Error under $H_0$

The standard error of the difference, assuming equal proportions under $H_0$, is:

$$
\mathrm{SE}_{\text{pooled}} = \sqrt{ \hat{p} (1 - \hat{p}) 
\left( \frac{1}{n_{\text{con}}} + \frac{1}{n_{\text{exp}}} \right) }
$$

### z-Test Statistic

The test statistic is then:

$$
z = \frac{ \hat{p}_{\text{exp}} - \hat{p}_{\text{con}} }{ \mathrm{SE}_{\text{pooled}} },  \quad 
z \sim \mathcal{N}(0,1) \quad under \ H_0
$$


The **two-sided p-value** is computed as:

$$
p = 2 \Phi(-|z|)
$$

where $\Phi$ is the cumulative distribution function (CDF) of the standard normal distribution.  



## Confidence Intervals

### Per-group confidence intervals

Each group’s conversion rate can be accompanied by a **95% confidence interval** using the Wilson method (more stable than the normal approximation):

$$
\hat{p}_g \pm z_{1-\alpha/2} \sqrt{ \frac{\hat{p}_g (1 - \hat{p}_g)}{n_g} }
$$

where typically $z_{0.975} = 1.96$ for a 95% confidence level.  

### Confidence interval for the difference

To construct a confidence interval for the difference between two independent proportions, we use the **unpooled standard error**:

$$
\mathrm{SE}_{\text{unpooled}} =
\sqrt{ \frac{\hat{p}_{\text{con}} (1 - \hat{p}_{\text{con}})}{n_{\text{con}}}
      + \frac{\hat{p}_{\text{exp}} (1 - \hat{p}_{\text{exp}})}{n_{\text{exp}}} }
$$

Then the 95% confidence interval for the difference is:

$$
\hat{\Delta} \pm z_{1-\alpha/2} \, \mathrm{SE}_{\text{unpooled}}
$$

---

## Method
1. **Summarize** per group: $n_g$ (users), $x_g$ (clicks), $\hat p_g = x_g/n_g$.
2. **Hypothesis test**: two-proportion *z*-test (two-sided).
3. **Uncertainty**:
   - Wilson 95% CI for each $\hat p_g$.
   - Unpooled/Wald 95% CI for the difference $\hat \Delta = \hat p_{\text{exp}} - \hat p_{\text{con}}$.
4. **Effect sizes**: absolute lift $\hat \Delta$ and relative lift $\hat \Delta / \hat p_{\text{con}}$.

## Results

- The experimental group shows a conversion rate of **61.16%**, while the control group shows **19.89%**.
- The absolute lift of about **+40 %** is both statistically and practically large.
- The relative improvement of **about +207%** means that users in the experimental condition were roughly **three times more likely** to click.
- Since the 95% confidence interval for $\hat{\Delta}$ does **not** include zero, we have strong evidence of a significant difference between the groups.
- The z-statistic ($z = 59.44$) corresponds to a vanishingly small $p_{value} << 0.05$, providing overwhelming evidence against the null hypothesis $H_0: p_{\text{exp}} = p_{\text{con}}$.


<p align="center"> 
<img src="figures/click_distribution_control_and_experimental_group.png" width="90%" >
<img src="figures/conversion-rates-with-CI-plot.png" width="45%"> 
<img src="figures/lift-with-CI-plot.png" width="45%"> 
</p>

## Conclusion

- The difference is statistically significant and practically meaningful.
- Unless there are concerns about data collection or experimental setup, these results strongly support **adopting the experimental variant**.

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---


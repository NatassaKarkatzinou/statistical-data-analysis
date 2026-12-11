# Binomial Probability

## Objective
In this problem we study the probability that **at most 3** adult Americas out of a sample of 25 may suffer from a psychiatric disorder. Suppose there is a 20% chance that an adult American suffers from a psychiatric disorder.

---

## Statistical background
Exact binomial cumulative probability:  
  
$P(X = k) = \sum_{k} \binom{n}{k} (p)^k(1-p)^{n-k}$

---

## Method

Let $X \sim \mathrm{Binomial}(n=25, p=0.20)$. We want $P(X \le 3)$

$P(X \le 3) = \sum_{k=0}^3 \binom{25}{k} (0.2)^k(0.8)^{25-k}$

We compute it:
1) **Analytically** (analytical sum)
2) With **`scipy.stats.binom.cdf`**
3) Compare with **Normal approximation**
4) Compare with **Poisson approximation** ($\lambda = np$)

## Results

<p align="center">
  <img src="figures/binomial.png" width="70%">
</p>

For $P(X \le 3)$:
- **Binomial (exact):** ≈ 0.234
- **Normal:** close to exact ( ≈ 0.227)
- **Poisson (λ=5):** higher ( ≈ 0.265), overestimates the left tail here

 ## Conclusion:  
 **Exact** $P(X \le 3)$ is 0.234. We should use the exact Binomial when possible. Alternatively, Normal+CC is a good approximation for $n=25, p=0.2$. Poisson exhibits a deviation because $p=0.2$ in not "small".

---

#### Author
**Anastasia Karkatzinou**  
Dipl.-Phys. Eng. | Data Scientist  
📍 Based in Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/karkatzinou)

---

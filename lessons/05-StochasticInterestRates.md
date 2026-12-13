# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

### Stochastic Interest Rates
- **Stochastic** interest rates operate under the assumption that interest rates change randomly over time
- We denote the random variable $R(t, t + \Delta T)$ to be the interest rate valid at time $t$ for a deposit of length $\Delta T$
- We might model this as a normal R.V. $R(t, t + \Delta T) \sim N(\mu, \sigma^2)$ which can let us calculate probabilities e.g. that we have more than X amount of cash at the end of the deposit
  - Alternative notation: $\mu + \sigma Z$ where $Z \sim N(0,1)$


### The Log-Normal Distribution
- Motivation: If we assume continuously compounded interest rates, then a deposit grows by $e^{R(t, t + \Delta T) \cdot \Delta T}$; is there a distribution that captures $e$ raised to a normal R.V.?
- Yes, this is the **log-normal distribution**: if $X \sim N(\mu, \sigma^2)$ then $e^X \sim \text{LogNormal}(\mu, \sigma^2)$
- Properties
  - $\mathbb E[e^X] = e^{\mu + \frac {\sigma^2} 2}$
  - $\text{Var}(e^X) = e^{2\mu + \sigma^2}(e^{\sigma^2} - 1)$


### Rolling Interest
- Consider a pattern of investment periodically: we deposit $P$ initially growing at $R(0,1)$ then at time $t=1$ we reinvest for $R(1,2)$ then at $t=2$ we reinvest for $R(2,3)$ etc.
- $R(0,1)$ is known but $R(i,i+1)$ for $i > 0$ are R.V.s
- Under the assumptions...
  - ... $R(i,i+1)$ are normal
  - ... $R(i,i+1)$ are independent from each other (unrealistic)
  - ... $R(i,i+1)$ have the same $\mu$ and $\sigma$ for any given $i$ (for simplicity)
- Then we can calculate the proability of our investment growing more or less than some amount through summing up the R.V.s


## My example

Consider placing a $£50,000$ deposit in 3 years' time for a length of 3 months, where $R(3, 3 + \frac {3} {12}) \sim N(0.04, 0.02^2)$. What is the expected amount at the end of the deposit?

$$
\begin{aligned}
\mathbb E \left[ £50,000e^{R \left(3, 3+ \frac{3}{12} \right) \cdot \frac{3}{12}} \right] &= £50,000 \cdot \mathbb E \left[ e^Y \right] \text{ where } Y \sim N \left( \frac{3}{12} \cdot 0.04, \left( \frac{3}{12} \right)^2 \cdot 0.02^2 \right) \\
&= £50,000\cdot \mathbb E \left[ e^Y \right] \text{ where } Y \sim N (0.01, 0.005^2) \\
&= £50,000e^{0.01 + \frac{0.05^2}{2}} \\
&= £50,000(1.0100628) \\
&= £50,503.14
\end{aligned}
$$

## Solved exercises

### Exercise 5.1 

The interest rate applicable in one year's time for a one year deposit is modelled by the random variable $R$ (given below). You place a deposit of $£P$ in a year's time for one year. Find how much money you will have at the end of the deposit term, and its expected value under each of the following conventions.

$$
R =
\begin{cases}
0.03 & \text{ with probability } 0.3 \\
0.035 & \text{ with probability } 0.7
\end{cases}
$$
- (a) $R$ is the continuously compounded rate, so that cash grows by a factor of $\exp(R)$.

$$
\begin{aligned}
\mathbb E \left( £P e^R \right) &= £P \cdot \mathbb E \left(e^R \right) \\
&= £P\left(0.3e^{0.03} + 0.7e^{0.035} \right) \\
&= £P \cdot 1.03407
\end{aligned}
$$

- (b) $R$ is the effective (spot) rate, so that cash grows by a factor of $1+R$. 

$$
\begin{aligned}
\mathbb E (£P(1+R)) &= £P \cdot \mathbb E (1+R) \\
&= £P(1 + \mathbb E(R)) \\
&= £P(1 + 0.3(0.03) + 0.7(0.035)) \\
&= £P \cdot 1.0335
\end{aligned}
$$

### Exercise 5.2

Take the same random interest rate $R$ as in Exercise 1, and treat it as a continuously compounded annual rate, so that over one year a deposit grows by the factor $\exp(R)$.

- (a) Find the expected rate $\mathbb E(R)$.

$$
\begin{aligned}
\mathbb E(R) &= 0.3(0.03) + 0.7(0.035) \\
&= 0.0335
\end{aligned}
$$

- (b) Find $\exp(\mathbb E(R))$, the growth factor of your deposit using the expected rate.

$$
e^{0.0335} = 1.034067
$$

- (c) Find $\mathbb E(\exp (R))$, the expected growth factor.

$$
\begin{aligned}
\mathbb E\left(e^R \right) &= 0.3 \left( e^{0.03} \right) + 0.7 \left( e^{0.035} \right) \\
&= 1.034070
\end{aligned}
$$

- (d) Should $\mathbb E(\exp(R))$ not be the same as $\exp(\mathbb E(R))$?

No, in general it is not necessarily the case that $\mathbb E (f(X)) = f(\mathbb E(X))$. 

## Spreadsheet

[05-StochasticInterestRates.xlsx](../spreadsheets/05-StochasticInterestRates.xlsx): Calculates the probability that a deposit will exceed a certain amount, assuming interest rates are normally distributed, with parameters for deposit amount, length, interest rate mean and standard deviation, and cutoff amount.
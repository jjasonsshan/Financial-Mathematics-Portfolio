# 1. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

### Stochastic Interest Rates
- **Stochastic** interest rates operate under the assumption that interest rates change randomly over time
- We denote the random variable $R(t, t + \Delta T)$ to be the interest rate valid at time $t$ for a deposit of length $\Delta T$
- We might model this as a normal R.V. $R(t, t + \Delta T) \sim N(\mu, \sigma^2)$ which can let us calculate probabilities e.g. that we have more than X amount of cash at the end of the deposit
  - Alternative notation: $\mu + \sigma Z$ where $Z \sim N(0,1)$


### The Log-Normal Distribution
- Motivation: If we assume continuously compounded interest rates, then a deposit grows by $e^{R(t, t + \Delta T) \cdot \Delta T}$; is there a distribution that captures $e$ raised to a normal R.V.?
- Yes, this is the **log-normal distribution**: if $X \sim N(\mu, \sigma^2)$ then $Y = e^X \sim \text{LogNormal}(\mu, \sigma^2)$
- Properties
  - $\mathbb E[e^X] = e^{\mu + \frac {\sigma^2} 2}$
  - $\text{Var}(e^X) = e^{2\mu + \sigma^2}(e^{\sigma^2} - 1)$


### Rolling Interest
- Consider a pattern of investment periodically: we deposit $P$ initially growing at $R(0,1)$ then at time $t=1$ we reinvest for $R(1,2)$ then at $t=2$ we reinvest for $R(2,3)$ etc.
- $R(0,1)$ is known but $R(i,i+1)$ for $i > 0$ are R.V.s
- Under the assumptions...
  - ... $R(i,i+1)$ are normal
  - ... $R(i,i+1)$ are independent from each other
  - ... $R(i,i+1)$ have the same $\mu$ and $\sigma$ for any given $i$ (for simplicity)
- Then we can calculate the proability of our investment growing more or less than some amount through linearity


## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[0X-Title.xlsx](../spreadsheets/0X-Title.xlsx): what it
does, which cells to change and what to look at.
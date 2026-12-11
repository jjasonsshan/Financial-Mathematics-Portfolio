# 1. Interest rates

[Back to contents](../README.md)

## Summary

### Introduction
- **Interest rates** are rates offered by the bank representing the return on a deposit (or alternatively, the cost of taking out a loan)
- The **base rate** is the rate for an overnight deposit offered by the central bank, which only selected clients (banks) can access
- The **return** on an investment is the percentage received relative to the original principal
  - Assume you invest $£P_0$ and later receive $£P_1$: then the return is $\frac{P_1 - P_0}{P_0}$ 
- The **annualized return** on an investment is the return averaged over the number of years invested $t$: $\frac{\text{return}}{t} = \frac{P_1-P_0}{P_0t}$
- Banks that have access to depositing directly with the central bank will allow others to deposit money with them, charging a **spread** or percentage fee
  - Percentage terminology: 1 bp = 0.01%
- The Bank of England publishes the **Sterling Overnight Index Average (SONIA)** every day, an average of overnight deposit rates, which in practive is approximately the base rate

$$
\text{Let $r$ be the nominal annual interest rate and $n$ be the number of times compounded per year, then...} \\
P_t = P_0 (1 + \frac{r}{n})^{nt} \text{ for $t$ years}
$$


### Compounding Interest
- Deposits over time will compound, since the interest earned is based on the accumulation of previous interest earned in the deposit
- Ex: Assuming a fixed SONIA...
  - ...after one day, your deposit of $P_0$ grows to $P_1 = P_0 (1 + \frac{\text{SONIA}}{365})$ (note the division by 365 because SONIA is a nominal annual interest rate) 
  - ...after two days, your deposit of $P_0$ grows to $P_1 (1 + \frac{\text{SONIA}}{365}) = P_0 (1 + \frac{\text{SONIA}}{365})^2$
- In reality, the SONIA is not fixed, and deposits for different days will have different amounts of supply and demand


### Interest Rate Maturities
- Interest rates are not just one single rate for overnight deposits; instead, rates can differ for deposits of different time lengths, or **maturities**
- At any given time, there are both short term interest rates (e.g. 1 week written as 1W, 1M), and long term (e.g. 10Y)
- In a health economy, short-end interest rates are lower than long-end interest rates: they represent a belief in economic growth in the future
- The **yield curve** plots the different maturities on the x-axis and the rates or yields on the y-axis


### Continuously Compounding
- The yield for different maturities is discrete, but this can be hard to work with mathematically; what if we assume that interest is compounded continuously?


$$
\text{Let $n$ be the number of times compounded across the whole time period, what happens as $n$ approaches infinity?} \\
P_t = \lim_{n \to \infty} P_0(1 + \frac{t}{n} \cdot r)^n = P_0 e^{rt}
$$

- Note that the above formula is equivalent to the formula from the [Introduction](#Introduction) except we defined $n$ to be the number of times compounded across the whole time period, not just in one year, so $n_{\text{new}} = n_{\text{old}} \cdot t$
- The above uses a single $r$ interest rate, but as we discussed, the yield curve has many different interest rates $r(t)$; as we compound across time, the rate will change
  - Let us assume we compound across small time chunks $\delta t = \frac{t}{n}$ for $n$ chunks and consider what happens as $\delta t$ gets smaller and smaller
  - Let $r(t)$ be the interest rate valid in the interval $(t, t + \delta t)$
  - Our money grows to: $P \Pi_{i=0}^{n-1} e^{r(i \cdot \frac{t}{n}) \cdot \frac{t}{n}} = Pe^{\sum_{i=0}^{n-1} r(i \cdot \frac{t}{n}) \cdot \frac{t}{n}}$
  - As $n \to \infty$ this becomese $Pe^{\int_0^T r(t)dt}$ 
  - This is also written as $Pe^{\bar r(T) \cdot T}$ where $\bar r(T) = \frac 1 T \int_0^T r(t)dt$
  - So $r(t)$ is the instantaneous rate and $\bar r(T)$ then is the yield curve (which can be interpreted as the average rate for a deposit to time $t$)


### Inflation
- **Inflation** is the rate of change in 1 year of the Consumer Price Index (CPI), which represents a basket of goods priced to see changes in consumer prices over time; a desired inflation rate is usually around 2%
  - $i_t = \frac{CPI_t - CPI_{t-1}}{CPI_{t-1}}$
- The **real rate** is the rate of growth of an interest-accruing instrument accounting for inflation
  - $1 + r_\text{real} = \frac{1+r}{1+i} \implies r_\text{real} = \frac{r-i}{1+i}$ 
  - Sometimes approximated as $r_\text{real} \approx r-i$



## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

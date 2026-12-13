# 1. Interest rates

[Back to contents](../README.md)

## Summary

### Introduction
- **Interest rates** are rates offered by the bank representing the return on a deposit (or alternatively, the cost of taking out a loan)
- The **base rate** is the rate for an overnight deposit offered by the central bank, which only selected clients (banks) can access
- The **return** on an investment is the percentage received relative to the original principal
  - Assume you invest $£P_0$ and later receive $£P_1$: then the return is $\frac{P_1 - P_0}{P_0}$ 
- The **annualized return** on an investment is the return averaged over the number of years invested $t$: $\frac{\text{return}}{t} = \frac{P_1-P_0}{P_0t}$
- Banks that have access to depositing directly with the central bank will allow others to deposit money with them, charging a **spread** or percentage different to the central bank's to make money on deposits
  - Percentage terminology: 1 **basis point (bp)** = 0.01%
- The Bank of England publishes the **Sterling Overnight Index Average (SONIA)** every day, akin to an average of overnight deposit rates, which in practice is approximately the base rate

$$
\begin{gathered}
\text{Let $r$ be the nominal annual interest rate and $n$ be the number of times compounded per year, then...} \\
P_t = P_0 \left( 1 + \frac{r}{n} \right)^{nt} \text{ for $t$ years}
\end{gathered}
$$


### Compounding Interest
- Deposits over time will compound, since the interest earned is based on the accumulation of previous interest earned in the deposit
- Ex: Assuming a fixed SONIA...
  - ...after one day, your deposit of $P_0$ grows to $P_1 = P_0 (1 + \frac{\text{SONIA}}{365})$ (note the division by 365 because SONIA is a nominal annual interest rate) 
  - ...after two days, your deposit of $P_0$ grows to $P_1 (1 + \frac{\text{SONIA}}{365}) = P_0 (1 + \frac{\text{SONIA}}{365})^2$
- In reality, the SONIA is not fixed, and deposits for different days will have different amounts of supply and demand
- The **effective interest rate** is the overall rate of growth of a deposit in one year, accounting for compounding: $r_\text{eff} = (1 + \frac r n)^n - 1$ for compounding $n$ times per year
  - Notice that as $n \to \infty$ then we get the effective rate for continuous compounding: $r_\text{eff} = e^r - 1$


### Interest Rate Maturities
- Interest rates are not just one single rate for overnight deposits; instead, rates can differ for deposits of different time lengths, or **maturities**
- At any given time, there are both short term interest rates (e.g. 1 week written as 1W, 1M), and long term (e.g. 10Y)
- In a health economy, it is often the case that short-end interest rates are lower than long-end interest rates: they represent a belief in economic growth in the future
- The **yield curve** plots the different maturities on the x-axis and the rates or yields on the y-axis


### Continuously Compounding
- The yield for different maturities is discrete, but this can be hard to work with mathematically; what if we assume that interest is compounded continuously?


$$
\begin{gathered}
\text{Let $n$ be the number of times compounded across the whole time period, what happens as $n$ approaches infinity?} \\
P_t = \lim_{n \to \infty} P_0 \left( 1 + \frac{t}{n} \cdot r \right)^n = P_0 e^{rt}
\end{gathered}
$$

- Note that the above formula is equivalent to the formula from the [Introduction](#Introduction) except we defined $n$ to be the number of times compounded across the whole time period, not just in one year, so $n_{\text{new}} = n_{\text{old}} \cdot t$
- The above uses a single $r$ interest rate, but as we discussed, the yield curve has many different interest rates $r(t)$; as we compound across time, the rate will change
  - Let us assume we compound across small time chunks $\delta t = \frac{t}{n}$ for $n$ chunks and consider what happens as $\delta t$ gets smaller and smaller
  - Let $r(t)$ be the interest rate valid in the interval $(t, t + \delta t)$
  - Our money grows to: $P \Pi_{i=0}^{n-1} e^{r(i \cdot \frac{t}{n}) \cdot \frac{t}{n}} = Pe^{\sum_{i=0}^{n-1} r(i \cdot \frac{t}{n}) \cdot \frac{t}{n}}$
  - As $n \to \infty$ this becomese $Pe^{\int_0^T r(t)dt}$ 
  - This is also written as $Pe^{\bar r(T) \cdot T}$ where $\bar r(T) = \frac 1 T \int_0^T r(t)dt$
  - So $r(t)$ is the instantaneous rate at time $t$ and $\bar r(T)$ then is the yield curve (which can be interpreted as the average rate for a deposit from now to time $T$)


### Inflation
- **Inflation** is the rate of change in 1 year of the Consumer Price Index (CPI), which represents a basket of goods priced to see changes in consumer prices over time; a desired inflation rate is usually around 2%
  - $i_t = \frac{CPI_t - CPI_{t-1}}{CPI_{t-1}}$
- The **real rate** is the rate of growth of an interest-accruing instrument accounting for inflation
  - $1 + r_\text{real} = \frac{1+r}{1+i} \implies r_\text{real} = \frac{r-i}{1+i}$ 
  - Sometimes approximated as $r_\text{real} \approx r-i$


## My example

Consider the following scenarios; which deposit will have the most amount of cash at the end of 2 years?
- (a) $£500$ initial deposit, compounding quarterly at a nominal annual rate of 3.2%
- (b) $£510$ initial deposit, compounding yearly at a rate of 2.5%
- (c) $£504$ initial deposit, compounding continuously at a rate of 3%


Cash for (a):

$$
\begin{aligned}
P &= P_0(1 + \frac r 4)^{4t} \\
&= £500\left(1 + \frac {0.032} 4 \right)^{4 \cdot 2} \\
&= £500(1.008)^{8} \\
&= £532.91
\end{aligned}
$$

Cash for (b):

$$
\begin{aligned}
P &= P_0(1+r)^t \\
&= £510(1+0.025)^2 \\
&= £510(1.025)^2 \\
&= £535.82
\end{aligned}
$$

Cash for (c):

$$
\begin{aligned}
P &= P_0 e^{rt} \\
&= £504e^{0.03 \cdot 2} \\
&= £535.17
\end{aligned}
$$

So it seems like (b) will have the greatest amount of cash at $£535.82$

## Solved exercises

### Exercise 1.2

Assume the inflation rate is 2%. For what values of the interest rate is the approximation $r_\text{real} \approx r - i$ good to the second digit in percentage terms? I.e. $|r_\text{real} - (r - i)| < 0.01% = 0.0001$.

$$
\begin{aligned}
\left| \frac{r-i}{1+i} - (r - i) \right| &< 0.0001 \\
\left| \frac{r-0.02}{1+0.02} - r + 0.02 \right| &< 0.0001 \\
\left| \frac{r-0.02-1.02r+0.0204}{1.02} \right| &< 0.0001 \\
\left| -0.02r + 0.0004 \right| &< 0.000102
\end{aligned}
$$
$$
\begin{aligned}
-0.000102 &< -0.02r + 0.0004 &&< 0.000102 \\
-0.000502 &< -0.02r &&< -0.000298 \\
0.0251 &> r &&> 0.0149 \\
\implies & r \in (0.0149, 0.0251)
\end{aligned}
$$

### Exercise 1.10

Derive a formula that expresses a nominal interest rate $r_n$ that is compounded $n$ times a year in terms of a nominal interest rate $r_m$ that is compounded $m$ times a year, assuming that both give rise to the same effective interest rate.

Recall effective rate formula: $r_\text{eff} = \left( 1 + \frac r n \right)^n - 1$

$$
\begin{aligned}
r_{\text{eff,}n} &= r_{\text{eff,}m} \\
\left( 1 + \frac {r_n} n \right)^n - 1 &= \left( 1 + \frac {r_m} m \right)^m - 1 \\
\left( 1 + \frac {r_n} n \right)^n &= \left( 1 + \frac {r_m} m \right)^m \\
1 + \frac {r_n} n &= \left( 1 + \frac {r_m} m \right)^{\frac m n} \\
\frac {r_n} n &= \left( 1 + \frac {r_m} m \right)^{\frac m n} -1 \\
r_n &= n \cdot \left[ \left( 1 + \frac {r_m} m \right)^{\frac m n} - 1 \right]
\end{aligned}
$$

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): Calculates the ending amount of a deposit, and you can vary the starting principal, the rate, and the time deposited for. You can also add rows to the table to vary the number of times the deposit is compounded per year, allowing you to see how the ending amount changes based on the compounding.

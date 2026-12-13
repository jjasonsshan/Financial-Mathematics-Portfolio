# 1. Present Value

[Back to contents](../README.md)

## Summary

### Introduction
- The **present value** of a cashflow $£P$ received at time $t$ is the amount of money that must be deposited in the presnt to receive $£P$ at time $t$
- The **discount factor** $D(t)$ is the PV of $£1$ at time $t$
    - Ex: For continuously compounded interest, $D(t) = e^{-rt}$ 
- $PV = £P \cdot D(t)$
- The **net present value** of cash flows $C_1,\dots,C_n$ at times $t_1,\dots,t_n$ is the sum of each cash flow's PV
- The present value essentially "normalizes" a cash flow to today's currency, such that cash flows at different times can be aggregated together; otherwise, it makes no sense to add up cash flows from different times
- Notice the following relationships:
    - $r \uparrow \implies PV \downarrow$ (if interest rates go up, money in the future worth less relative to money now, sincce we can deposit a smaller amount of cash now to receive the same amount in the future)
    - $r \downarrow \implies PV \uparrow$
- **Market risk** is the risk of losing money due to market volatility and other factors


### Internal Rate of Return
- Motivation: consider an investment gives us multiple cash flows in the future; how do we know whether it is a "good" investment in that it not only made money, but did better than we could have done by depositing cash and accruing interest?
- Given cash flows $C_0,\dots,C_n$ at times $0,t_1,\dots,t_n$ the **internal rate of return** is $r$ such that $C_0 + C_1 \cdot D(t_1) + \cdots + C_n \cdot D(t_n) = 0$
  - Be careful: there may not always be an IRR solution, or there may be multiple
  - Interpretation: the IRR tells us what the interest rate theoretically should be if we want to be able to recreate the same cash flows as our investment; if the IRR is better than the interest rate, our investment is good because it requires a higher interest rate to be able to recreate our investment


> [!IMPORTANT]  
> **Theorem**: Given cash flows $C_0 < 0$ and $C_1, \dots, C_n > 0$ at times $t_0 = 0, t_1, \dots, t_n$ then there exists a unique IRR solution to $f(r) = 0$ where $f(r) = C_0 + \frac{C_1}{(1+r)^{t_1}} + \cdots + \frac{C_n}{(1+r)^{t_n}}$

- Proof is as follows:
  - First, consider that interest rates largely only make sense in the interval $[-1, \infty)$
  - $\lim_{r \to -1^+} f(r) = \infty$
  - $\lim_{r \to \infty} f(r) = C_0 < 0$
  - Therefore by the Intermediate Value Theorem, there must $\exists c\ s.t.\ f(c) = 0 \text{ for some } c \in (-1, \infty)$, i.e. there must be at least one root $c$ of $f$
  - Consider $f'(r) =  -t_1 C_1 \frac 1 {(1+r)^{t_1 + 1}} + \cdots + (-t_n) C_n \frac 1 {(1+r)^{t_n + 1}}$
    - Because every $C_i > 0$ then every term in $f'(r)$ is negative $\implies f'(r) < 0$
  - This tells us $f'(r)$ is strictly decreasing on its domain: this means that there cannot be multiple roots of $f$
  - Therefore we have shown there exists a unique root of $f$

### Miscellaneous
- Positive cash flows are called **assets** and negative cash flows are **liabilities**
- A sequence of cash flows is **balanced** when its $NPV = 0$ i.e. $NPV_+ = NPV_-$


## My example

Consider a cash flow sequence of $£310$ received in 4 years time. What should the continuously compounded interest rate, $r$, be such that its present value is $£299$?

$$
\begin{aligned}
£299 &= £310e^{-r \cdot 4}\\ 
\frac{299}{310} &= e^{-4r} \\
\ln \frac{299}{310} &= -4r \\
r &= -\frac 14 \ln \frac{200}{310} \\
&= 0.009
\end{aligned}
$$

## Solved exercises

### Exercise 2.3

You buy a car with a loan of $£12,000$, to be repaid in 36 equal monthly installments, the first one in a month's time. The interest rate is 6%, compounded monthly. Calculate the monthly installment.

$$
\begin{aligned}
£12,000 - \text{NPV of installments} &= 0 \\
£12,000 - \sum_{i=1}^{36} \frac P {(1+ \frac{0.06}{12})^i} &= 0 \\
£12,000 - \frac{P \left( 1 - \left( \frac 1 {1.005} \right)^{36} \right)}{\left( 1 - \frac 1 {1.005} \right)} &= 0 \\
P &= \frac{£12,000(0.005)} {1 - \left( \frac 1 {1.005} \right)^{36}} \\
P &= £365.06
\end{aligned}
$$

### Exercise 2.4

A perpetuity pays $£2,500$ every year. The effective annual interest rate is 4%. Calculate its present value if...

- (a) ...the first payment is in one year's time,

$$
\begin{aligned}
PV &= \sum_{i=1}^\infty \frac{£2,500}{(1+0.04)^i} \\
&= \frac{£2,500}{1-(1+0.04)} \\
&= £62,500
\end{aligned}
$$

- (b) ...the first payment is today,

The initial $£2,500$ is not discounted, so: $PV = £2,500 + £62,500 = £65,000$

- (c) ...the first payment is in 10 years' time.

Direct approach:

$$
\begin{aligned}
PV &= \sum_{i=10}^\infty \frac{£2,500}{(1+0.04)^i} \\
&= £2,500 \left( \frac{\left( \frac 1 {1.04} \right)^{10}}{1 - \frac 1 {1.04}} \right) \\
&= £43,911.67
\end{aligned}
$$

Smart approach:

The POV from year 10 is exactly like the POV of (b). Therefore at year 10 we will have NPV *at that time* of $£65,000$ which in the present (year 0) is $\frac{£65,000}{1.04^{10}} = £43,911.67$.

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx): Calculates the monthly installment amounts for a loan, with editable: loan amount, first installment time, number of installments, rate, and number of times compounded per year (including continuously). 
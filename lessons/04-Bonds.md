# 1. Bonds

[Back to contents](../README.md)

## Summary

### What is a Bond
- A **bond** is a financial instrument that acts like a loan: a bond contract entitles its holder to payments from the counterparty, in exchange for upfront cash
  - The **coupon** of a bond is a small, regular fixed amount paid out to bond holders (also on the last payment)
  - The **face value** determines a large sum of money given at the end
- Bonds are affected by...
  - ...interest rates: if rates go up, the value of a bond decreases (future cash flows are less valuable)
  - ...issuer: a reputable company will be perceived as having lowre credit risk
- Corporate bonds are issued by companies (more credit risk), while sovereign bonds are issued by governments (less credit risk)


### Zero Coupon Bond
- Proposition: the fair value of a zero coupon bond paying $P$ at time $T$ is its PV $D(T) \cdot P$
- Proof by contradiction and no arbitrage:
  - Case 1: Consider the fair being some $P_0 < e^{-rT} \cdot P$
    - At $t = 0$:
      - Borrow $P_0$ to buy bond
    - At $t = T$:
      - Debt grows to $P_0 \cdot e^{rT}$
      - Bond pays out $P$
      - Net: $P - P_0e^{rT} = e^{rT}(Pe^{-rT} - P_0) > 0$ by assumption; this is an arbitrage!
  - Case 2: Consider the fair being some $P_0 > e^{-rT} \cdot P$
    - At $t=0$:
      - Short the contract (act as a seller) to receive $P_0$ and deposit it
    - At $t = T$:
      - Pay counterparty $P$ and receive $P_0 e^{rT}$ from the bank
      - Net: $P_0 e^{rT} - P = e^{rT}(P_0 - Pe^{-rT}) > 0$ by assumption; this is an arbitrage!


### Bond with Coupons
- Let $F =$ face value, $C =$ coupon payments (incl. on last date), and $R =$ redemption rate
  - So the final payout is the last $C$ plus $F \cdot R$ 
- Coupons have a period that specify the time of payouts
- Coupons are usually expressed as a percentage of $F$ and given as total perannum, so $C = \frac{c\%}{\text{num payouts per year}} \cdot F$
- We can similarly use a proof by no arbitrage to show that the value of a bond with coupons is the NPV of its cash flows
- The IRR of a bond is called its **bond yield** i.e. the rate $r$ such that $-P + \sum_{i=1}^n \frac C {(1+r)^{t_i}} + \frac{F \cdot R}{(1+r)^T} = 0$



### Spot Rate
- The **spot rate** of a particular maturity $S_T$ can be found via: $1 + rT = (1+S_T)^T$ where $r$ is the annualized return (simple rate, without compounding, whereas spot rate takes into accounting)



### Forward Rate Agreements
- Motivation: Can a bank offer a client some fixed interest rate between two times in the future without taking on any risk?
  - If a bank promises to pay out based on the current interest rate, and then rates go down, then it loses money
  - We don't want to be in a **naked position** (taking risk)


> [!IMPORTANT]
> **Theorem**: A bank can offer an annualized fair rate for time $t_1$ to $t_2$ for a FRA, denoted $f_{t_1,t_2}$, without taking on risk, where $f_{t_1,t_2} = (\frac{D(t_1)}{D(t_2)} - 1) \frac 1 {t_2 - t_1}$ or equivalently, in terms of the spot rates: $f_{t_1,t_2} = \frac 1 {t_2 - t_1} (\frac{(1+S_{t_2})^{t_2}}{(1+S_{t_1})^{t_1}} - 1)$

- The hedging strategy:
  - At $t = 0$: 
    - Get a loan for $P D(t_1)$ and place in a deposit to time $t_2$
  - At $t = t_1$:
    - Customer gives $P$ in cash, which is the amount the debt has grown to; pay back the debt using this
    - Deposit is still accruing interest
  - At $t = t_2$:
    - Deposit has grown to $P \cdot D(t_1) \cdot \frac 1 {D(t_2)}$ where $1 + f = D(t_1) \cdot \frac 1 {D(t_2)}$ (here $f$ is not yet annualized)
- To quote an annualized rate $f_{t_1,t_2}$ we divide by $t_2 - t_1$ 


## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[0X-Title.xlsx](../spreadsheets/0X-Title.xlsx): what it
does, which cells to change and what to look at.
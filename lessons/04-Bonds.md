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



## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[0X-Title.xlsx](../spreadsheets/0X-Title.xlsx): what it
does, which cells to change and what to look at.
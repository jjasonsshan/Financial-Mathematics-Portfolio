# 1. Equity And Derivatives

[Back to contents](../README.md)

## Summary

### Forward Contract
- A **forward contract** is a contract to purchase $N$ shares of an underlyer at time $T$ for forward rate $K$
  - I.e. at time $T$ the customer will receive $N$ shares and pay $£N \cdot K$


> [!IMPORTANT]
> **Theorem**: A bank can offer a fair forward rate $K$ without taking on risk, where $K = \frac{S_0}{D(T)}$

- The hedging strategy:
  - At $t = 0$:
    - Bank takes out loan of $N \cdot S_0$ to be repaid at time $T$
    - Bank buys $N$ shares for the current market price $S_0$ (using loan)
  - At $t = T$:
    - Debt grows to $N \cdot \frac{S_0}{D(T)}$
    - Customer gives $N \cdot K$
    - Net: $N \cdot K - N \cdot \frac{S_0}{D(T)}$ 
      - To be risk free, this should be zero $\implies K = \frac{S_0}{D(T)}$
- So at $t = 0$ initial value of forward is 0 (which is also the fair value, since a forward has zero initial value)
- The **payoff** of the forward is its value on expiration based on the market price on expiration $S_T$: $f(S_T) = (S_T - K) \cdot N$


### Options
- An **option** is a contract that gives the right, but no the obligation, to buy or sell an asset for strike price $K$ at time $T$
  - Unlike a forward, an option's initial value is not zero; after all, there are no downsides to holding an option, so there needs to be some premium paid to be able to own one
  - This can be intuited by the law of one price: as we will see below, the payoff of an option is nonnegative and is potentially positive, so its value must be positive
- A **call** is an option to buy an underlyer, while a **put** is an option to sell
- A **European/vanilla option** is one that can only be exercised at expiration, while an **American option** can be exercised any time up to and including the expiration

### Options Payoffs
- Let us denote $(x)^+$ to mean $\max(0,x)$
- Hockey-stick shape payoffs:
  - The payoff of a call is $(S - K)^+$
    - Intuition: you get a better deal if $S > K$ meaning you have the option to buy at a lower price than market price
  - The payoff of a short is $(K - S)^+$
    - Intuition: you get a better deal if $K > S$ meaning you have the option to sell at a higher price than market price


### Call-Put Parity

> [!IMPORTANT]
>**Call-put parity** relates the value of a call and a put on the same underlyer and the same strike price: $C - P = S_0 - K \cdot D(T)$

- Intuition:
  - $C - P$ yields a linear payoff $S-K$ similar to a forward's payoff, except shifted
  - $C-P$ value on expiration $= S-K = (S-F_T) + (F_T - K)$
    - $S - F_T$ is the payoff of a forward (a bit confusing given that previously we also used $K$ to denote the forward rate, but here the forward rate is $F_T$)
  - By the law of one price: $C - P$ value now = $\text{forward value now} + \text{PV of }(F_T - K)$
  - Since a forward's initial value is zero: $C - P = (F_T - K) D(T) = (\frac{S_0}{D(T)} - K)D(T) = S_0 - KD(T)$ 

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[0X-Title.xlsx](../spreadsheets/0X-Title.xlsx): what it
does, which cells to change and what to look at.
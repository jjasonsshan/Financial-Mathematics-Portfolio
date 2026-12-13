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
  - By the law of one price: $C - P$ value now = forward value now $+ \text{PV of }(F_T - K)$
  - Since a forward's initial value is zero: $C - P = (F_T - K) D(T) = (\frac{S_0}{D(T)} - K)D(T) = S_0 - KD(T)$ 


## My example

Consider a stock is currently worth $£53$ and we have continuously compounded interest at a rate of 3.5%. Now consider a European call option with strike $K = £54$ and maturity of 1 month is fairly priced at $£1.50$. What is the price of a European put option of the same underlyer, with the same strike and maturity?

$$
\begin{aligned}
C - P &= S_0 - K \cdot D(T) \\
£1.50 - P &= £53 - £54e^{-0.035(\frac{1}{12})} \\
P &= £1.50 - £53 + £54e^{-\frac{0.035}{12}} \\
&= £2.34
\end{aligned}
$$

## Solved exercises

### Exercise 6.3

Write down an expression of 'put-call parity' if interest is continuously-compounded.

$$
C - P = S_0 - K \cdot D(T) = S_0 - K e^{-rT}
$$

### Exercise 6.4

Suppose that a stock is currently trading at $£12$, and that the current prices for European call and put options on a stock with maturity $T=10$ and strike $K=£30$ are equal to $£12.5$ and $£14.5$ respectively. Assuming that interest is continuously-compounded, use put-call parity to deduce the current interest rate.

$$
\begin{aligned}
£12.5 - £14.5 &= £12 - £30e^{-r \cdot 10} \\
£14 &= £30e^{-10r} \\
\frac{7}{15} &= e^{-10r} \\
\ln \frac{7}{15} &= -10r \\
r &= -\frac{1}{10} \ln \frac{7}{15} \\
&= 0.076214
\end{aligned}
$$

## Spreadsheet

[06-EquityAndDerivatives.xlsx](../spreadsheets/06-EquityAndDerivatives.xlsx): Given a list/portfolio of options and the quantity, type (call or put), and strike price of each, graphs the payoff of the portfolio.
# 3. Immunization

[Back to contents](../README.md)

## Summary

### Immunization
- We say that a sequence of cash flows is **immune to 0-order** if $NPV(r_0) = 0$ for current rate $r_0$ (i.e. it is balanced at $r_0$)
- We say that a sequence of cash flows is **immune to 1-order** if $NPV(r_0) = 0$ and $NPV'(r_0) = 0$
  - In this case, the sequence is currently balanced and small changes to $r$ will not greatly affect the $NPV$
  - $NPV'(r)$ is also called **delta $\Delta$** and $NPV'(r) = 0$ is called **$\Delta$ neutral**
- $NPV''(r)$ is called **gamma $\Gamma$** and $NPV''(r_0) > 0$ is called **long $\Gamma$** while $NPV''(r_0) < 0$ is called **short $\Gamma$**
  - When we are long $\Gamma$ then if $r$ moves a small amount in either direction (increasing or decreasing) $NPV$ will go up in both cases
- **Convexity** is $\frac{\Gamma}{NPV}$
- We say that a sequence of cash flows is **Reddington immune** IFF...
  - $NPV(r_0) = 0$ (0-order immune)
  - $NPV'(r_0) = 0$ (1-order immune)
  - $NPV''(r_0) > 0$ (long gamma)
- Side note: the term "immunization" is used in actuaries/insurance, while I/B uses the term "hedged"
- Note that Reddington immunity does not depend on the choice of discount factor used


### Assets and Liabilities
- Let us consider the conditions of Reddington immunity from an asset and liability standpoint
- 0-order immunized $\implies NPV_+ (r_0) = NPV_- (r_0)$
- 1-order immunized $\implies NPV_+' (r_0) = NPV_-'(r_0)$
- Reddington immunized $\implies NPV_+'' (r_0) = NPV_-''(r_0)$


### Duration
- Let us consider a sequence of assets and a sequence of liabilities with continuously compounded rates
  - Assets: $C_1^+, \dots, C_{n_+}^+ > 0$ at times $t_1^+,\dots,t_{n_+}^+$
  - Liabilities: $C_1^-, \dots, C_{n_-}^- > 0$ at times $t_1^-,\dots,t_{n_-}^-$
- WOLOG consider just the assets:
  - $NPV_+(r) = \sum_{i=1}^{n_+} C_i^+ e^{-r \cdot t_i^+}$
  - $NPV_+'(r) = -\sum_{i=1}^{n_+} t_i^+ C_i^+ e^{-r t_i^+}$
- What if we converted the latter sum to some weighted average, with each term being $t_i \times weight_i$?
  - $\implies -\sum_{i=1}^{n_+} t_i^+ \frac{C_i^+ e^{-r t_i^+}}{\sum_{j=1}^{n_+} C_j^+ e^{-rt_j^+}}$
  - Notice how this is $- \frac{NPV_+'(r)}{NPV_+(r)}$ which is called the **effective duration $\nu$**
  - The **duration** $\tau = \frac{\sum_{i=1}^n t_i C_i D(t_i)}{\sum_{i=1}^n C_i D(t_i)}$ and as we've seen, for continuously compounded rates, $\tau = \nu$
  - This represents a weighted average: the average of the times weighted by the PV of the cash flow at that time
- So for 1-order immunization: if $NPV_+ = NPV_-$ then $NPV_+' = NPV_-' \iff \tau_+ = \tau_-$


## My example

Consider a sequence of assets and liabilities as follows:  
- Assets: $C_1^+, \dots, C_{n_+}^+ > 0$ at times $t_1^+,\dots,t_{n_+}^+$
- Liabilities: $C_1^-, \dots, C_{n_-}^- > 0$ at times $t_1^-,\dots,t_{n_-}^-$

If we know that $t_{n_+}^+ < t_1^-$ then is it possible for this sequence of cash flows to be Reddington immunized? If yes, give an example. If no, describe why not.

The answer is no. To be Reddington immunized, we need $\tau_+ = \tau_-$. However, the duration of the assets $\tau_+$ must fall within $t_1^+ \leq \tau_+ \leq t_{n_+}^+$ and the duration of the liabilities $\tau_-$ must fall within $\tau_1^- \leq \tau_- \leq \tau_{n_-}^-$. But because it is given that $t_{n_+}^+ < t_1^-$ we see that $\tau_+ \leq t_{n_+}^+ < t_1^- \leq \tau_-$ which means that $\tau_+ < \tau_-$ so the durations of assets and liabilities cannot be equal.

## Solved exercises

### Exercise 3.2

Suppose the nominal interest rate is 4% and is continuously compounded. Compute the present value, duration, effective duration, and convexity of the following cash-flow streams:

- (a) An investment that pays you $£1,000$ at the end of year 2 and $£500$ at the end of year 3.

We note that for continuously compounded interest, duration and effective duration are equal.

$$
\begin{aligned}
PV(r) &= £1,000e^{-2r} + £500e^{-3r} \\
PV'(r) &= -£2,000e^{-2r} - £1,500e^{-3r} \\
PV''(r) &= £4,000e^{-2r} + £4,500e^{-3r}
\end{aligned}
$$

$$
\begin{aligned}
PV &= £1,000e^{-2(0.04)} + £500e^{-3(0.04)} \\
&= £1,366.58
\end{aligned}
$$

$$
\begin{aligned}
\nu = \tau &= - \frac{-£2,000e^{-2(0.04)} - £1,500e^{-3(0.04)}}{£1,366.58} \\
&= 2.3245 \text{ years}
\end{aligned}
$$

$$
\begin{aligned}
c &= \frac{£4,000e^{-2(0.04)} + £4,500e^{-3(0.04)}}{£1,366.58} \\
&= 5.6225
\end{aligned}
$$

- (b) A liability that requires you to pay $£1,500$ at the end of years 3 and 4.

We note that for continuously compounded interest, duration and effective duration are equal.

$$
\begin{aligned}
PV(r) &= £1,500e^{-3r} + £1,500e^{-4r} \\
PV'(r) &= -£4,500e^{-3r} - £6,000e^{-4r} \\
PV''(r) &= £13,500e^{-3r} + £24,000e^{-4r}
\end{aligned}
$$

$$
\begin{aligned}
PV &= £1,500e^{-3(0.04)} + £1,500e^{-4(0.04)} \\
&= £2,608.60
\end{aligned}
$$

$$
\begin{aligned}
\nu = \tau &= - \frac{-£4,500e^{-3(0.04)} - £6,000e^{-4(0.04)}}{£2,608.60} \\
&= 3.49 \text{ years}
\end{aligned}
$$

$$
\begin{aligned}
c &= \frac{£13,500e^{-3(0.04)} + £24,000e^{-4(0.04)}}{£2,608.60} \\
&= 12.43
\end{aligned}
$$

### Exercise 3.5

Suppose that a company has assets that pay $£2$ million in 1 year's time and $£14$ million in 2 years' time and liabilities of $£9$ million due in 3 years' and 4 years' time. Assume the nominal interest rate is 7.54%.

- (a) Verify that the present value of the assets and liabilities of the company are equal (to 3 significant figures).

$$
\begin{aligned}
PV_+ &= \frac{£2\text{ mil}}{1.0754^1} + \frac{£14\text{ mil}}{1.0754^2}
&= £13.97\text{ mil}
\end{aligned}
$$

$$
\begin{aligned}
PV_- &= \frac{£9\text{ mil}}{1.0754^3} + \frac{£9\text{ mil}}{1.0754^4}
&= £13.97\text{ mil}
\end{aligned}
$$

- (b) Approximately estimate the duration of the assets and liabilities. Is this sequence of cash-flows first-order immunised? What would happen to this company if rates unpredictably varied a bit.

It must be that the duration of assets is between 1 and 2 years and that the duration of liabilities is between 3 and 4 years. Therefore this sequence is not first-order immunized, so if rates unpredictably varied a bit, then liabilities would be more affected since their duration is greater. For example, if interest rates increased, then the PV of liabilities would decrease more than the PV of assets would decrease, leading to overall NPV increasing.

- (c) Determine the profit or loss, expressed as a present value, that the fund would make on its total assets and liabilities if the interest rate increased to 8%.

$$
\begin{aligned}
PV_+(0.08) - PV_-(0.08) &= \frac{£2\text{ mil}}{1.08^1} + \frac{£14\text{ mil}}{1.08^2} - \left( \frac{£9\text{ mil}}{1.08^3} + \frac{£9\text{ mil}}{1.08^4} \right) \\
&= £94,836.49
\end{aligned}
$$

## Spreadsheet

[03-Immunization.xlsx](../spreadsheets/03-Immunization.xlsx): Calculates NPV, duration, and convexity, for two flows of cash streams: one for assets and one for liabilities. Can edit the continuously compounded rate and the cash flow streams.
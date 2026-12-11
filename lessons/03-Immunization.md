# 1. Immunization

[Back to contents](../README.md)

## Summary

### Immunization
- We say that a sequence of cash flows is **immune to 0-order** if $NPV(r_0) = 0$ for current rate $r_0$ (i.e. it is balanced at $r_0$)
- We say that a sequence of cash flows is **immune to 1-order** if $NPV(r_0) = 0$ and $NPV'(r_0) = 0$
  - In this case, the sequence is currently balanced and small changes to $r$ will not greatly affect the $NPV$
  - $NPV'(r)$ is also called **delta $\Delta$** and $NPV'(r) = 0$ is called **$\Delta$ neutral**
- $NPV''(r)$ is called **gamma $\Gamma$** and $NPV''(r_0) > 0$ is called **long $\Gamma$** while $NPV''(r_0) < 0$ is called **short $\Gamma$**
  - When we are long $\Gamma$ then if $r$ moves a small amount in either direction (increasing or decreasing) $NPV$ will go up in both cases
- We say that a sequence of cash flows is **Reddington immune** IFF...
  - $NPV(r_0) = 0$ (0-order immune)
  - $NPV'(r_0) = 0$ (1-order immune)
  - $NPV''(r_0) > 0$ (long gamma)
- Side note: the term "immunization" is used in actuaries/insurance, while I/B uses the term "hedged"
- Note that Reddington immunity does not depend on the choice of discount factor used


### Assets and Liabilities
- Let us consider the conditions of Reddington immunity from an asset and liability standpoint
- 0-order immunized $\implies NPV_+ (r_0) = NPV_- (r_0)$
- 1-order immunized $\implies NPV'_+ (r_0) = NPV'_-(r_0)$
- Reddington immunized $\implies NPV''_+ (r_0) = NPV''_-(r_0)$



### Duration
- Let us consider a sequence of assets and a sequence of liabilities with continuously compounded rates
  - Assets: $C_1^+, \dots, C_{n_+}^+ > 0$ at times $t_1^+,\dots,t_{n_+}^+$
  - Liabilities: $C_1^-, \dots, C_{n_-}^- > 0$ at times $t_1^-,\dots,t_{n_-}^-$
- WOLOG consider just the assets:
  - $NPV_+(r) = \sum_{i=1}^{n_+} C_i^+ e^{-r \cdot t_i^+}$
  - $NPV'_+(r) = -\sum_{i=1}^{n_+} t_i^+ C_i^+ e^{-r t_i^+}$
- What if we converted the latter sum to some weighted average, with each term being $t_i \times weight_i$?
  - $\implies -\sum_{i=1}^{n_+} t_i^+ \frac{C_i^+ e^{-r t_i^+}}{\sum_{j=1}^{n_+} C_j^+ e^{-rt_j^+}}$
  - Notice how this is $- \frac{NPV_+'(r)}{NPV_+(r)}$ which is called the **effective duration $\nu$**
  - The duration $\tau = \frac{\sum_{i=1}^n t_i C_i D(t_i)}{\sum_{i=1}^n C_i D(t_i)}$ and as we've seen, for continuously compounded rates, $\tau = \nu$
  - This represents the weighted average of times weighted by the PV of the cash flow at the time: it gives some weighted average time
- So for 1-order immunization: if $NPV_+ = NPV_-$ then $NPV'_+ = NPV'_- \iff \tau_+ = \tau_-$


## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[0X-Title.xlsx](../spreadsheets/0X-Title.xlsx): what it
does, which cells to change and what to look at.
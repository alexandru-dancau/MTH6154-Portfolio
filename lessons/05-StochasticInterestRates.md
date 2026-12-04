# 5. Stochastic Interest Rates 

>**In one sentence**: Up until now we have studied interest rates that are known in advance (deterministic); Week 5 treats future interest rates as uncertain (stochastic), modelling them as random variables to calculate the expected value and variance of an investments future value. 

## Summary 

### Fixed Random Rate

The first model consists of a single random interest rate $R$ that applies to the whole term. If a deposit $P$ earns a single random rate $R$ for $n$ years, its value will be $P(1+R)^n$. The important distinction is that $R$ remains constant throughout the investment period but its value is unknown at the start. From this we can say that the expected accumulated value will be: 

$$ {E}[P(1+R)^n]=P{E}[(1+R)^n] $$

Note that using the expected interest rate to calculate the accumulated value is not generally the same as calculating the expected accumulated value, as shown by Jensen's inequality:

$$
PE[(1+R)^n]\geq P(1+E[R])^n
$$

Additionally to work out how spread out the possible accumlated values are we calculate the variance, let $S_n=(1+R)^n$ be the growth factor after $n$ years.

$$
\operatorname{Var}(PS_n)=P^2\left(E[S_n^2]-E[S_n]^2\right)
$$

### Varying Interest Rate 






## My Example 

## Solved Exercises 

## Spreadsheet

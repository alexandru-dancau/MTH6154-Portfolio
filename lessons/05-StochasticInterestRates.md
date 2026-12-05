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

Additionally, to measure how spread out the possible accumulated values are, we calculate the variance. Let $S_n=(1+R)^n$ be the growth factor after $n$ years.

$$\text{Var}(PS_n)=P^2\left(E[S_n^2]-(E[S_n])^2\right)$$

### Varying Interest Rate 

Varying interest rates model allows for interest rates to change year on year. Some key assumptions are that the interest rate $R_i$ is independent, hence one period does not influence the probability distribution of another periods rate. Second assumption is that interest rates $R_i$ are identically distributed meaning that every period follows the same probability distribution. Sometimes these assumptions may not be realisitic in real life but in this course we will use them.

#### Growth of a single deposit

Since interest rates can now vary each year, our calculations will be different. Suppose an initial amount $P$ is being deposited at time zero. Let rate $R_i$ be the random interest rate applicable between time $i$ and $i+1$. The growth factor after $n$ years is given by: 

$$
S_n=(1+R_0)(1+R_1)\cdots(1+R_{n-1})
$$

Therefore the accumulated value of a deposit $P$ after $n$ years is: 

$$
PS_n=P\prod_{i=0}^{n-1}(1+R_i)
$$

The mean (expected) accumulated value of $PS_n$ and variance satisfy the equations:

$$E[PS_n]=P\prod_{i=0}^{n-1}(1+E[R_i])$$

> This assumes that the interest rates are mutually independent

$$\text{Var}(PS_n)=P^2\left(E[S_n^2]-(E[S_n])^2\right)$$

However if interest rates $R_i$ are also identically distributed with common mean $\mu$ and variance $\sigma^2$ then we can write the formulas as:

$$E[PS_n]=P\prod_{i=0}^{n-1}(1+\mu)=P(1+\mu)^n$$

$$\text{Var}(PS_n)=P^2\left(((1+\mu)^2+\sigma^2)^n-(1+\mu)^{2n}\right)$$

> If the variance of the interest rates is zero, the accumulated value is deterministic. Holding the mean interest rate constant, as the variance of the interest rates increases, so does the variance of the accumulated value.

#### Growth of regular deposits

If I deposit $P$ at the start of every year then the investment satisfies the recursive formula $A_n=(A_{n-1}+P_{n-1})(1+R_{n-1})$, with $A_0 = 0$ which means that before the first deposit the accumulated balance is zero. Since the interest rates are i.i.d. with common mean $\mu$ and $A_{n-1}$ depends only on previous rates, the expected accumulated balance is given by: $E[A_n]=(E[A_{n-1}]+P)(1+\mu)$ ($P_{n-1}$ equals $P$ if every deposit is the same amount).

+ $A_n$ = Accumulated value at time $n$, before the next deposit.
+ $P_{n-1}$ = Deposit made at time n-1..
+ $R_{n-1}$ = Interest rate applicable over that year.

### Log-Normal Interest Rates 

A continuous random variable $Y$ is said to be log-normally distributed, written as $Y\sim\text{LogNormal}(\mu,\sigma^2)$, if:

$$
\ln Y\sim\mathcal{N}(\mu,\sigma^2)
$$

>+ An important property is that Y is always positive, since the exponential function is strictly positive, in addition this makes the distribution useful in modelling stock prices.

In the previous sections, we calculated the expectation and variance of the accumulated value without necessarily knowing its entire distribution. The advantage of log-normal is that we can determine the distribution of the growth factor itself. Firstly, we assume that the annual growth factors $1+R_i$ are i.i.d. log-normal random variables.

$$
1+R_i\sim\text{LogNormal}(\mu,\sigma^2)
$$

> Note that here $\mu$ and $\sigma^2$ are the mean and variance of $\ln(1+R_i)$, rather than of $R_i$ itself as in the previous sections.

Since the product of independent log-normal random variables is also log-normally distributed, the growth factor after $n$ years has the distribution:

$$
S_n=\prod_{i=0}^{n-1}(1+R_i)\sim\text{LogNormal}(n\mu,n\sigma^2)
$$

The cumulative distribution function of the growth factor is given by:

$$
P(S_n\leq x)=\Phi\left(\frac{\ln x-n\mu}{\sqrt{n}\sigma}\right)
$$

where $\Phi$ is the cumulative distribution function of the standard normal distribution, with $x>0$ and $\sigma>0$.

This allows us to calculate the probability of an investment reaching a particular target value.



## My Example 

An independent film production company plans to produce a science-fiction short film in four years' time. To fund the visual effects (VFX) and CGI required for the film, the company invests £12,000 today. The visual effects will cost £14,500 in four years' time.

The annual growth factors $1+R_i$ are assumed to be independent and identically distributed, with:

$$
1+R_i\sim\text{LogNormal}(0.04,0.06^2)
$$

**1)** Determine the distribution of the growth factor and the accumulated value of the investment after four years.

**2)** Calculate the probability that the company will accumulate enough money to cover the cost of the visual effects.

**3)** Calculate the median accumulated value and use it to explain your answer to part (b).

**4)** Determine the minimum initial investment required for the company to have a 90% probability of covering the cost of the visual effects after four years. Interpret your result in the context of financial planning.




## Solved Exercises 

## Spreadsheet

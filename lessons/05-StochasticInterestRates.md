# 5. Stochastic Interest Rates 

[&larr; Previous: Bonds](04-Bonds.md) &middot; [Back to contents](../README.md) &middot; [Next: Equities and Derivatives &rarr;](06-EquitiesAndDerivatives.md)
>**In one sentence**: Up until now we have studied interest rates that are known in advance (deterministic); Week 5 treats future interest rates as uncertain (stochastic), modelling them as random variables to calculate the expected value and variance of an investments future value. 

## Summary 

### Fixed Random Rate

The first model in Week 5 consists of a single random interest rate $R$ that applies to the whole term. If a deposit $P$ earns a single random rate $R$ for $n$ years, its value will be $P(1+R)^n$. The important distinction is that $R$ remains constant throughout the investment period but its value is unknown at the start. From this we can say that the expected accumulated value will be: 

$$ {E}[P(1+R)^n]=P{E}[(1+R)^n] $$

Note that using the expected interest rate to calculate the accumulated value is not generally the same as calculating the expected accumulated value, as shown by Jensen's inequality:

$$PE[(1+R)^n]\geq P(1+E[R])^n$$

Additionally, to measure how spread out the possible accumulated values are, we calculate the variance. Let $S_n=(1+R)^n$ be the growth factor after $n$ years.

$$\text{Var}(PS_n)=P^2\left(E[S_n^2]-(E[S_n])^2\right)$$

### Varying Interest Rate 

Varying interest rates model allows for interest rates to change year on year. Some key assumptions are that the interest rates $R_i$ are mutually independent, meaning one period's interest rate does not influence the probability distribution of another periods rate. Second assumption is that interest rates $R_i$ are identically distributed, meaning that every period follows the same probability distribution. Sometimes these assumptions may not be realisitic in real life but in this course we will use them.

#### Growth of a single deposit

Since interest rates can now vary each year, our calculations will be different. Suppose an initial amount $P$ is being deposited at time zero. Let rate $R_i$ be the random interest rate applicable between time $i$ and $i+1$. The growth factor after $n$ years is given by: 

$$S_n=(1+R_0)(1+R_1)\cdots(1+R_{n-1})$$

Therefore the accumulated value of a deposit $P$ after $n$ years is: 

$$PS_n=P\prod_{i=0}^{n-1}(1+R_i)$$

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
+ $P_{n-1}$ = Deposit made at time $n-1$.
+ $R_{n-1}$ = Interest rate applicable over that year.

### Log-Normal Interest Rates 

A continuous random variable $Y$ is said to be log-normally distributed, written as $Y\sim\text{LogNormal}(\mu,\sigma^2)$, if:

$$\ln Y\sim\mathcal{N}(\mu,\sigma^2)$$

>+ An important property is that Y is always positive, since the exponential function is strictly positive. In addition this makes the distribution useful in modelling stock prices.

In the previous sections, we calculated the expectation and variance of the accumulated value without necessarily knowing its entire distribution. The advantage of the log-normal distribution is that we can determine the distribution of the growth factor itself. Firstly, we assume that the annual growth factors $1+R_i$ are i.i.d. log-normal random variables.

$$1+R_i\sim\text{LogNormal}(\mu,\sigma^2)$$

> Note that here $\mu$ and $\sigma^2$ are the mean and variance of $\ln(1+R_i)$, rather than those of $R_i$ itself as in the previous sections.

Since the product of independent log-normal random variables is also log-normally distributed, the growth factor after $n$ years has the distribution:

$$S_n=\prod_{i=0}^{n-1}(1+R_i)\sim\text{LogNormal}(n\mu,n\sigma^2)$$

The cumulative distribution function of the growth factor is given by:

$$P(S_n\leq x)=\Phi\left(\frac{\ln x-n\mu}{\sqrt{n}\sigma}\right)$$

where $\Phi$ is the cumulative distribution function of the standard normal distribution, with $x>0$ and $\sigma>0$.

This allows us to calculate the probability of an investment reaching a particular target value.


## My Example 

An independent film production company plans to produce a science-fiction short film in four years' time. To fund the visual effects (VFX) and CGI required for the film, the company invests £12,000 today. The visual effects will cost £14,500 in four years' time.

The annual growth factors $1+R_i$ are assumed to be independent and identically distributed, with:

$$1+R_i\sim\text{LogNormal}(0.04,0.06^2)$$

**1)** Determine the distribution of the growth factor and the accumulated value of the investment after four years.

**2)** Calculate the probability that the company will accumulate enough money to cover the cost of the visual effects.

**3)** Calculate the median accumulated value and use it to explain your answer to question 2.

**4)** Determine the minimum initial investment required for the company to have a 90% probability of covering the cost of the visual effects after four years. Interpret your result in the context of financial planning.

**Question 1)**

Since the annual growth factors are i.i.d. log-normal random variables, we can apply Theorem 4.8:

$$S_n\sim\text{LogNormal}(n\mu,n\sigma^2)$$

Substituting $n=4$, $\mu=0.04$ and $\sigma=0.06$:

$$S_4\sim\text{LogNormal}(4(0.04),4(0.06^2))$$

$$S_4\sim\text{LogNormal}(0.16,0.0144)$$

Since the initial investment is £12,000, the accumulated value after four years is $A_4=12000S_4$. Therefore:

$$A_4\sim12000\text{LogNormal}(0.16,0.0144)$$

This distribution describes the possible accumulated values of the investment after four years.

**Question 2)**

We want to calculate the probability that the accumulated value is at least £14,500.

$$P(A_4\geq14500)=P(12000S_4\geq14500)$$

Dividing by the initial investment:

$$=P\left(S_4\geq\frac{14500}{12000}\right)$$

Using the cumulative distribution function of the log-normal growth factor:

$$=1-\Phi\left(\frac{\ln(14500/12000)-4(0.04)}{\sqrt{4}(0.06)}\right)$$

$$=1-\Phi(0.2437)$$

$$=1-0.5963=0.4037$$

Therefore, the company has approximately a **40.37% probability** of accumulating enough money to cover the cost of the visual effects.


**Question 3)**

The median $m$ is the value below which 50% of the possible outcomes lie.

$$P(A_4\leq m)=0.5$$

Using the cumulative distribution function:

$$0.5=\Phi\left(\frac{\ln(m/12000)-0.16}{0.12}\right)$$

Since $\Phi(0)=0.5$:

$$\frac{\ln(m/12000)-0.16}{0.12}=0$$

Rearranging:

$$\ln(m/12000)=0.16$$

$$m=12000e^{0.16}$$

Therefore, the median accumulated value is **£14,082.13 (2 d.p.)**.

Since the median is below the required £14,500, the company is more likely to fall short than to cover the cost. This explains why the probability calculated in question 2 is below 50%.

**Question 4)**

Let $P_0$ represent the required initial investment. We want a 90% probability of
accumulating at least £14,500.

$$P(P_0S_4\geq14500)=0.9$$

Equivalently, the probability of falling short must be 10%:

$$P\left(S_4<\frac{14500}{P_0}\right)=0.1$$

Using the cumulative distribution function:

$$\Phi\left(\frac{\ln(14500/P_0)-0.16}{0.12}\right)=0.1$$

Since $\Phi^{-1}(0.1)\approx-1.28155$:

$$\frac{\ln(14500/P_0)-0.16}{0.12}=-1.28155$$

Rearranging:

$$\ln(14500/P_0)=0.16-1.28155(0.12)$$

$$P_0=\frac{14500}{e^{0.16-1.28155(0.12)}}$$

Therefore, the minimum initial investment required is **£14,410.18 (2 d.p.)**.

**Financial interpretation:** To achieve a 90% probability of covering the future cost, the company must initially invest almost the entire £14,500. This demonstrates that despite positive expected growth, uncertainty in interest rates limits how much the company can rely on investment returns. Even with this initial investment, a 10% probability of falling short remains.


## Solved Exercises 

### Exercise 1

The interest rate applicable in one year's time for a one year deposit is modelled by the random variable

```math
R=
\begin{cases}
3\% & \text{with probability } 0.3 \\
3.5\% & \text{with probability } 0.7
\end{cases}
```
<vb>

You place a deposit of £ $P$ in a year's time for one year. Find how much money you will have at the end of the deposit term, and its expected value, under each of the following conventions.

**(a)** $R$ is the continuously compounded rate, so that cash grows by a factor of $\exp(R)$.

**(b)** $R$ is the effective (spot) rate, so that cash grows by a factor of $1+R$.

**Solution part a)**

Since interest is compounded continuously, the accumulated value after one year is $Pe^R$. As the interest rate is random, there are two possible outcomes:

```math
Pe^R=
\begin{cases}
Pe^{0.03}=1.030455P & \text{with probability }0.3\\
Pe^{0.035}=1.035620P & \text{with probability }0.7
\end{cases}
```
<vb>

To calculate the expected accumulated value, we multiply each possible outcome by its corresponding probability and add them together.

$$E[Pe^R]=P(0.3e^{0.03}+0.7e^{0.035}) = 1.034070P$$

Therefore, the expected accumulated value is $1.034070P$, representing an expected growth of approximately 3.407%.

**Solution part b)**

When $R$ is the effective interest rate, the accumulated value after one year is $P(1+R)$.

The two possible accumulated values are:

$$
P(1+R)=
\begin{cases}
1.03P & \text{with probability }0.3\\
1.035P & \text{with probability }0.7
\end{cases}
$$

Using the same weighted average approach as in part (a):

$$E[P(1+R)]=P(0.3(1.03)+0.7(1.035)) = 1.0335P$$

Therefore, the expected growth of the initial deposit is 3.35%, which is slightly lower than under continuous compounding using the same quoted rates.

### Exercise 2

Take the same random interest rate $R$ as in Exercise 1,

```math
R=
\begin{cases}
3\% & \text{with probability } 0.3\\
3.5\% & \text{with probability } 0.7,
\end{cases}
```
<br>

and treat it as a continuously compounded annual rate, so that over one year a deposit grows by the factor $\exp(R)$.

**(a)** Find the expected rate $E[R]$.

**(b)** Find $\exp(E[R])$, the growth factor of your deposit using the expected rate.

**(c)** Find $E[\exp(R)]$, the expected growth factor.

**(d)** Should $E[\exp(R)]$ not be the same as $\exp(E[R])$?

**Solution Part a)**

To find the expected interest rate, we multiply each possible interest rate by its corresponding probability and add them together.

$$E[R]=0.3\times0.03+0.7\times0.035=0.0335$$

Therefore, the expected interest rate is 3.35%.

**Solution Part b)**

Since the interest rate is continuously compounded, we substitute the expected interest rate calculated in part (a) into the exponential function.

$$\exp(E[R])=e^{0.0335}=1.034067$$

The growth factor using the expected interest rate is $1.034067$.

**Solution Part c)**

Unlike in part (b), we first calculate the growth factor for each possible interest rate and then take their weighted average.

$$E[\exp(R)]=0.3e^{0.03}+0.7e^{0.035}$$

$$=1.034070$$

Therefore, the expected growth factor is $1.034070$.

**Solution Part d)**

No, as demonstrated by our answers in parts (b) and (c):

$$E[\exp(R)]>\exp(E[R])$$

This is explained by Jensen's inequality, since the exponential function is strictly convex. Calculating the growth factor using the expected interest rate is not the same as calculating the expected growth factor. Although the difference is small, using the expected interest rate underestimates the expected growth factor.

## Spreadsheet

[Download Week 5 Excel spreadsheet](../spreadsheets/05-StochasticInterestRates.xlsx). For the Week 5 spreadsheet, we simulate 10,000 possible outcomes for a £50,000 investment to see the possible final investment values. Each year's growth factor (1+R) is random and log-normally distributed, meaning the interest rate varies randomly from year to year. Overall, this estimates the chance of reaching the target of £65,000 required to buy a TV production truck. Change the turquoise cells to see how the probability of reaching the target changes. Pressing F9 generates new simulations and updates the histogram. 




# 1. Interest rates

[Back to contents](../README.md) &middot; [Next: Present Value &rarr;](02-PresentValue.md)
>**In one sentence**: £100 today is usually worth more than £100 next year. Understanding compounding, nominal and effective interest rates, how rates change over time, and inflation allows us to compare financial opportunities on a consistent basis and understand the true value of money over time.

## Summary
### Principal, interest rates and compounding

Lets say we borrow an amount $$P$$ $$(Principal)$$, at a **nominal annual innterest rate** $r$. If interest is added once a year, we would have to repay our lender $P(1+r)$ after one year, where $rP$ is the interest charged. The same principle applies when making a deposit, except that we can earn interest rather than pay it.  

### Compounding 
Sometimes interest can be added more than once in a year, this can be **compounded** $n$ times a year, then every $1/n$ of a year I am charged $r/n$ on everything owned so far, including interest already added. 

$$P\left(1+\frac{r}{n}\right)^{n}$$

Some other common cases include: $n=1$ yearly, $n=2$ semi-annual, $n=4$ quartely, $n=12$ monthly, $n=365$ daily. Also after $T$ years $P\left(1+\frac{r}{n}\right)^{nT}$.

### Nominal vs Effective interest rates
Because interest is also earned (or paid) on previously accumulated interest, how often interest is added affects how much money actually grows. Therefore, the **nominal interest rate** (the quoted annual rate) alone can be misleading. To compare interest fairly, we convert them into **effective interest rates**, which measures the actual percentage growth over one year, taking compounding into account.

$$r_{\text{eff}} = \frac{P(1+r/n)^n-P}{P} =\left(1+\frac{r}{n}\right)^{n} - 1$$

Where amount after one year is $P(1+r/n)^n$. The **effective rate** measures the overall effect of interest over one year. This is the number UK lenders publish (APR), to help borrowers understand the true cost of borrowing. 

### Continous Compounding
If interest is compounded infinitely then in the limiting case we have $n \to \infty$.

$$ \lim_{n\to\infty} P\left(1+\frac{r}{n}\right)^n = Pe^r $$

Effective rate for continously-compounded interest: $r_{\text{eff}} = \frac{Pe^r-P}{P} = e^r-1$. Therefore if interest is continously compounded over T years, $P(e^r)^T = Pe^{rT}$. The **doubling time** follows $T = ln(2) / r$.

### Variable interest Rates
Interest rates may change over time, so instead of treating the interest rates as a constant, we express them as a function of time, $r(t)$. This is know as the **instantenous rate** at time t, assuming continous compunding. Over a small time interval $h$, the interest earned is approximately $P(t)r(t)h$, where $P(t)$ is the bank balance at time $t$. Therefore, the bank balance at time $t+h$ is approximately $P(t) + P(t)r(t)h$. This gives us a differential equation $P'(t) = P(t)r(t)$ as h approaches zero and hence,

$$P(t)=P(0)\exp\left(\int_0^t r(u)\,du\right)$$

where $P(0)$ is the inital amount deposited. 
The function $\bar{r}(t)=\frac{1}{t}\int_0^t r(u)\,du$ is the **yield curve**, $\bar{r}(t)$ is defined as the average rate up to time t. The efffective rate now depends on time T, how long you deposited/loaned, and this is equal to $r_{\text{eff}}(T)=e^{\bar{r}(T)}-1$.

### Inflation 
Over time the purchasing power of money decreases due to inflation eroding the value of money, hence pices increasing. So we factor this in through **inflation adjusted interest rate**

$$r_a=\frac{r_{\text{eff}}-r_{\text{inf}}}{1+r_{\text{inf}}}$$

Depending on the question asked, we use the effective annual interest rate ($r_{\text{eff}}$) to calculate the inflation adjusted interest rate. The nominal rate can only be used directly when interest is compounded annualy, since the two rates are then equal.

## My example

A student has £100,000 to deposit for three years and is considering three saving accounts to choose from. 
| Account | Nominal annual rate | Compounding |
|---|---|---|
| A | 4.80% | Annually |
| B | 4.75% | Monthly |
| C | 4.70% | Continuously |

Assuming inflation of 2.9%, caculate: 
1. The **effective annual interest rate** for each account.
2. Total balance at the end of the 3 years. 
3. The **inflation adjusted interest rate** for each account.

#### Question 1

A) $$r_{\text{eff}}= (1+0.048)^1 -1$$ = 4.8000%

B) $$r_{\text{eff}}= \left(1+\frac{0.0475}{12}\right)^{12}-1$$ = 4.8548%

C) $$r_{\text{eff}}= e^{0.047}-1$$ = 4.8122%

#### Question 2

A) $P(1+r)^T=100,000(1+0.048)^3 = £115,102.26$

B) $P\left(1+\frac{r}{n}\right)^{nT}=100,000\left(1+\frac{0.0475}{12}\right)^{36} = £115,282.88$

C) $Pe^{rT}=100,000e^{0.047\times3} = £115,142.46$


#### Question 3 

A) $r_a=\frac{0.048-0.029}{1+0.029}\approx1.8465\$%

B) $r_a=\frac{0.04854788-0.029}{1+0.029}\approx1.8997\$%

C) $r_a=\frac{0.04812201-0.029}{1+0.029}\approx1.8583\$%

Despite Account A offering the highest nominal interest rate, Account B provides the highest effective interest rate and accumulated balance after three years, earning an additional £180.62 compared to Account A. All three accounts have positive inflation-adjusted interest rates, meaning the purchasing power of the student's savings increases over time. This example demonstrates why comparing nominal interest rates alone can be misleading and highlights the importance of accounting for both compounding frequency and inflation.

## Solved exercises

### Exercise 3 
Suppose $P$ is deposited in a bank account with interest continuously compounded at rate $r(t)$.

Write down an expression, in terms of $r(t)$, for:

(a) The yield curve $\bar{r}(t)$.

$$\bar{r}(t) = \frac{1}{t}\int_0^t r(s)\,ds$$

The yield curve represents the average instatenous interest rate between time (0,t).       

(b) The bank balance at time $t$.

Using the yield curve, the accumulated bank balance at time $t$ is:

$$P(t)=Pe^{\bar{r}(t)t}=P\exp\left(\int_0^t r(s)\,ds\right)$$

where $P$ is the initial amount deposited.

### Exercise 6 
Credit card company A charges a $23.4%$ nominal rate compounded daily, credit card company B charges a $23.5%$ nominal rate compounded monthly, and credit card company C charges a $24.2%$ nominal rate compounded annually. Which company offers the best deal?

**Company A — Daily compounding**

$$r_{\text{eff}}=\left(1+\frac{0.234}{365}\right)^{365}-1= 26.4\\%$$

**Company B — Monthly compounding**

$$r_{\text{eff}}=\left(1+\frac{0.235}{12}\right)^{12}-1= 26.2\\%$$

**Company C — Annual compounding**

$$r_{\text{eff}}=(1+0.242)-1=24.2\\%$$

>Therefore Company C offers the best credit card since it has the lowest effective interest rate.

## Spreadsheet

[Download Week 1 Excel spreadsheet](../spreadsheets/01-InterestRates.xlsx). In the first tab of this spreadsheet (Accounts), we compare three savings accounts which have different compounding frequencies and we see how the effective rates, real rates, and the final balances change with different cell inputs. For the second worksheet (Growth), we have a graph showcasing the investment growth of a principal amount over a period of twenty years and showing how it grows with different interest and compounding methods. The turquoise cells can be changed in both worksheets.

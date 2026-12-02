# 3. Immunisation

>**In one sentence**: If an individual or organization expects payments coming in (assets) and payments going out (liabilities) in the future, a change in interest rate changes what both are worth today (PV); Week 3 shows how to arrange your cashflows of assets and liabilities so that when the rates move, both sides change together and you never end up worse off - a strategy called **Redington Immunisation**. 

## Summary 

### Interest Rate Risk 

The Present Value of a cash flow stream varies as the interest rate $r$ changes. To analyse this relationship, we express present value as a function of interest rate. 

$$
V(r)=\sum_{i=1}^{m}C_iD(t_i;r)
$$

+ $V(r)$ is the present value of the cash flow stream
+ $C_(i)$ is the amount of the cash flow at time i.
+ $D(t_i;r)$ is the discount factor for time t_i at interest rate r
+ m is the total number of cashflows

This means that when interest rates rise, the present values of both assets and liabilities fall, assuming fixed positive payment amounts. However this introduces the fact that they can fall by different amounts. If the value of assets falls more than the liabilities, the individual’s net financial position worsens. Reducing this risk is called **hedging**. To measure how sensitive present values are to changes in interest rates we introduce **duration** and **convexity**. 

### Effective duration and duration 

**Effective Duration** measures how sensitive the present value of a cash flow stream is to changes in interest rates. The slope $V'(r)$ tells us how fast $V$ changes. Dividing by $V(r)$ we standardise $V'(r)$ to remove the monetary units so we measure the relative change in present value. 

$$
\nu=-\frac{V'(r)}{V(r)}
$$

The minus sign is included to counteract the negative derivative of present value, ensuring that effective duration is positive for a positive cash flow stream.

#### Duration 

$$
\tau=\frac{\sum_{i=1}^{m}t_iC_iD(t_i)}
{\sum_{i=1}^{m}C_iD(t_i)}
$$

**Duration** is the average time it takes to receive future cash flows measured in years, weighted by their present values. Their respective weights are given by $w_i=C_iD(t_i)$, which represents the present values of each payment. For positive cash flows, all weights are positive, so the duration lies between the first and last payment dates. Duration ($\tau$) and effective duration ($\nu$) are equal when interest is continuously compounded ($\tau=\nu$). However, their relationship depends on the compounding method:

- Annual compounding 

$$\nu=\frac{\tau}{1+r}$$ 

- $n$ times per year 

$$\nu=\frac{\tau}{1+r/n}$$ 

Therefore a longer duration means greater sensitivity to changes in interest rates as payments further into the future are affected by discounting over a longer period. 

### Convexity: the second order correction 

The main takeaway is that convexity improves our approximation of how present value changes with interest rates, because it captures the curvature (changes in slope) that duration alone misses, since duration only gives a linear approximation.

$$
c=\frac{V''(r)}{V(r)}
$$

$V''(r)$ is the second derivative of the present value with respect to the interest rate, measuring how the slope changes. Dividing by V(r) removes the monetary units, allowing us to measure convexity relative to PV. Therefore by including convexity, we obtain a more accurate approximation of present value following a small change in interest rates:

$$
V(r+\epsilon)\approx V(r)\left(1-\nu\epsilon+\frac{1}{2}c\epsilon^2\right)
$$

Where:

- $\epsilon$ is the change in interest rate.
- $\nu\epsilon$ is the first-order correction (effective duration).
- $\frac{1}{2}c\epsilon^2$ is the second-order correction (convexity).

When interest is continuously compounded we have: 

$$
c=\frac{\sum_{i=1}^{m}t_i^2C_iD(t_i)}
{\sum_{i=1}^{m}C_iD(t_i)}
$$

When interest is annually compounded:

$$
c=\frac{1}{(1+r)^2}
\frac{\sum_{i=1}^{m}t_i(t_i+1)C_iD(t_i)}
{\sum_{i=1}^{m}C_iD(t_i)}
$$

When interest is compounded n times per year: 

$$
c=\frac{1}{(1+r/n)^2}\frac{\sum_{i=1}^{m}t_i(t_i+1/n)C_iD(t_i)}{\sum_{i=1}^{m}C_iD(t_i)}
$$

#### Redington Immunisation 

**Redington Immunisation** is a risk management technique that involves structuring assets and liabilities to protect  a company's net financial position against small fluctuations in interest rates. 

To achieve Redington Immunisation three conditions must hold: 

| Condition | Formula | Description |
|---|---|---|
| Zero-order immunisation | $V_A(r_0)=V_L(r_0)$ | The present value of assets must equal the present value of liabilities at the current interest rate. |
| First-order immunisation | $\nu_A=\nu_L$ | The effective durations (or equv, the durations) of assets and liabilities must be equal, so they have the same sensitivity to small changes in interest rates. |
| Convexity condition | $c_A\geq c_L$ | The convexity of assets must be greater than or equal to that of liabilities, providing second-order protection against interest rate changes. |

Once all three conditions are met the net present value following a small change in interest rate can be approximated by: $V(r_0+\epsilon)\approx\frac{1}{2}V_A(r_0)(c_A-c_L)\epsilon^2$.

The final takeaway is that Redington immunisation only protects a financial position against small changes in interest rates, assuming a single rate applies to all maturities. It does not necessarily protect against large interest rate fluctuations or non-parallel movements in the yield curve (built from instantaneous rates). Furthermore, as the conditions only hold at today’s rate $r_0$, the position must be rebalanced as rates move. 

## My Example 

A Formula 1 team is planning to build a new wind tunnel to improve the aerodynamic performance of its racing cars. The team has a contractual obligation to pay £10 million in six years' time for the facility.

To protect its financial position against interest rate fluctuations, the team invests in two **zero-coupon bonds** (asset that pays a fixed amount at maturity without making any intermediate interest payments):

| Asset | Maturity | Payment at maturity |
|---|---|---|
| Bond A | 3 years | $X$ |
| Bond B | 10 years | $Y$ |

Assuming an interest rate of 4% per annum, compounded continuously: 

1. Calculate the present value and duration of the liability.

2. Determine the values of $X$ and $Y$ required to achieve zero-order and first-order immunisation.

3. Calculate the convexity of the assets and liability to determine whether Redington immunisation is achieved.

4. Calculate the team's net financial position (PV of assets minus PV of liability) if the interest rate increases to 5% or decreases to 3%, keeping the bond payments fixed. Comment on your results.




## Solved Exercises 

## Spreadsheet

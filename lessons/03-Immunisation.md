# 3. Immunisation

[&larr; Previous: Present Value](02-PresentValue.md) &middot; [Back to contents](../README.md) &middot; [Next: Bonds &rarr;](04-Bonds.md)
>**In one sentence**: If an individual or organization expects payments coming in (assets) and payments going out (liabilities) in the future, a change in interest rate changes what both are worth today (PV); Week 3 shows how to arrange your cashflows of assets and liabilities so that when the rates move, both sides change together and small rate changes don't leave you worse off - a strategy called **Redington Immunisation**. 

## Summary 

### Interest Rate Risk 

The Present Value of a cash flow stream varies as the interest rate $r$ changes. To analyse this relationship, we express present value as a function of interest rate. 

$$V(r)=\sum_{i=1}^{m}C_iD(t_i;r)$$

+ $V(r)$ is the present value of the cash flow stream
+ $C_i$ is the amount of the cash flow at time i.
+ $D(t_i;r)$ is the discount factor for time t_i at interest rate r
+ m is the total number of cashflows

This means that when interest rates rise, the present values of both assets and liabilities fall, assuming fixed positive payment amounts. However this introduces the fact that they can fall by different amounts. If the value of assets falls more than the liabilities, the individual’s net financial position worsens. Reducing this risk is called **hedging**. To measure how sensitive present values are to changes in interest rates we introduce **duration** and **convexity**. 

### Effective duration and duration 

**Effective Duration** measures how sensitive the present value of a cash flow stream is to changes in interest rates. The slope $V'(r)$ tells us how fast $V$ changes. Dividing by $V(r)$ we standardise $V'(r)$ to remove the monetary units so we measure the relative change in present value. 

$$\nu=-\frac{V'(r)}{V(r)}$$

The minus sign is included to counteract the negative derivative of present value, ensuring that effective duration is positive for a positive cash flow stream.

#### Duration 

$$\tau=\frac{\sum_{i=1}^{m}t_iC_iD(t_i)}{\sum_{i=1}^{m}C_iD(t_i)}$$

**Duration** is the average time it takes to receive future cash flows measured in years, weighted by their present values. Their respective weights are given by $w_i=C_iD(t_i)$, which represents the present values of each payment. For positive cash flows, all weights are positive, so the duration lies between the first and last payment dates. Duration ($\tau$) and effective duration ($\nu$) are equal when interest is continuously compounded ($\tau=\nu$). However, their relationship depends on the compounding method:

- Annual compounding 

$$\nu=\frac{\tau}{1+r}$$ 

- $n$ times per year 

$$\nu=\frac{\tau}{1+r/n}$$ 

Therefore a longer duration means greater sensitivity to changes in interest rates as payments further into the future are affected by discounting over a longer period. 

### Convexity: the second order correction 

The main takeaway is that convexity improves our approximation of how present value changes with interest rates, because it captures the curvature (changes in slope) that duration alone misses, since duration only gives a linear approximation.

$$c=\frac{V''(r)}{V(r)}$$

$V''(r)$ is the second derivative of the present value with respect to the interest rate, measuring how the slope changes. Dividing by V(r) removes the monetary units, allowing us to measure convexity relative to PV. Therefore by including convexity, we obtain a more accurate approximation of present value following a small change in interest rates:

$$V(r+\epsilon)\approx V(r)\left(1-\nu\epsilon+\frac{1}{2}c\epsilon^2\right)$$

Where:

- $\epsilon$ is the change in interest rate.
- $\nu\epsilon$ is the first-order correction (effective duration).
- $\frac{1}{2}c\epsilon^2$ is the second-order correction (convexity).

When interest is continuously compounded we have: 

$$c=\frac{\sum_{i=1}^{m}t_i^2C_iD(t_i)}{\sum_{i=1}^{m}C_iD(t_i)}$$

When interest is annually compounded:

$$c=\frac{1}{(1+r)^2}\frac{\sum_{i=1}^{m}t_i(t_i+1)C_iD(t_i)}{\sum_{i=1}^{m}C_iD(t_i)}$$

When interest is compounded n times per year: 

$$c=\frac{1}{(1+r/n)^2}\frac{\sum_{i=1}^{m}t_i(t_i+1/n)C_iD(t_i)}{\sum_{i=1}^{m}C_iD(t_i)}$$

#### Redington Immunisation 

**Redington Immunisation** is a risk management technique that involves structuring assets and liabilities to protect  a company's net financial position against small fluctuations in interest rates. 

To achieve Redington Immunisation three conditions must hold: 

| Condition | Formula | Definition |
|---|---|---|
| Zero-order immunisation | $V_A(r_0)=V_L(r_0)$ | The present value of assets and liabilities are equal.|
| First-order immunisation | $\nu_A=\nu_L$ | The effective durations (or equivalently, the durations) of assets and liabilities must be equal.|
| Convexity condition | $c_A\geq c_L$ | The convexity of assets must be greater than or equal to that of liabilities.|

Once all three conditions are met the net present value following a small change in interest rate can be approximated by: $V(r_0+\epsilon)\approx\frac{1}{2}V_A(r_0)(c_A-c_L)\epsilon^2$.

The final takeaway is that Redington immunisation only protects a financial position against small changes in interest rates, assuming a single rate applies to all maturities. It does not necessarily protect against large interest rate fluctuations or non-parallel movements in the yield curve (built from instantaneous rates). Furthermore, as the conditions only hold at today’s rate $r_0$, the position must be rebalanced as rates move. 

## My Example 

A Formula 1 team is planning to build a new wind tunnel to improve the aerodynamic performance of its racing cars. The team has to pay £10 million in six years' time for the facility. In order to protect itself against interest rate fluctuations, the team invests in two **zero-coupon bonds** (bonds that pay a fixed amount at maturity without any coupon payments):

| Asset | Maturity | Payment at maturity |
|---|---|---|
| Bond A | 3 years | $X$ |
| Bond B | 10 years | $Y$ |

Assuming an interest rate of 4% per annum, compounded continuously: 

1. Calculate the present value and duration of the liability.

2. Determine the values of $X$ and $Y$ required to achieve zero-order and first-order immunisation.

3. Calculate the convexity of the assets and liability to determine whether Redington immunisation is achieved.

4. Calculate the team's net financial position (PV of assets minus PV of liability) if the interest rate increases to 5% or decreases to 3%, keeping the bond payments fixed.

#### 1. Present value and duration of the liability

Since interest is continuously compounded, we use the present value formula:

$$V_L(r)=Le^{-rt}$$

Plugging in our values:

$$V_L(0.04)=10000000e^{-0.04(6)}$$

$$V_L(0.04)=7866278.61$$

Present value of the liability is **£7,866,278.61**.

Since the liability consists of a single payment in six years' time, its duration is simply:

$$\tau_L=6$$

Under continuous compounding, duration and effective duration are equal:

$$\nu_L=\tau_L=6$$

#### 2. Zero-order and first-order immunisation

**Zero-order immunisation**

To achieve zero-order immunisation, the present value of the assets must equal the present value of the liability.

$$V_A(r_0)=V_L(r_0)$$

Discounting the payments from both zero-coupon bonds:

$$Xe^{-0.04(3)}+Ye^{-0.04(10)}=10000000e^{-0.04(6)}$$

Simplifying gives:

$$Xe^{-0.12}+Ye^{-0.40}=7866278.61$$

**First-order immunisation**

To achieve first-order immunisation, the durations of the assets and liability must also be equal.

$$\tau_A=\tau_L$$

Using the duration formula:

$$\frac{3Xe^{-0.12}+10Ye^{-0.40}}{Xe^{-0.12}+Ye^{-0.40}}=6$$

Since we already know the present value of the assets from zero-order immunisation:

$$3Xe^{-0.12}+10Ye^{-0.40}=6(7866278.61)$$

We now have two simultaneous equations:

$$Xe^{-0.12}+Ye^{-0.40}=7866278.61$$

$$3Xe^{-0.12}+10Ye^{-0.40}=47197671.66$$

Solving:

$$X=5068116.78$$

$$Y=5029332.30$$

Therefore, the required payments at maturity are:

| Asset | Payment at maturity |
|---|---:|
| Bond A | £5,068,116.78 |
| Bond B | £5,029,332.30 |

These payments ensure that both zero-order and first-order immunisation are achieved.

#### 3. Convexity and Redington immunisation

The final condition for Redington immunisation requires the convexity of the assets to be greater than or equal to the convexity of the liability.

$$c_A\geq c_L$$

Since interest is continuously compounded, we use:

$$c=\frac{\sum_{i=1}^{m}t_i^2C_iD(t_i)}{\sum_{i=1}^{m}C_iD(t_i)}$$

**Convexity of the liability**

$$c_L=\frac{6^2(10000000)e^{-0.24}}{10000000e^{-0.24}}$$

$$c_L=36$$

**Convexity of the assets**

$$c_A=\frac{3^2Xe^{-0.12}+10^2Ye^{-0.40}}{Xe^{-0.12}+Ye^{-0.40}}$$

Substituting the calculated values of $X$ and $Y$:

$$c_A=48$$

Comparing the two convexities:

$$48>36$$

Since the convexity of the assets is greater than that of the liability, all three conditions are satisfied.

Therefore, we have **Redington immunisation**.

#### 4. Effect of changes in interest rates (Immunisation)

To see how movements in interest rates affect the team's financial position, we calculate the net present value of the assets and liability at different interest rates, keeping the bond payments fixed.

$$V(r)=V_A(r)-V_L(r)$$

**Interest rate increases to 5%**

$$V_A(0.05)=Xe^{-0.05(3)}+Ye^{-0.05(10)}$$

$$V_A(0.05)=7412612.78$$

$$V_L(0.05)=10000000e^{-0.05(6)}$$

$$V_L(0.05)=7408182.21$$

Therefore:

$$V(0.05)=7412612.78-7408182.21$$

$$V(0.05)=4430.57$$

The team has a positive net financial position of **£4,430.57**.

**Interest rate decreases to 3%**

$$V_A(0.03)=Xe^{-0.03(3)}+Ye^{-0.03(10)}$$

$$V_A(0.03)=8357730.99$$

$$V_L(0.03)=10000000e^{-0.03(6)}$$

$$V_L(0.03)=8352702.11$$

Using unrounded values:

$$V(0.03)=5028.87$$

From this example, we see how immunisation protects the team's net financial position against small changes in interest rates, because when the interest rate decreases to 3%, the team has a positive net financial position of **£5,028.87**, and when rates increase to 5% the position remains positive at **£4,430.57**.

**Summary of results**

| Interest rate | PV of assets | PV of liability | Net financial position |
|---|---:|---:|---:|
| 3% | £8,357,730.99 | £8,352,702.11 | £5,028.87 |
| 4% | £7,866,278.61 | £7,866,278.61 | £0.00 |
| 5% | £7,412,612.78 | £7,408,182.21 | £4,430.57 |

## Solved Exercises 

### Exercise 2

Suppose the nominal interest rate is 4% and is continuously compounded. Compute the:

- Present value
- Duration
- Effective duration
- Convexity

of the following cash flow streams.

#### (a) An investment that pays £1,000 at the end of year 2 and £500 at the end of year 3.

**Present Value**

Since interest is continuously compounded, we use the 
discount factor $D(t)=e^{-rt}$.

$$V(r)=\sum_{i=1}^{m}C_ie^{-rt_i}$$

Substituting our values:

$$V(0.04)=1000e^{-0.04(2)}+500e^{-0.04(3)}$$

$$V(0.04)=1366.58$$

Therefore, the present value is **£1,370**.

**Duration**

$$\tau=\frac{\sum_{i=1}^{m}t_iC_iD(t_i)}{\sum_{i=1}^{m}C_iD(t_i)}$$

Substituting our values:

$$\tau=\frac{2(1000)e^{-0.08}+3(500)e^{-0.12}}{1000e^{-0.08}+500e^{-0.12}}$$

$$\tau=2.32(2dp)$$

Therefore, the duration is approximately **2.32 years**.

**Effective Duration**

Under continuous compounding, duration and effective duration are equal.

$$\nu=\tau=2.32(2dp)$$

**Convexity**

Using the convexity formula for continuous compounding:

$$c=\frac{\sum_{i=1}^{m}t_i^2C_iD(t_i)}{\sum_{i=1}^{m}C_iD(t_i)}$$

$$c=\frac{2^2(1000)e^{-0.08}+3^2(500)e^{-0.12}}{1000e^{-0.08}+500e^{-0.12}}$$

$$c=5.62(2dp)$$

#### (b) A liability that requires you to pay £1,500 at the end of years 3 and 4.

**Present Value**

$$V_L(0.04)=1500e^{-0.04(3)}+1500e^{-0.04(4)}$$

$$V_L(0.04)=2608.60$$

Therefore, the PV of the liability is **£2,610**.

**Duration**

$$\tau_L=\frac{3(1500)e^{-0.12}+4(1500)e^{-0.16}}{1500e^{-0.12}+1500e^{-0.16}}$$

$$\tau_L=3.49 $$

Therefore, the duration is approximately **3.49 years**.

**Effective Duration** (Countinously compounded so equal to duration)

$$\nu_L=\tau_L=3.49 (2dp)$$

**Convexity**

$$c_L=\frac{3^2(1500)e^{-0.12}+4^2(1500)e^{-0.16}}{1500e^{-0.12}+1500e^{-0.16}}$$

$$c_L=12.43 (2dp)$$

### Exercise 5

Suppose that a company has assets that pay £2 million in one year's time and £14 million in two years' time, and liabilities of £9 million due in three years' and four years' time. Assume the nominal interest rate is 7.54%.

| Year | Assets | Liabilities |
|---|---:|---:|
| 1 | £2,000,000 | £0 |
| 2 | £14,000,000 | £0 |
| 3 | £0 | £9,000,000 |
| 4 | £0 | £9,000,000 |

#### (a) Verify that the present values of the assets and liabilities of the company are equal to three significant figures.

Assuming annual compounding, the discount factor is:

$$D(t)=\frac{1}{(1+r)^t}$$

**Present value of assets**

$$V_A(0.0754)=\frac{2000000}{1.0754}+\frac{14000000}{(1.0754)^2}$$

$$V_A(0.0754)=13,965,419.15$$

**Present value of liabilities**

$$V_L(0.0754)=\frac{9000000}{(1.0754)^3}+\frac{9000000}{(1.0754)^4}$$

$$V_L(0.0754)=13,965,747.74$$

To 3sf, both assets and liabilities PV are equal (zero-order immunisation) to £14.0 million.

$$V_A(r_0)=V_L(r_0)$$

#### (b) Approximately estimate the durations of the assets and liabilities and determine whether first-order immunised? What would happen to this company if rates unpredictably varied a bit.

Duration is the weighted average of payement times and indicates how sensitive PV is to changes in interest rates. The Duration of assets lies between years 1 and 2, while the liabilities between 3 and 4. Since their durations are unequal, first order immunisation is not achieved. Therefore the longer duration of the liabilities (3-4 years) means their PV falls more than that of the assets when interest rates rises, creating a positive net profit for the company. A decrease would have the opposite effect.  

#### (c) Determine the profit or loss if the interest rate increases to 8%.

**Present value of assets**

$$V_A(0.08)=\frac{2000000}{1.08}+\frac{14000000}{(1.08)^2}$$

$$V_A(0.08)=13,854,595.34$$

**Present value of liabilities**

$$V_L(0.08)=\frac{9000000}{(1.08)^3}+\frac{9000000}{(1.08)^4}$$

$$V_L(0.08)=13,759,758.84$$

The new net financial position is:

$$V(0.08)=V_A(0.08)-V_L(0.08)$$

Using unrounded values:

$$V(0.08)=94836.49$$

This shows that the company has an approximate profit of **£94,836.49** following the increase in interest rate. 

## Spreadsheet

[Download Week 3 Excel spreadsheet](../spreadsheets/03-Immunisation.xlsx). In the first tab of Week 3 (Bond plan), we carry on with the same theme of the wrestling promotion example used earlier but now calculate how much to invest to achieve Redington Immunisation and fund the £500,000 liability while protecting against small changes in interest rates. For tab 2 (Checks), we check whether the three conditions of Redington Immunisation are satisfied and also include a graph showing the surplus at different interest rates. The turquoise cells in the first worksheet can be changed.





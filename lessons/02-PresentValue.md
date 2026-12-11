# 2. Present Value

[&larr; Previous: Interest Rates](01-InterestRates.md) &middot; [Back to contents](../README.md) &middot; [Next: Immunisation &rarr;](03-Immunisation.md)
>**In one sentence**: Present values is a key topic in our studies it allows us to express future payements(cashflows) in todays money, enabling us to compare cash flows occuring at different times and determine whether financial investments are benefitial.

## Summary 
### Present Value and Cashflows: 
**Cash Flow**= This is a payement received or made at a particular point in time, whereas a **cash flow stream** is a sequence of payements (for instance twice per year).

**Present Value** of a single future payement $V$ is defined by 

$$PV(V)= \frac{V}{(1+r)^t}$$

+ $t$ is the number of years until payement is received

+ $r$ is the annual interest rate (assuming compounded annually)

+ $V$ is the amount received in the future  

$$PV(V)= \frac{V}{\left(1+\frac{r}{n}\right)^{nt}}$$

This represents the present value of a single future payement received in t years, where interest is compounded n times per year, denoted by $n/t$. 

**PV of a cash-flow stream**: Same idea applies but now we have a **stream of cashflows** (many future payements) we receive not just one single future payement. 

$$ PV=\sum_{i=1}^{n}\frac{a_i}{(1+r)^i} $$

+ $a_i$ is the payement received at the end of each year i. 

+ r is the annual interest rate assuming its compounded annually.

+ n is the total amounts of payements
 
### Perpetuities
A **Perpetuity** pays its owner an amount $a>0$ at the end of every year indefinitely which means that the sequence of payements continues forever.

$$ PV(a)=\sum_{i=1}^{\infty}\frac{a}{(1+r)^i} $$
$$ \boxed{PV(a)=\frac{a}{r}} $$

As we can see using the infinite sum of a gemoetric series we get the Present value of a **perpetuity** $\boxed{PV(a)=\frac{a}{r}}$. One key thing to note is that even though pereptuities last forever their present value can still be finite due to future payements are worth less today. 

### Discount Factors

This allows us to simplify our calulation when writing the Present Value of a cash flow stream using a **discount factor $(D(T))$**. 

| Coumpounding method | Discount factor |
|---|---|
| Annually | $D(T)=\frac{1}{(1+r)^T}$ |
| $n$ times per year | $D(T)=\left(1+\frac{r}{n}\right)^{-nT}$ |
| Continuously | $D(T)=e^{-rT}$ |
| Variable (instantaneous) interest rates | $D(T)=e^{-\bar{r}(T)T}$ |
| Using the effective rate | $D(T)=\frac{1}{(1+r_{\text{eff}})^T}$ |

If a cash-flow stream consists of payements $a1,a2,...,an$ occuring at different times $t1,t2,...tn$, we can calculate their total present value by $PV=\sum_{i=1}^{n}D(t_i)a_i$.


### Balancing present values 

This topic introduces an important practical application of present values in financial mathematics. It highlights the fact that Present value of assets and liabilities should be equal. Assets: is cash flows that is incoming and Liabilities: is cash flows that is outgoing.

$$ PV(A)= PV(L) $$

This is particularly useful when calculating how much we need to borrow, repay or save to meet future financial commitments.  

### Rates of Return and IRR 

Suppose we have an investment of $P$ after T years it becomes $P_{final}$. We can then measure the quality of this investment by three different methods: calculate the **rate of return** of this investment, **Return**, **Profit**.  

| Measure | Formula |
|---|---|
| Return(final) | $P_{final}$ |
| Profit | $P_{final} - P$ |
| Rate of Return | $R=\frac{P_{final}-P}{P}$ |
| Annualised rate of return | $\bar{r}=\frac{R}{T}$ |

The one thing that the Rate of Return doesnt account for is how much time it took for the investment to accrue its value, therefore we can use Annualised rate of return to figure the returns in a year but a more standardised result is the **equivalent effective interest rate**.

$$
r=\left(\frac{P_{\text{final}}}{P}\right)^{1/T}-1
$$

This allows for fairer comparisons between investments by accounting for compounding. When an investment pays back in several instalments $a_i$ at times $t_i$, the **internal rate of return** helps us track the performance. 

$$P=\sum_{i=1}^{n}\frac{a_i}{(1+r)^{t_i}}$$

+ $P$ is the initial investment
+ $a_i$ is the ith payment received.
+ $t_i$ is the time in years at which the payment is received.
+ $n$ is the total number of payments.
+ $r$ is the internal rate of return (IRR) that satisfies the equation.

This tells us the effective interest rate at which the PV of the future cashflows equals the initial investment. An investment is worthwhile if the IRR exceeds the base market rate (effective interest rate).

## My Example 

A fast food chicken shop is considering purchasing a new machine for £20,000. The machine is expected to generate the following net cash flows over two years:

| Year | Cash flow |
|---|---|
| 0 | -£20,000 |
| 1 | £15,000 |
| 2 | £13,000 |

Assuming an effective market interest rate of 5%:

1. Calculate the present value (PV) of the future cash flows 
   and the net present value (NPV).
2. Calculate the internal rate of return (IRR).
3. Determine whether the investment is worthwhile.

#### 1.(PV) and (NPV)

$$PV=\sum_{i=1}^{n}\frac{a_i}{(1+r)^{t_i}}$$

Substituting our values:

$$PV=\frac{15000}{1.05}+\frac{13000}{(1.05)^2}$$

$$PV\approx 26077.10$$

Therefore, the present value of the future cash flows is £26,077.10.

To calculate the NPV, we subtract the initial investment from the present value of the future cash flows.

$$NPV=PV-P$$

$$NPV=26077.10-20000$$


$$NPV=6077.10$$

Therefore, the net present value is £6,077.10.

#### 2. Internal rate of return (IRR)

To calculate the IRR, we need to find the interest rate at which the present value of the future cash flows equals the initial investment.

$$20000=\frac{15000}{1+r}+\frac{13000}{(1+r)^2}$$

Rearraging and simplifying gives:

$$20r^2+25r-8=0$$

Solving:

$$r=\frac{-25\pm\sqrt{25^2-4(20)(-8)}}{2(20)}$$

$$r=\frac{-25\pm\sqrt{1265}}{40}$$

This gives us two solutions:

$$r\approx0.26417 \quad \text{or} \quad r\approx-1.51417$$

We discard the negative solution since the effective interest rate must be $r>-1$ and so -151.42% is below -100%. Therefore, the IRR is approximately **26.42%**.

#### 3. Is the investment worthwhile?

Since the NPV is positive and the IRR exceeds the effective market interest rate of 5%, the investment is considered worthwhile under the given assumptions.

## Solved Exercises 

### Exercise 1
Calculate the internal rate of return of an investment that, for an initial £1,000, gives payments of £500 at the end of the second year and £750 at the end of the fourth year.

**Remark:** In general you cannot find the IRR with a closed formula, but in this case you can.

Using the IRR equation:

$$P=\sum_{i=1}^{n}\frac{a_i}{(1+r)^{t_i}}$$

Substituting the initial investment and future cash flows:

$$1000=\frac{500}{(1+r)^2}+\frac{750}{(1+r)^4}$$

Let $x=(1+r)^2$. Therefore:

$$1000=\frac{500}{x}+\frac{750}{x^2}$$

Simplifying and rearranging gives:

$$x^2-0.5x-0.75=0$$

Using the quadratic formula:

$$x\approx-0.651388 \quad \text{or} \quad x\approx1.151388$$

Since $x=(1+r)^2>0$, we reject the negative solution.

Substituting back:

$$(1+r)^2=1.151388$$


$$r=\sqrt{1.151388}-1$$

Therefore, the **IRR is approximately 7.30%**.

### Exercise 4
A perpetuity pay £2500 every year. The effective annual interest rate is 4%. Calculate its Present Value if:

a) the first payement is in one years time. 
b) the first payement is today.
c) the first payement is in 10 years.

#### a)
The Present Value of A perpetuity is $C/r$ as there is infinite payements.

$$PV=\frac{C}{r}=\frac{2500}{0.04}=62500$$

Therefore, the present value is **£62,500**.

#### b)
 Since the first payment is today $(t=0)$ so we already have £2500 therefore the present value is: 

 $$PV = 2,500+62,5000 = £65,000$$

#### c)
The first payment of the perpetuity is in year 10, followed by another 2500 every year. 

The perpetuity formula assumes the first payment is received one year after the valuation date. Therefore, since payments begin in year 10, we first calculate the value of the perpetuity in year 9:

$$V_9=\frac{2500}{0.04}=62500$$

To find what this amount is worth today, we discount 
it back 9 years using the present value formula:

$$PV=\frac{62500}{(1.04)^9}\approx43911.67$$

Therefore, the present value is **£43,911.67**.

## Spreadsheet

[Download Week 2 Excel spreadsheet](../spreadsheets/02-PresentValue.xlsx). For Week 2, the spreadsheet calculates the present value of future cash flows, NPV, and IRR in order to determine if an investment made by a wrestling promotion is worthwhile. The turquoise cells can be changed to see the effects on the results and graph. 





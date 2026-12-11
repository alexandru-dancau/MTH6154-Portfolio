# 6. Equities and Derivatives

[&larr; Previous: Stochastic Interest Rates](05-StochasticInterestRates.md) &middot; [Back to contents](../README.md) 
>**In one sentence**: In previous chapters, we considered fixed-income securities; Week 6 introduces equities and derivatives, whose values depend on market fluctuations, and explores how derivatives can be used to manage finnancial risk and how fair prices are determined.

## Summary 

### Shares

The fundamental financial instrument within the equity asset class is the **share** (stock), which represents a unit of ownership in a company. Shares in publicly listed companies are typically traded on stock exchanges such as the NYSE or the LSE. Since the future price of a share is uncertain, equity analysts attempt to forecast it by analysing a company's fundamentals, such as its earnings and financial health. However, the no-arbitrage pricing approach studied in this module does not rely on such forecasts. Furthermore, shareholders may benefit from receiving **dividends**,  which are cash payments made by the company to its shareholders. For simplicity, however, we assume  the shares pay no dividends. 

We make the following assumptions when trading shares:

1. Investors can buy and sell shares in any quantity, including fractional shares, at any time without incurring transaction costs.
2. Investors can borrow shares and sell them on the market. This is known as **short-selling** and can be represented mathematically as holding a negative number of shares.

These assumptions are part of the **frictionless market hypothesis**.

### Derivatives 

As stated earlier, a derivative is a financial instrument whose value is derived from one or more underlying assets; the two types of derivatives we will discuss are forwards and options.

Derivatives can be used for two main purposes:

- **Hedging:** Reducing exposure to financial risk.
- **Speculation:** Increasing exposure to financial risk in the hope of generating a profit.

### Forward Contracts

A **forward contract** is an agreement made between two parties to trade an underlying asset (buy or sell) at a future date $T$ (settlement date) for a price $F$ (the forward price) agreed today.

| Position | Obligation at time $T$ | Payoff at time $T$ |
|---|---|---|
| Long | Buy the asset for $F$ | $S(T)-F$ |
| Short | Sell the asset for $F$ | $F-S(T)$ |

+ $S(T)$ is the asset's market price at time T.

As with all derivatives, forward contracts can be used for both hedging and speculation:

- **Hedging:** A Chinese plastics manufacturer expecting to purchase crude oil in six months' time can enter into a long forward contract to lock in the purchase price, protecting itself against rising oil prices and unexpected increases in production costs.
- **Speculation:** An investment bank expecting oil prices to rise can enter into a long forward contract, generating a profit if the market price at settlement exceeds the agreed forward price.

**Fair forward price** is the price agreed today for the future purchase or sale of an underlying asset, such that no arbitrage opportunity exists.

$$F=\frac{S(0)}{D(T)}$$

+ $S(0)$ = Current price of the underlying asset (spot price).
+ $D(T)$ = Discount factor to time $T$.

This asssumes the underlying asset is not paying any dividends. 

### Options

An option is a derivative contract that gives the buyer the right, but not the obligation, to buy (call) or sell (put) an underlying asset at a specified strike price $K$, at or before the expiry date $T$ depending on the type of option. Unlike a forward contract, an option gives its holder the flexibility to decide whether to exercise the contract. In return for this flexibility, the buyer pays a premium.

| Option type | Description |
|---|---|
| Call option | Right to buy the underlying asset at the strike price. |
| Put option | Right to sell the underlying asset at the strike price. |
| European option | Can only be exercised at expiry |
| American option | Can be exercised at any time up to and including expiry. |

#### Payoffs of European Options

The payoff of a European option depends on the relationship between the market price at expiry $S(T)$ and the strike price $K$. The payoff does not account for the initial premium paid. 

**Call option:** Exercised if $S(T)>K$, allowing the holder to buy the asset below its market value.

$$\text{Payoff}=(S(T)-K)^+$$

**Put option:** Exercised if $S(T)<K$, allowing the holder to sell the asset above its market value.

$$\text{Payoff}=(K-S(T))^+$$

> The superscript $+$ means that the payoff equals the value inside the brackets if positive, and zero otherwise.

### Model-independent pricing

Although pricing an option generally requires a model for the future share price, certain pricing relationships can be established without a specific model by applying the no-arbitrage principle. Put-call parity is one of those relationships, describing the connection between the prices of European call and put options. It allows us to calculate the fair price of one option if we know the price of the other.

For this relationship to hold, both options must be written on the same non-dividend-paying share and have the same strike price $K$ and expiry date $T$.

$$S(0)+P=C+KD(T)$$

- $S(0)$ = Current share price.
- $P$ = Price of the European put option.
- $C$ = Price of the European call option.
- $K$ = Strike price.
- $D(T)$ = Discount factor to time $T$.

If interest is continuously compounded, we can substitute $D(T)=e^{-rT}$ into the formula:

$$S(0)+P=C+Ke^{-rT}$$

To understand why this relationship holds, consider two portfolios:

- **Portfolio A:** Buying one share and one European put option.
- **Portfolio B:** Buying one European call option and depositing an amount $KD(T)$, which grows to $K$ at expiry.

Regardless of what happens to the share price, both portfolios will have the same value at expiry. Therefore, according to the law of one price, they must also have the same value today; otherwise, an arbitrage opportunity would exist.

American options are worth at least as much as their European equivalents because they offer greater flexibility, allowing the holder to exercise before expiry. However, according to Theorem 5.13, it is never optimal to exercise an American call option early if the underlying share pays no dividends and interest rates are positive. In contrast, early exercise may be optimal for American put options. Consequently, when interest rates are positive and the underlying share pays no dividends, an American call option has the same value as its European equivalent.

## My Example 

An investor owns shares in an electric bicycle manufacturer that is launching a new range of racing e-bikes next year. Concerned about a potential fall in the share price if the launch is unsuccessful, the investor considers using derivatives to protect their investment.

The shares currently trade at £100 and pay no dividends. The one-year discount factor is $D(1)=0.94$, and a European call option with strike price £100 and expiry of one year costs £9.50.

**1)** Calculate the fair one-year forward price?

**2)** Using put-call parity, calculate the price of the equivalent European put option?

**3)** Plot the values of portfolios A and B at expiry?

- Portfolio A: One share and a short forward contract.
- Portfolio B: One share and one European put option.

**Solution Question 1)**

Using the no-arbitrage principle, the fair forward price is calculated as:

$$F=\frac{S(0)}{D(T)}$$

Substituting the current share price and the one-year discount factor:

$$F=\frac{100}{0.94}=106.38 \quad \text{(2 d.p.)}$$

Therefore, the investor can enter into a short forward contract today to lock in a selling price of £106.38 per share in one year's time, regardless of future share price fluctuations.

**Solution Question 2)**

Since both European options have the same underlying share, strike price and expiry date, we can apply put-call parity:

$$S(0)+P=C+KD(T)$$

Rearranging to find the put option price:

$$P=C+KD(T)-S(0)$$

Substituting the given values:

$$P=9.50+100(0.94)-100$$

$$P=3.50$$

Therefore, the fair premium of the European put option is £3.50 per share.

**Solution Question 3)**

**Portfolio A – One share and a short forward contract**

The value of the share at expiry is $S(T)$, while the payoff from the short forward contract is $F-S(T)$. Combining these gives:

$$V_A(T)=S(T)+(F-S(T))=F$$

$$V_A(T)=106.38$$

Therefore, the portfolio guarantees a value of approximately £106.38 at expiry, regardless of the future share price.

**Portfolio B – One share and a European put option**

Combining the value of the share with the payoff of the put option gives:

$$V_B(T)=S(T)+(100-S(T))^+$$

If the share price falls below £100, the investor can exercise the put option and sell the share for £100. However, if the share price rises above £100, the investor can let the option expire and benefit from the increase in share price.

The following graph compares the values of both portfolios at expiry, illustrating the effect of the option premium and including the unhedged share for comparison.

<img width="1690" height="1088" alt="image" src="https://github.com/user-attachments/assets/c7eb505c-5209-400c-b734-24ff8ad428a4" />

## Solved Exercises 

### Exercise 1

Explain briefly what is meant by:

**a)** A forward contract.

**b)** A European call option.

**c)** An American put option.

**Solution part a)**

A forward contract is an agreement between two parties to buy and sell an underlying asset at a price agreed today, with the transaction taking place at a future date $T$. Both parties are obliged to complete the transaction, regardless of the market price at settlement.

**Solution part b)**

A European call option gives the holder the right, but not the obligation, to buy an underlying asset at a predetermined strike price $K$. The option can only be exercised on the expiry date $T$.

**Solution part c)**

An American put option gives the holder the right, but not the obligation, to sell an underlying asset at a predetermined strike price $K$. Unlike a European option, it can be exercised at any time up to and including the expiry date $T$.

### Exercise 3

Write down an expression of 'put-call parity' if interest is continuously-compounded.

**Solution**

The general expression for put-call parity is:

$$C-P=S(0)-KD(T)$$

where $C$ and $P$ are the prices of European call and put options on the same non-dividend-paying share, with strike price $K$ and expiry date $T$.

Under continuous compounding at a constant interest rate $r$, the discount factor is:

$$D(T)=e^{-rT}$$

Substituting this into the original formula gives:

$$C-P=S(0)-Ke^{-rT}$$

## Spreadsheet

[Download Week 6 Excel spreadsheet](../spreadsheets/06-EquitiesAndDerivatives.xlsx). In the first tab of this spreadsheet (Forward vs put), we compare two ways of hedging against falling share prices: a short forward and a put option. It uses put-call parity to price the put. You can change the turquoise cells to observe how prices and portfolio values change. For the second tab (Payoff Explorer), we can select one of four strategies from the dropdown menu to observe the selected strategy's payoff, profit, and break-even price.


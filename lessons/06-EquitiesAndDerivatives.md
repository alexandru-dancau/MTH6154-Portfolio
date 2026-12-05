# 6. Equities and Derivatives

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

$$
F=\frac{S(0)}{D(T)}
$$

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

$$
\text{Payoff}=(S(T)-K)^+
$$

**Put option:** Exercised if $S(T)<K$, allowing the holder to sell the asset above its market value.

$$
\text{Payoff}=(K-S(T))^+
$$

> The superscript $+$ means that the payoff equals the value inside the brackets if positive, and zero otherwise.

### Model-independent pricing

Put-call parity describes the relationship between the prices of European call and put options. It allows us to calculate the fair price of one option if we know the price of the other.

For this relationship to hold, both options must be written on the same non-dividend-paying share and have the same strike price $K$ and expiry date $T$.

$$
S(0)+P=C+KD(T)
$$

- $S(0)$ = Current share price.
- $P$ = Price of the European put option.
- $C$ = Price of the European call option.
- $K$ = Strike price.
- $D(T)$ = Discount factor to time $T$.

If interest is continuously compounded, we can substitute $D(T)=e^{-rT}$ into the formula:

$$
S(0)+P=C+Ke^{-rT}
$$

To understand why this relationship holds, consider two portfolios:

- **Portfolio A:** Buying one share and one European put option.
- **Portfolio B:** Buying one European call option and depositing an amount $KD(T)$, which grows to $K$ at expiry.

Regardless of what happens to the share price, both portfolios will have the same value at expiry. Therefore, according to the law of one price, they must also have the same value today; otherwise, an arbitrage opportunity would exist.






## Space






Put-call parity establishes a relationship between the prices of European call and put options on the same non-dividend-paying share, with identical strike prices and expiry dates.

$$
S(0)+P=C+KD(T)
$$

where $S(0)$ is the current share price, $P$ is the put price, $C$ is the call price, $K$ is the strike price and $D(T)$ is the discount factor.

Under continuous compounding:

$$
S(0)+P=C+Ke^{-rT}
$$

This relationship follows from the law of one price. A portfolio containing one share and one put option has the same value at expiry as a portfolio containing one call option and a deposit of $KD(T)$. Therefore, their initial prices must be equal to prevent arbitrage.

American options are worth at least as much as their European equivalents because they offer greater flexibility. However, it is never optimal to exercise an American call option early on a non-dividend-paying share when interest rates are positive.


## My Example 

## Solved Exercises 

## Spreadsheet

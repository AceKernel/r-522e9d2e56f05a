# Implied volatility and options packages

[Practice Q2](exam-02.md) works through reverse engineering, payoff tables, graphing and comparing trading views. [E26 pp. 4–6](source-E26.pdf#page=4)

## Build or recover the payoff

For every unit held long, a bond pays its face value, stock pays $S_T$, a call pays $(S_T-K)^+$ and a put pays $(K-S_T)^+$. Multiply by signed quantities. Work from $S_T=0$ and use one column per region between successive strikes. Under the course convention, graph profit as payoff less the net initial package cost. [L06 pp. 30–36, 39–42](source-L06.pdf#page=14) · [L12 pp. 20–26](source-L12.pdf#page=14)

A long call adds one to the slope to the right of its strike. A long put contributes slope $-1$ below its strike and zero above it. Both have a slope **jump** of $+1$ crossing the strike left to right. For a calls-only package, the jump is the signed quantity at that strike. With several permitted instrument types, use the initial height and slope and any constraints in the question. Distinct leg portfolios can produce the same payoff. [L06 pp. 31–36](source-L06.pdf#page=15) · [T06 pp. 15–17, 19–20](source-T06.pdf#page=15)

Compare same-maturity payoffs in every region. A higher payoff somewhere and an equal-or-higher payoff everywhere support a higher price when the better states have value. Negatively priced packages bring in cash at inception. The larger payment to the package buyer corresponds to the lower package cost. [L06 pp. 75–76](source-L06.pdf#page=40) · [E26 pp. 4–6](source-E26.pdf#page=4)

## Map shape to a trading view

| Strategy | Components and view |
|---|---|
| Covered call / protective put | Long stock with a short call for premium income and capped upside, or with a long put for downside protection. |
| Bull / bear spread | Bull is long the low strike and short the high strike of the same option type. Bear reverses the signs. Both cap gains and losses. |
| Butterfly / reverse butterfly | A long butterfly with equally spaced strikes is long the wings and short two of the middle, all one option type. It favours a final price near the middle. A reverse butterfly favours moves away from the middle with bounded payoff. |
| Straddle / strangle | Long put and call at the same strike for the straddle, or a lower put strike and higher call strike for a strangle. Both express a large-move view, with unlimited upside as $S_T$ rises. |
| Strip / strap | A same-strike long combination with two puts and one call, or two calls and one put. This tilts a volatility view toward a fall or rise. |

[L06 pp. 45–47, 52–54, 64–70, 73–76](source-L06.pdf#page=25) · [L12 pp. 27–30](source-L12.pdf#page=21) · [E26 pp. 5–6](source-E26.pdf#page=5)

## Interpret implied volatility

Use the $\sigma$ that makes the model price equal to the market premium. With positive vega, a candidate price below market requires a higher candidate $\sigma$, other inputs fixed. The x-axis on the course smile plot is strike or moneyness $K/S_0$. The FX smile is associated with relatively expensive tail protection on both sides. An equity smirk reflects high implied volatility at low strikes and relatively expensive downside protection. The course uses VIX as a measure of expected near-term S&P 500 volatility. [L06 pp. 3–5, 8, 14–16, 20–25](source-L06.pdf#page=1) · [L12 pp. 17–19](source-L12.pdf#page=11) · [T06 pp. 1–2](source-T06.pdf#page=1)

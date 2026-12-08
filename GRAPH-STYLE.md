# Graph and diagram conventions

## Option payoff or profit

- Title the requested package. Label $S_T$ on the horizontal axis and payoff or profit in dollars on the vertical axis. Follow any required range and tick marks. Add the labelled strikes at the kinks.
- Evaluate the start at $S_T=0$. Calculate the signed slope on each interval. Draw the continuous line across the entire requested domain, including any zero-payoff segments that lie on the axis.
- A payoff table has one column per interval between successive distinct strikes and one row per leg. Adjacent formulas agree at a strike for a vanilla leg, so use their common boundary value to plot a kink. A profit graph uses the explicitly requested premium treatment.
- Example B has vertices $(0,0),(2,0),(4,-2),(6,0),(8,0)$ and a separate tick at each integer on both reported axes. The graph title, axis names, strike labels and ticks all matter for the presentation mark. [L06 pp. 30–36, 39–42](source-L06.pdf#page=14) · [E26 pp. 4–6](source-E26.pdf#page=4)

## Binomial tree

Draw time left to right and distinguish up and down branches. At each node give the underlying price and the option value or terminal payoff. Add the changing strike, running average, barrier status or other state when it determines the value. Separate $ud$ and $du$ when equal underlying prices have different states. Label $p$ and $1-p$ when useful. [E26 pp. 7–8](source-E26.pdf#page=7) · [L08 pp. 7–8](source-L08.pdf#page=5)

## Tail diagram

When the horizontal axis is dollar P&L, mark $-\mathrm{VaR}$ on the loss side and shade probability $1-X$ to its left. Report VaR and ES as positive losses. T11 Q1 marks $-12.8155$ at 90% confidence and shades area $0.10$. A loss-magnitude graph uses the upper rather than lower tail. [T11 p. 1](source-T11.pdf#page=1) · [L12 pp. 55–57](source-L12.pdf#page=44)

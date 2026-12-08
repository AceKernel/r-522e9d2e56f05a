# Greeks and hedge construction

Use this route for $d_1$, option sensitivities, signed portfolio exposures or dynamic hedging. [Practice Q1](exam-01.md) carries the complete worked structure. [F26 p. 1](source-F26.pdf#page=1) · [L12 pp. 11–15](source-L12.pdf#page=6)

## Compute the sensitivities

For the formula-sheet inputs with a non-dividend-paying stock,

$$
d_1=\frac{\ln(S_0/K)+(r+\sigma^2/2)T}{\sigma\sqrt T},\qquad
N'(d_1)=\frac{e^{-d_1^2/2}}{\sqrt{2\pi}}.
$$

The call delta is $N(d_1)$ and the put delta is $N(d_1)-1$. The same strike and maturity give the same long-option gamma and vega for calls and puts:

$$
\Gamma=\frac{N'(d_1)}{S_0\sigma\sqrt T},
\qquad
\nu=S_0\sqrt T\,N'(d_1).
$$

Gamma is the change in delta per unit move in the stock. Formula-sheet vega measures sensitivity to a unit change in decimal volatility. For a change of one percentage point, the first-order price effect is $0.01\nu$. Short positions reverse the sign of their contributions. Theta measures sensitivity to passage of time and rho to the risk-free rate. [F26 p. 1](source-F26.pdf#page=1) · [L05 pp. 5–8, 27–29, 43–45, 57–60](source-L05.pdf#page=1)

## Form a neutral position

Let $(\Delta_0,\Gamma_0,\nu_0)$ be the existing **total** exposures. Let $q_1,q_2$ be signed quantities of the two traded options.

$$
q_1\Gamma_1+q_2\Gamma_2=-\Gamma_0,\qquad
q_1\nu_1+q_2\nu_2=-\nu_0.
$$

Take $q_S=-(\Delta_0+q_1\Delta_1+q_2\Delta_2)$ shares. A share has delta one, zero gamma and zero vega. State long for a positive solution and short for a negative one. If the two Greek rows are proportional, test consistency before claiming a unique joint hedge. If quantities must be whole units, round as requested and report any residual exposure when relevant. [L05 pp. 13–14, 36–37, 50–51, 55–56](source-L05.pdf#page=6) · [T05 pp. 4–6](source-T05.pdf#page=4) · [E26 pp. 2–3](source-E26.pdf#page=2)

Delta neutrality is local because the underlying price moves and option deltas change. Gamma neutrality reduces the first-order change in portfolio delta as $S$ moves. Changing price, time and other inputs can still require rebalancing. [L05 pp. 19, 27–28, 59–60](source-L05.pdf#page=8) · [L12 pp. 14–15](source-L12.pdf#page=9) · [T05 pp. 6–8](source-T05.pdf#page=6)

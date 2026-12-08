# Binomial valuation

Use the [two-step practice tree](exam-03.md) for the marking structure. Use T07 Q8 for a partly filled European tree and Q10–11 for American exercise decisions. [T07 pp. 5, 9–10](source-T07.pdf#page=5) · [E26 pp. 7–8](source-E26.pdf#page=7)

## Calibrate and work backward

For the standard CRR tree with no dividends:

$$
\Delta t=T/n,\quad u=e^{\sigma\sqrt{\Delta t}},\quad d=u^{-1}.
$$

$$
p=\frac{e^{r\Delta t}-d}{u-d},\qquad \bar{p}=1-p.
$$

Calculate each node's stock price by multiplying the parent by $u$ or $d$. Check that the risk-neutral $p$ lies between zero and one. At the terminal nodes apply the contract's payoff rule. At earlier nodes, compute the continuation value:

$$
f_x^{\mathrm{cont}}=e^{-r\Delta t}\left(p f_{xu}+(1-p)f_{xd}\right).
$$

For an American option, $f_x=\max(f_x^{\mathrm{cont}},f_x^{\mathrm{exercise}})$ at each eligible node, including the root when applicable. European exercise is confined to expiry. A recombining stock tree can combine equal nodes only when the option's payoff-relevant state also agrees. Retain extra digits until the last step. [F26 p. 1](source-F26.pdf#page=1) · [L07 pp. 48–50, 94–96](source-L07.pdf#page=14) · [L12 pp. 32–34, 36](source-L12.pdf#page=25) · [T07 pp. 9–10](source-T07.pdf#page=9) · [T08 pp. 19–21](source-T08.pdf#page=19)

The up probability $p$ comes from risk-neutral valuation. A statement about real-world up odds is a separate input. For a standard European vanilla option, the binomial result converges to the Black–Scholes price with more steps under shared assumptions. A single extra step need not improve the estimate. Monte Carlo prices from discounted mean payoffs simulated under a risk-neutral model. The lecture treats its programming as outside course scope. [L07 pp. 19–21, 89–90, 94–96](source-L07.pdf#page=5) · [L12 pp. 32–34](source-L12.pdf#page=25) · [T07 p. 11](source-T07.pdf#page=11)

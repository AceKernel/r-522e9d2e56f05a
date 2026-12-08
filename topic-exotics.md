# Exotic options

Use the [step-up strike practice question](exam-03.md) or the [midpoint reset-strike tutorial](worked-t08-q14.md) for the path-dependent tree. [E26 pp. 7–8](source-E26.pdf#page=7) · [T08 pp. 21–23](source-T08.pdf#page=21)

## Match the payoff to its state

| Contract | State and payoff |
|---|---|
| Fixed lookback | Track the maximum for a call and minimum for a put. Payoffs are $(S_{\max}-K)^+$ and $(K-S_{\min})^+$. |
| Floating lookback | Track the minimum for a call and maximum for a put. Payoffs are $(S_T-S_{\min})^+$ and $(S_{\max}-S_T)^+$. |
| Asian | Use the average of the specified observations. Payoffs are $(S_{\mathrm{avg}}-K)^+$ and $(K-S_{\mathrm{avg}})^+$. Follow the specified observation dates. The worked T08 averages include $S_0$ where modelled. |
| Barrier | Track whether the specified price level was reached or crossed at the specified observation times. A knock-in activates the payoff and a knock-out cancels it. Match up/down and in/out exactly. |
| Cash-or-nothing binary | Pays $Q$ if in the money at expiry and zero otherwise, with the problem's equality convention. The formula sheet gives call $Qe^{-rT}N(d_2)$ and put $Qe^{-rT}N(-d_2)$. |
| Basket | Payoff is a vanilla function of the basket value $B_T=\sum_i n_i S_{i,T}$. Use value weights and covariance for basket volatility if asked to model the basket as one underlying. |

[F26 p. 1](source-F26.pdf#page=1) · [L08 pp. 3–8, 12–14, 26–27, 38–40, 55–57, 66–69, 83–85](source-L08.pdf#page=1) · [T08 pp. 2–8, 9–12, 16–20](source-T08.pdf#page=2)

For unfamiliar terms, state the monitoring rule, the trigger inequality (including equality where specified), and the relevant state at the node. For a perpetual change after triggering, carry the new condition through every descendant even after the price returns through the trigger level. For American exotics, compute intrinsic payoff using the state at the exercise node before comparing to continuation. For corresponding knock-in and knock-out contracts with no rebates and identical rules and economics, the payoffs sum to the vanilla payoff. [L08 pp. 7–8, 79, 83–85](source-L08.pdf#page=5) · [E26 pp. 7–8](source-E26.pdf#page=7) · [T08 pp. 14–15, 19–21](source-T08.pdf#page=14)

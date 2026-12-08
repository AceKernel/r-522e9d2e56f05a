# Credit default swaps

The protection buyer pays periodic premiums and receives protection on a specified credit event. Identify the legal reference entity versus the debt reference asset. Under cash settlement the payout is $(1-R)F$, which is economically equivalent to delivering eligible debt and receiving face value under the simple assumptions. Single-name protection terminates after the event. In the course's index treatment the defaulted name leaves the basket and the surviving notional remains protected. [L09 pp. 4–6, 10–14](source-L09.pdf#page=1) · [L12 pp. 41–45](source-L12.pdf#page=32) · [T09 pp. 1–2](source-T09.pdf#page=1)

## Course pricing steps

With premium paid on survival and any event payout at period-end, set $s_0=1$, $p_i=s_{i-1}-s_i$ and $v_i=e^{-r_it_i}$. If given a conditional default probability $h_i$, multiply by survival to the start of the interval to get $p_i=s_{i-1}h_i$. Use the spot rate for each horizon, not the previous interval's rate. The practice paper uses the following simplified legs:

$$
A=\sum_i v_i p_i(1-R)F,\qquad D=\sum_i v_i s_i d.
$$

$$
\mathrm{PV}(\mathrm{premium})=kFD,\qquad k_0=\frac{A}{FD}.
$$

$$
f=A-kFD=(k_0-k)FD.
$$

Show a term of both columns and sum them. $D$ is in years and $k_0$ is annual. A positive $f$ means the buyer pays upfront. A negative $f$ means the buyer receives upfront. The coupon on an existing swap remains $k$. Preserve the unrounded par spread when using the last equality. [F26 p. 1](source-F26.pdf#page=1) · [L09 pp. 21–26, 34–41, 53–54, 64–69](source-L09.pdf#page=9) · [E26 pp. 9–10](source-E26.pdf#page=9)

A deterioration that shifts credit risk toward more defaults within the contract horizon increases the value of protection and reduces expected premium duration. The par spread rises. A buyer holding the reference debt can use protection to offset credit losses. An unhedged purchase of protection can express a bearish credit view. If using $F D\,\Delta k_0$ as a mark-to-market approximation, state whether $D$ is held fixed and whose side is being valued. [L09 pp. 64–69, 79–80, 90–91](source-L09.pdf#page=25) · [T09 pp. 6–8](source-T09.pdf#page=6) · [E26 p. 10](source-E26.pdf#page=10)

[Practice Q4](exam-04.md) is the closest full paper example. T09 Q5 and Q11 provide additional tables. [T09 pp. 2–5, 9–10](source-T09.pdf#page=2)

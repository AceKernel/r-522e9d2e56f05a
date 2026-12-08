# Practice Q4 · CDS probabilities and price · 8 marks

Checked summary of the official practice solution. [E26 pp. 9–10](source-E26.pdf#page=9) · [Method](topic-cds.md) · [T09 pp. 2–5, 9–10](source-T09.pdf#page=2)

## (a) 2 marks

At $t=1$, survival $0.9625$ is the probability of no default through year one. Unconditional default $0.0195$ is the probability today of a default in the second six-month interval. Hence $0.9625=0.9820-0.0195$. [E26 p. 9](source-E26.pdf#page=9)

## (b) 3 marks

Use $F=20$ million, $R=0.40$ and $d=0.5$. For each date, $v_i=e^{-r_it_i}$.

| $t_i$ | $s_i$ | $p_i$ | $r_i$ pa | $v_i s_i d$ | $v_i p_i(1-R)F$ in millions |
|---:|---:|---:|---:|---:|---:|
| 0.5 | 0.9820 | 0.0180 | 3.60% | 0.48224 | 0.2121 |
| 1 | 0.9625 | 0.0195 | 3.80% | 0.46331 | 0.2253 |
| 1.5 | 0.9410 | 0.0215 | 3.90% | 0.44377 | 0.2433 |

For the first period, $e^{-0.036(0.5)}(0.9820)(0.5)\simeq 0.48224$ and $e^{-0.036(0.5)}(0.0180)(0.60)(20)\simeq 0.2121$ million dollars. With unrounded terms:

$$
D\simeq 1.38931\ \mathrm{years},\qquad A\simeq 680{,}762\ \mathrm{dollars}.
$$

$$
k_0=\frac{A}{FD}\simeq 2.45\%\ \mathrm{p.a.}
$$

[E26 pp. 9–10](source-E26.pdf#page=9) · [F26 p. 1](source-F26.pdf#page=1)

## (c) 2 marks

$$
f=A-kFD\simeq 680{,}762-0.03(20{,}000{,}000)(1.38931)
\simeq -152{,}826\ \mathrm{dollars}.
$$

At the off-market contractual spread of 3%, the **protection buyer receives about \$152,826 upfront**. Direct substitution of a rounded $k_0$ gives a small rounding difference. [E26 p. 10](source-E26.pdf#page=10)

## (d) 1 mark

The par spread increases because higher expected default protection payments raise the numerator while lower survival reduces the premium annuity $FD$. [E26 p. 10](source-E26.pdf#page=10) · [L09 pp. 64–69](source-L09.pdf#page=25)

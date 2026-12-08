# Value at Risk and Expected Shortfall

VaR is the confidence threshold for a **loss magnitude** over the stated horizon. ES is the average loss in the tail beyond the threshold under the course convention. State the confidence, horizon and units. [L12 pp. 55–57](source-L12.pdf#page=44) · [T11 pp. 1–2](source-T11.pdf#page=1) · [E26 pp. 11–13](source-E26.pdf#page=11)

## Historical simulation

For each same-period return vector, multiply its returns by today's signed position values and add to obtain one joint dollar P&L. For a multi-day horizon, compute returns over non-overlapping periods of the desired length. Sort the resulting portfolio losses from largest to smallest. For $m$ trials and confidence $X$:

$$
j=\lfloor m(1-X)\rfloor,\qquad
\mathrm{VaR}=L_{(j+1)},\qquad
\mathrm{ES}=\frac{1}{j}\sum_{i=1}^j L_{(i)}.
$$

The ES formula needs $j\geq 1$. If the empirical tail is empty, report insufficient tail observations under this rule. Use the full number of tail observations permitted by the course and retain VaR at the next rank. For 500 trials at 99%, take rank 6 and average ranks 1–5. For 225 trials at 98%, take rank 5 and average ranks 1–4. Historical simulation can capture observed skew or fat tails and depends on past joint returns being representative. [L11 pp. 43–50](source-L11.pdf#page=20) · [L12 pp. 56–57](source-L12.pdf#page=45) · [E26 pp. 11–13](source-E26.pdf#page=11) · [T11 pp. 4–5](source-T11.pdf#page=4)

## Parametric calculation

For zero-mean jointly normal daily returns, $z=N^{-1}(X)>0$ at the stated high confidence level. Use the supplied $z$ where given. Obtain value weights and compute $\sigma_P$ from the full covariance terms:

$$
\sigma_P^2=\sum_i\sum_j w_i w_j\rho_{ij}\sigma_i\sigma_j.
$$

$$
\mathrm{VaR}=z\sigma_P V,\qquad
\mathrm{ES}=\sigma_P V\frac{N'(z)}{1-X}.
$$

If given dollar standard deviation directly, it substitutes for $\sigma_P V$. For an all-long portfolio, worst-case VaR is the sum of standalone VaRs at correlations of one. The diversification benefit is that sum less the actual portfolio VaR. Scale daily parametric values by $\sqrt n$ only under the stated independent, identically distributed zero-mean normal returns. Prefer separate non-overlapping historical scenarios for historical $n$-day estimates. A back-test compares actual threshold exceptions to approximately $m(1-X)$. Repeated excess exceptions suggest underestimated risk. [F26 p. 1](source-F26.pdf#page=1) · [L12 pp. 57–60](source-L12.pdf#page=46) · [T11 pp. 5–8, 10–12](source-T11.pdf#page=5) · [E26 pp. 12–13](source-E26.pdf#page=12)

[Practice Q5](exam-05.md) works the integer tail and the two-stock parametric case. [T11 Q6](worked-t11-q06.md) works the fractional tail.

# Practice Q5 · Historical and parametric risk · 12 marks

Checked summary of the official practice solution. [E26 pp. 11–13](source-E26.pdf#page=11) · [Method](topic-var-es.md)

## (a) and (b) 2 marks each

Historical simulation prices current positions under matched historical return scenarios and ranks the resulting dollar changes. It can retain the skew and fat tails found in the observed data. The parametric method models the tail from a relevant distribution with estimated inputs. Under the course normal model it can use fewer observations and forward-looking volatility or correlation estimates. [E26 p. 11](source-E26.pdf#page=11)

## (c) 2 marks

At 99% confidence with 500 trials, five losses are inside the worst 1%. VaR is the sixth-worst loss of **\$431,000**.

$$
\mathrm{ES}=\frac{612+540+505+471+446}{5}
=514.8\ \mathrm{thousand\ dollars}.
$$

[E26 pp. 11–12](source-E26.pdf#page=11)

## (d) 2 marks

Use $V=1{,}000{,}000$, weights $(0.6,0.4)$, volatilities $(0.018,0.012)$, correlation $0.4$ and $z=2.326$.

$$
\sigma_P=\sqrt{(0.6\cdot0.018)^2+(0.4\cdot0.012)^2+
2(0.6)(0.4)(0.4)(0.018)(0.012)}\simeq 0.0134593.
$$

$$
\mathrm{VaR}_1=2.326(0.0134593)(10^6)\simeq 31{,}306.33.
$$

$$
\mathrm{ES}_1=(0.0134593)(10^6)
\frac{e^{-2.326^2/2}}{\sqrt{2\pi}(0.01)}
\simeq 35{,}900.96.
$$

Dollar values reproduce the practice sheet's intermediate rounding. [E26 p. 12](source-E26.pdf#page=12) · [F26 p. 1](source-F26.pdf#page=1)

## (e) 2 marks

$$
\mathrm{VaR}_{\mathrm{worst}}
=2.326[0.018(600{,}000)+0.012(400{,}000)]
=36{,}285.60.
$$

The dollar diversification benefit is $36{,}285.60-31{,}306.33=4{,}979.27$. Both holdings are long. [E26 pp. 12–13](source-E26.pdf#page=12)

## (f) 2 marks

Apply $\sqrt{10}$ to part (d): **\$98,999.31 VaR** and **\$113,528.80 ES**, using the practice paper's rounding. This uses independent, identically distributed normal daily returns with mean zero. Historical ten-day estimates use non-overlapping ten-day returns and new rankings. [E26 p. 13](source-E26.pdf#page=13) · [L12 pp. 57–60](source-L12.pdf#page=46)

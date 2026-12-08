# Practice Q1 · Greeks and neutral hedge · 11 marks

Checked summary of the official practice solution. [E26 pp. 2–3](source-E26.pdf#page=2) · [Method](topic-greeks.md) · [T05 pp. 3–8](source-T05.pdf#page=3)

## (a) 3 marks

For the European call, $S_0=80,\ K=84,\ T=0.5,\ r=0.04,\ \sigma=0.25$.

$$
d_1=\frac{\ln(80/84)+(0.04+0.25^2/2)(0.5)}
{0.25\sqrt{0.5}}=-0.07447.
$$

$$
N'(d_1)=\frac{e^{-d_1^2/2}}{\sqrt{2\pi}}\simeq 0.39784.
$$

$$
\Gamma=\frac{0.39784}{80(0.25)\sqrt{0.5}}\simeq 0.02813,\qquad
\nu=80\sqrt{0.5}(0.39784)\simeq 22.505.
$$

The practice marks credit the input to the density, then gamma and vega separately. [E26 p. 2](source-E26.pdf#page=2) · [F26 p. 1](source-F26.pdf#page=1)

## (b) 6 marks

Let $q_1,q_2$ be signed option holdings. Offset existing total gamma $-130$ and vega $-25{,}000$:

$$
0.04q_1+0.03q_2=130,\qquad 10q_1+15q_2=25{,}000.
$$

$$
q_1=3{,}250-0.75q_2,\qquad q_2=-1{,}000,\quad q_1=4{,}000.
$$

Take **long 4,000 ET Option 1** and **short 1,000 ET Option 2**.

$$
\Delta_{\mathrm{post\ options}}
=-1800+4000(0.60)+(-1000)(-0.45)=1050.
$$

Take **short 1,050 shares**. The signs are scored separately from the calculated quantities. [E26 pp. 2–3](source-E26.pdf#page=2)

## (c) 2 marks

A stock-price move changes option deltas, so stock held against the original total delta no longer fully offsets it. Gamma measures the sensitivity of delta to stock price. Gamma neutrality makes aggregate delta less sensitive to small price moves and reduces the frequency of rebalancing. [E26 p. 3](source-E26.pdf#page=3) · [L12 pp. 14–15](source-L12.pdf#page=9)

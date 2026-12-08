# Practice Q3 · Ironbark step-up strike call · 7 marks

Checked summary of the official practice solution. The initial strike is $36$. Once a monitored price reaches or exceeds $46$, the strike is permanently $39$. The case uses $S_0=40$, $\sigma=0.25$, $r=0.04$ and two half-year steps. [E26 pp. 7–8](source-E26.pdf#page=7) · [Binomial method](topic-binomial.md) · [Exotic variants](topic-exotics.md)

$$
u=e^{0.25\sqrt{0.5}}\simeq 1.19336,\qquad d=1/u\simeq 0.83797.
$$

$$
p=\frac{e^{0.04(0.5)}-d}{u-d}\simeq 0.5128,\qquad 1-p\simeq 0.4872.
$$

The upper time-one node is around $47.73$, so both paths from it inherit the new strike. The lower time-one node is around $33.52$. Its paths never trigger. The practice paper uses these rounded values:

| Path | Terminal stock price | Strike | Terminal option payoff |
|---|---:|---:|---:|
| $uu$ | $56.9643$ | $39$ | $17.9643$ |
| $ud$ | $40$ | $39$ | $1$ |
| $du$ | $40$ | $36$ | $4$ |
| $dd$ | $28.0877$ | $36$ | $0$ |

Use $B=e^{-0.04(0.5)}$ to discount **every** step.

$$
f_u=B[p(17.9643)+(1-p)1]\simeq 9.5072.
$$

$$
f_d=B[p(4)+(1-p)0]\simeq 2.0106.
$$

$$
C=B[pf_u+(1-p)f_d]\simeq 5.74\ \mathrm{dollars}.
$$

Show the four separate terminal nodes. The published marking points cover $u,d$, $p$, the path-dependent diagram, stock prices, the step-up rule, payoff and backward induction. [E26 pp. 7–8](source-E26.pdf#page=7)

~~~latex
\begin{tikzpicture}[x=0.9cm,y=0.65cm,every node/.style={font=\scriptsize}]
\node (root) at (0,0) {$S_0=40,\ f_0=5.74$};
\node (u) at (3,2) {$S_u=47.7344,\ f_u=9.5072$};
\node (d) at (3,-2) {$S_d=33.5188,\ f_d=2.0106$};
\node (uu) at (7,3) {$uu:\ S=56.9643,\ K=39,\ f=17.9643$};
\node (ud) at (7,1) {$ud:\ S=40,\ K=39,\ f=1$};
\node (du) at (7,-1) {$du:\ S=40,\ K=36,\ f=4$};
\node (dd) at (7,-3) {$dd:\ S=28.0877,\ K=36,\ f=0$};
\draw[->] (root)--(u) node[midway,above] {$p$};
\draw[->] (root)--(d) node[midway,below] {$1-p$};
\draw[->] (u)--(uu);
\draw[->] (u)--(ud);
\draw[->] (d)--(du);
\draw[->] (d)--(dd);
\end{tikzpicture}
~~~

# T08 Q14 · European midpoint reset call

Checked summary of the tutorial solution. [T08 pp. 21–23](source-T08.pdf#page=21) · [Exotics](topic-exotics.md) · [Practice Q3](exam-03.md)

For $S_0=30$, $\sigma=0.20$, $r=0.05$ and $\Delta t=0.5$, the tree gives $u\simeq1.1519$, $d\simeq0.8681$, $p\simeq0.5540$. The strike at six months becomes $\min(30,S_{0.5})$. That leaves $K=30$ on the $u$ branch and sets $K=26.0430$ on the $d$ branch.

| Path | Stock at expiry | Payoff with reset | Payoff without reset |
|---|---:|---:|---:|
| $uu$ | 39.8062 | 9.8062 | 9.8062 |
| $ud$ | 30 | 0 | 0 |
| $du$ | 30 | 3.9570 | 0 |
| $dd$ | 22.6079 | 0 | 0 |

The $ud$ and $du$ nodes have different strikes even at the same terminal stock price. Let $B=e^{-0.05(0.5)}$. Use $f_u=Bp(9.8062)\simeq5.2985$ and $f_d=Bp(3.9570)\simeq2.1381$. Backward discounting gives about **\$3.79** with the reset and **\$2.86** without it. The additional payoff occurs on the $du$ path. [T08 pp. 22–23](source-T08.pdf#page=22)

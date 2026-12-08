# T10 Q9 · Interest rate swap at a payment date

Checked summary of the tutorial solution. [T10 pp. 5–7](source-T10.pdf#page=5) · [IRS method](topic-irs.md)

For $F=1{,}000$, $k=0.04$ and $d=0.25$, the fixed coupon is \$10. The remaining quarter-end cash flows from the fixed leg are \$10, \$10, \$10 and \$1,010 including the modelled principal. Use the given continuously compounded zero rates:

$$
V_{\mathrm{fixed}}=10e^{-0.04(0.25)}+10e^{-0.0515(0.5)}
+10e^{-0.051(0.75)}+1010e^{-0.055(1)}\simeq 985.22.
$$

Immediately after the reset and payment, $V_{\mathrm{floating}}=F=1{,}000$. Both legs' analytical principals cancel in the actual swap.

$$
f_{\mathrm{fixed\ payer}}=1{,}000-985.22=14.78.
$$

The **floating payer receives \$14.78** to enter the swap. Its position is worth $985.22-1{,}000=-14.78$ before the upfront receipt. The fixed payer pays the \$14.78. Q7 illustrates the opposite payment direction because the quoted fixed rate there is above fair. Q8 prices the fair rate at initiation. [T10 pp. 4–7](source-T10.pdf#page=4) · [F26 p. 1](source-F26.pdf#page=1) · [L10 pp. 49–51](source-L10.pdf#page=17)

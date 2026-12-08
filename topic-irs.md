# Interest rate swaps

A fixed payer pays the swap rate $k$ and receives the floating reference rate. A floating payer takes the opposite cash flows. Match BBSW tenor to the payment period where the question specifies it. Calculate net signed interest as the received rate less the paid rate, times notional and accrual fraction. Use the rate fixed at the start of the relevant period. [L10 pp. 4–7](source-L10.pdf#page=1) · [T10 pp. 1–2](source-T10.pdf#page=1)

## Choose the side of the swap

Net the loan or asset with the swap cash flows and identify the risk that remains. A floating-rate borrower with short cash flow exposure hedges this exposure by receiving floating and paying fixed. A fixed-rate borrower can receive fixed and pay floating to replace market-value exposure with cash flow risk. For a lender, identify whether the asset is receiving fixed or floating and cancel that leg with the swap. An unmatched lending margin remains after the reference-rate payments cancel. [L10 pp. 24–25, 30–32, 37](source-L10.pdf#page=5) · [L12 pp. 47–51](source-L12.pdf#page=37) · [T10 pp. 1–3](source-T10.pdf#page=1)

## Price at initiation or just after a reset

Set $v_i=e^{-r_it_i}$. At initiation or immediately after the payment/reset under the course convention, the single-curve floating leg is worth par. The fixed leg has coupons $kFd$ and analytical principal $F$ at maturity. Equal principals cancel in the actual swap.

$$
V_{\mathrm{fixed}}=kFd\sum_{i=1}^N v_i+Fv_N.
$$

$$
k_0=\frac{1-v_N}{d\sum_{i=1}^N v_i},\qquad
f_{\mathrm{fixed\ payer}}=F-V_{\mathrm{fixed}}.
$$

A positive $f$ is paid by the fixed payer and received by the floating payer at entry. If asked for the **floating payer's signed valuation**, use $V_{\mathrm{fixed}}-F$. The course par assumption applies at the reset/payment date. If a problem gives accrued interest or a different timing, use that information explicitly. [F26 p. 1](source-F26.pdf#page=1) · [L10 pp. 48–52](source-L10.pdf#page=16) · [L12 pp. 52–53](source-L12.pdf#page=42) · [T10 pp. 4–7](source-T10.pdf#page=4)

See [T10 Q9](worked-t10-q09.md) for the worked cash direction. The sign on L10 p. 76 conflicts with the principal pricing slide, current formula sheet and tutorial examples. For a forward-implied rate if asked, difference the cumulative continuously compounded zero rates and divide by the interval. [L10 pp. 51, 61–62, 76](source-L10.pdf#page=19) · [F26 p. 1](source-F26.pdf#page=1) · [T10 pp. 4–7](source-T10.pdf#page=4)

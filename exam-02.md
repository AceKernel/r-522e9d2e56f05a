# Practice Q2 · Option packages · 12 marks

Checked summary of the official practice solution. [E26 pp. 4–6](source-E26.pdf#page=4) · [Method](topic-strategies.md) · [Graph conventions](GRAPH-STYLE.md)

## (a) 3 marks

Package A's payoff slopes from left to right are $0,-1,0,+1,0$. With calls only, the slope jumps at strikes $1,3,5,7$ give the signed quantities $-1,+1,+1,-1$. The buyer takes an initial credit and prefers a large move away from the current price of $4$ in either direction. [E26 p. 4](source-E26.pdf#page=4)

## (b) 2 marks and (c) 2 marks

Package B is short one $K_1=2$ put, long two $K_2=4$ puts and short one $K_3=6$ put. Let $s=S_T$. Adjacent expressions agree at each strike.

| Leg | $0\leq s<2$ | $2\leq s<4$ | $4\leq s<6$ | $6\leq s$ |
|---|---:|---:|---:|---:|
| Short put at $2$ | $s-2$ | $0$ | $0$ | $0$ |
| Two long puts at $4$ | $8-2s$ | $8-2s$ | $0$ | $0$ |
| Short put at $6$ | $s-6$ | $s-6$ | $s-6$ | $0$ |
| Total | $0$ | $2-s$ | $s-6$ | $0$ |

Use the title **Package B Payoff**. The required $S_T$ ticks are the integers $0$ to $8$. The payoff ticks run from $-3$ to $1$. Draw zero segments, show the $-2$ minimum at $4$ and mark all strikes. [E26 pp. 4–5](source-E26.pdf#page=4)

~~~latex
\begin{tikzpicture}[x=0.56cm,y=0.56cm]
\draw[->] (0,0)--(8.65,0) node[right] {$S_T$};
\draw[<->] (0,-3.4)--(0,1.5) node[above] {Payoff};
\node at (4,1.65) {Package B Payoff};
\draw[thick] (0,0)--(2,0)--(4,-2)--(6,0)--(8,0);
\foreach \x in {1,...,8}
  \draw (\x,0.08)--(\x,-0.08) node[below] {\scriptsize $\x$};
\foreach \y in {-3,-2,-1,1}
  \draw (0.08,\y)--(-0.08,\y) node[left] {\scriptsize $\y$};
\node[below left] at (0,0) {\scriptsize $0$};
\foreach \x/\i in {2/1,4/2,6/3}
  \node[above] at (\x,0.10) {\scriptsize $K_{\i}$};
\end{tikzpicture}
~~~

## (d) 1 mark

Package B is a **reverse butterfly put spread**. [E26 p. 5](source-E26.pdf#page=5)

## (e) 2 marks

Package B costs more. Its payoff is everywhere at least as high as A's, for example $-1$ versus $-2$ at $S_T=3$. Both packages give an initial credit. A pays the buyer the larger credit to take on the weaker payoff. [E26 p. 6](source-E26.pdf#page=6)

## (f) 2 marks

A long straddle or strangle expresses a large-move view in either direction. The buyer gives up the upfront credit and pays a premium in exchange for a payoff that keeps rising with the size of an upside move. This fits stronger conviction in a large move than the capped-gain packages. [E26 p. 6](source-E26.pdf#page=6) · [L06 pp. 66–70, 73–74](source-L06.pdf#page=33)

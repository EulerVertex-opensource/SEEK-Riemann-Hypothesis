---
type: proposition
title: "Reduction of the finite character moment to integral positions"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix B.1, p. 70"
depends_on: [integral_position_depth, denominator_ideal_count, zero_floor_pairing_majorant]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f5_zero_floor_gain, hypothesis_f5_one_shell_bound]
tags: [appendix, appendix_b_shells]
---
Under input 3 and the one-shell bound (**), with $s_F\ge10^9n^4$,

$$
\int_K |a_K|^2\,d\mu\le
\mu(K)\mu(K_M)\bigl(\mu(K)+2^{-n}\bigr).
$$
and, with $\mu(K)\ge2^{-n}$, the bound (10.11) follows.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Take $Z=K$ and $F=\mathbf 1_{K\cap S_H}P_K$ for $H\ge2$. On this
shell $N(x)\ge\sqrt H$: for $H=2$ this follows from integrality of
$N(x)>1$, and for $H\ge4$ it follows from $N(x)>H/2$.
The previous product estimate permits $e=H^{-1/(4\varrho)}$.
Consequently $(**)$, with $t=e^{s_F}$, gives

$$
\int_{K\setminus K_M}P_K\,d\mu\le
R_K\,2^{2\cdot10^6n^3+1287n}
\sum_{j\ge1}2^{-j(s_F/(4\varrho)-10^5 n^2)} .
$$
The geometric series pays for its prefactor. In fact, if the block
parameter of the large lattice datum is $m_0+1$, the starting
coordinate rank is $k-2m_0-3$, two blocks each of rank $2m_0+4$
are removed, and the exponent subtracts a further $3n+m_0+2$.
Thus $s_F=k-7m_0-3n-13$, with $m_0<9n$. Since
$k\ge n+2\cdot10^9 n^4$, this gives $s_F\ge10^9 n^4$.
Write $A_0=s_F/(4\varrho)-10^5 n^2$.
Using $\varrho<n$ gives
$A_0\ge 2\cdot10^6n^3+1288n+1$.
The sum is at most $2^{1-A_0}$, so the displayed integral is at most
$2^{-n}R_K$. The zero-floor pairing and the exact value on $K_M$
now give

$$
\int_K |a_K|^2\,d\mu\le
  \mu(K)\mu(K_M)\bigl(\mu(K)+2^{-n}\bigr).
$$

With the normalized volume bound $\mu(K)\ge2^{-n}$ from
Appendix B, division by $\mu(K)^2\mu(K_M)$ gives (10.11).
This proves the finite-quotient reduction from the weighted pointwise
gain, the one-shell integration bound $(**)$ and the specified
measure normalizations. Other uses of an integral over the entire
local group require their own estimates outside $K$.

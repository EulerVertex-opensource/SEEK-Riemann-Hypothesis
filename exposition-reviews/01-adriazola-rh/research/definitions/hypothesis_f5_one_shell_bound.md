---
type: definition
definition_kind: assumption
title: "Assumption (F5: normalized one-shell integration bound (**))"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Appendix B.1, eq. (**), p. 70"
depends_on: [hypothesis_f5_conjugacy_average, admissible_datum, spreading_filling_data, hypothesis_f5_zero_floor_gain]
tags: [appendix, appendix_b_shells, hypothesis]
---
Part of hypothesis F5 (an analytic input in the source). Let $G_{\rm loc}$ be the unitary group over the semilocal algebra and $K$ its integral subgroup, $K_M$ its
principal congruence subgroup, and $\mu$ the Haar measure of the filling
datum. The character $\chi_M$ is extended by zero off $U K_M$, where
$U$ is the full Bessel unipotent subgroup of $G_{\rm loc}$. On $K$ the support restricts to $(U\cap K)K_M$. It is constant on
right $K_M$-cosets, has modulus at most one, and equals one on $K_M$.
For $K_M\subset Z\subset K$ a compact open intermediate group, set

$$
a_Z(x)=\int_Z\chi_M(yxy^{-1})\,d\mu(y),\quad
R_Z=\frac{\mu(Z)\mu(K_M)}{u_F^2},\quad h_F=\varrho+1,
$$

where $u_F>0$ is the unipotent mass of the filling and $h_F$ is its frame
parameter. On $K_M$ the integral equals $\mu(Z)$ by normality.

For $H=2^j$ let $S_H$ be the denominator shell introduced above.
The normalized one-frame bound used here is that if $F$ is
nonnegative, is supported in $S_H$, and satisfies $F^2\le t^2 W_Z$
there, then

$$
\int F\,d\mu\ \le\
t\,R_Z\,2^{2\cdot10^6 n^3+1287n} H^{10^5 n^2}.
\tag{**}
$$

It suffices to impose this statement on functions dominated by $P_Z$
and supported in the positions of the frame correlation.

*Notation (Appendix B.1 of the source):* $n=\varrho+1=h_F$. For $x$ in the local group, $J(x)=\{c\in R: c(x-1)/M\text{ is integral}\}$ and $N(x)=[R:J(x)]$; for a dyadic height $H=2^j$ ($j\ge0$), the denominator shell $S_H$ consists of the $x$ for which $H$ is the least dyadic number with $H\ge N(x)$. $P_Z$ and $W_Z$ are the zero-floor majorant and its weighted square product (input 3). The bound is asserted for every $t>0$; the source applies it with $t=e^{s_F}$.

*Local setting (Appendix B.1 of the source; here $R$ is not the Bessel reduction of the filling data):* entire product of chosen finite places.  Let $A=\prod_v A_v$ be their
product of local fields, $R=\prod_v\mathcal O_v$, and normalize additive
measure by $\operatorname{vol}(R)=1$.  Write $L$ for the coordinate
$R$-lattice of the local Hermitian space and $h$ for its form, linear in
the second argument.  The form is integral and unimodular on $L$.
Write $E_i=\sum_{a<i} A e_a$ for its isotropic frame flag, with
$0\le i\le\varrho$, and $Y_i=E_i^\perp/E_i$.  The Bessel unipotent
group $U$ preserves the flag, fixes $e_i$ modulo $E_i$, and acts
as the identity on $Y_{\varrho}$.  These are the diagonal blocks
of the defining upper unitriangular matrices.  Let $K$ be the
stabilizer of $L$, and $K_M$ its kernel on $L/ML$.  The level $M$
is integral, fixed by the involution and nonzero in each factor. Integrality of $c(x-1)/M$ refers to its matrix in the coordinates of $L$.

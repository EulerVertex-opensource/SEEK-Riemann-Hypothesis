---
type: definition
definition_kind: assumption
title: "Assumption (F5 input 3: weighted pointwise gain of the zero-floor majorant)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Appendix B, third geometric input, p. 67"
depends_on: [hypothesis_f5_conjugacy_average, admissible_datum, spreading_filling_data]
tags: [appendix, appendix_b_shells, hypothesis]
---
Part of hypothesis F5. Let $G_{\rm loc}$ be the unitary group over the semilocal algebra and $K$ its integral subgroup, $K_M$ its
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

In the gauge of scale one, let $P_Z(x)$ be the nonnegative majorant
of the zero-floor frame correlation with empty heads, and let $W_Z(x)$
be its weighted square product. These are the functions
`formMajorant` and `weightedSquareProduct` of the filling.

- If every active point at $x$ has some index with stable-product
volume at most $e<1$, the zero-floor majorant satisfies
$P_Z(x)^2\le e^{2s_F}W_Z(x)$, where $s_F$ is the volume exponent of
the filling.

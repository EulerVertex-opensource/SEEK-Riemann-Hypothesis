---
type: definition
definition_kind: assumption
title: "Assumption (F5 input 4: dyadic denominator-shell estimate)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Appendix B, fourth geometric input, p. 67"
depends_on: [hypothesis_f5_conjugacy_average, admissible_datum, spreading_filling_data, hypothesis_f5_zero_floor_gain]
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

- For a measurable $0\le F\le P_Z$ obeying
$F(x)^2\le e^{2s_F}W_Z(x)$ on the positions supporting the majorant,
the dyadic denominator-shell estimate is

$$
\int F\,d\mu\le e^v R_Z\,2^{10^9h_F^4}
\qquad(v+10^8h_F^4\le k,\;v\in\mathbb N).
$$

Here the shells group the denominator ideals of the entries of $(x-1)/M$
by the ceiling of the base-two logarithm of their index. The rank $k$
in this assertion is the rank in the filling shape.

*Notation (from the third input):* $e\in(0,1)$ is the stable-product volume threshold and $s_F$ the volume exponent of the filling; the estimate is asserted for every such $e$, every $v\in\mathbb N$ with $v+10^8h_F^4\le k$, and every measurable $F$ as stated. Here $k$ is the rank in the filling shape, as the source says.

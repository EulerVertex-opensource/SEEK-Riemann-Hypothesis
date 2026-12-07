---
type: proposition
title: "The factor two in the finite character moment"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix B, pp. 66-68"
depends_on: [zero_floor_pairing_majorant, active_point_frame_recovery]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f5_zero_floor_gain, hypothesis_f5_dyadic_shell_estimate]
tags: [appendix, appendix_b_shells]
---
Let $G_{\rm loc}$ be the unitary group over the semilocal algebra and $K$ its integral subgroup, $K_M$ its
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

Assume the pairing-kernel estimate, the stable-product and reconstruction assertion, input 3 and input 4 of Appendix B.

(i) Let $Q\ge2$ be such that each integral $c$ invertible in the algebra whose inverse is nonintegral has modulus at most $Q^{-1}$ (one may always take $Q=2$), and let $t$ satisfy $t+2\cdot10^9h_F^4\le k$. Then for every such intermediate group $Z$

$$
\int|a_Z(x)|^2\,d\mu(x)\le\mu(Z)\mu(K_M)(\mu(Z)+Q^{-t})
$$
(ii) If moreover the filling rank condition $h_F+2\cdot10^9h_F^4\le k$ and $\mu(K)\ge2^{-h_F}$ hold, then (taking $Z=K$, $Q=2$, $t=h_F$) the conjugacy-average bound (10.11) $\sum_{g\in G}|\psi_U^\natural(g)|^2\le2$ holds.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Suppose $Q\ge2$ and each integral $c$ invertible in the algebra
whose inverse is nonintegral has modulus at most $Q^{-1}$. One can
always take $Q=2$ here. Indeed multiplication by $c$ takes the
integer ring $R$ to the proper finite-index ideal $cR$, and
its modulus equals $[R:cR]^{-1}$. If $x\notin K_M$ and every stable
product set at some active point had volume greater than $Q^{-1}$,
the witnesses $c$ in the second input would all have integral inverse.
Then $(x-1)/M$ would be integral, which in the unimodular integral
model puts $x$ in $K_M$. Thus the third input applies on the complement.
Put $F=\mathbf1_{K_M^c}P_Z$, $B=10^9h_F^4$ and $v=t+B$.
Under $t+2B\le k$ the last input gives

$$
\int_{K_M^c}P_Z\,d\mu\le Q^{-t}(2/Q)^B R_Z\le Q^{-t}R_Z .
$$
Using the first input there and the exact integrand on $K_M$ yields

$$
\int |a_Z(x)|^2\,d\mu(x)
\le\mu(Z)^2\mu(K_M)+Q^{-t}R_Zu_F^2
=\mu(Z)\mu(K_M)(\mu(Z)+Q^{-t}).
$$
Take $Z=K$, $Q=2$ and $t=h_F$. The filling rank condition is
$h_F+2\cdot10^9 h_F^4\le k$, and the local volume estimate for the
chosen places is $\mu(K)\ge2^{-h_F}$. Hence the parenthesis is at most
$2\mu(K)$. Choose lifts $s_g$ of the finite reduction elements. The
cosets $s_gK_M$ are disjoint. On each, $a_K$ is constant and equals
$\mu(K)\psi_U^\natural(g)$: integration of the conjugated character
is the uniform conjugacy average on the finite quotient. Each coset
has the same positive volume. Summing their integrals and dividing by
$\mu(K)^2\mu(K_M)$ proves (10.11). Using the whole
product at once gives a single factor two.

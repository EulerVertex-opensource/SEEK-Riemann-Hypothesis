---
type: proposition
title: "Multivariate normal form of the moved vacuum"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.1, p. 58"
depends_on: [cm_curve_normal_form]
uses_definitions: [admissible_datum, hypothesis_aloc_small_and_marked_primes]
tags: [appendix, appendix_a_jets]
---
Assume the finite resolution $z=\sum_jm_j(u_j^\dagger z)u_j$ (integral above $p$) and the factorization of the Taylor series as $H\prod_j\theta(u_j^\dagger z)^{m_j}$ with $H$ integral. Then, with $\Gamma_e=\sum_{\tau,a}z_{\tau a}^{p^e}z_{\tau_ea}$,

$$
F(\varpi z)=W(z)\exp\Bigl(s_0\sum_{e,j}\lambda_{ej}\Gamma_e^{p^j}\Bigr)
$$
with $W$ and $\lambda_{ej}$ integral; this is the normal form used in Section 9.5.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For the level-one moved datum the remaining input is a finite resolution
$z=\sum_j m_j(u_j^\dagger z)u_j$ in the chosen embeddings, integral above $p$,
and the factorization of the Taylor series as
$H\prod_j\theta(u_j^\dagger z)^{m_j}$. Here $H$ is integral in the translated curve parameters evaluated on these forms.
The construction in the source first expands the integral vacuum in finitely many Heisenberg translates of one vector. Each rational translated vector has a denominator prime to $p$ and admits the factorization with any multiple of that denominator and the frame denominator. Taking the product of the finitely many denominators gives a common resolution. In its new vectors the denominator is divided out and its square enters the multiplicities, preserving the resolution identity. The theta expansion and the integral quotient for each translated factor enter as hypotheses.

Write $L_j=u_j^\dagger z$. Frobenius on the coefficients gives
$\overline{\tau(u)}^{p^e}\equiv\tau_e(u)\pmod\pi$ for $u$ integral above $p$.
Indeed the cyclotomic generator transforms by the exponent $-p^e$ after conjugation. On the quadratic generator the inert Frobenius and conjugation cancel for $e$ odd, and the ramified generator reduces to zero. This check extends over the integers locally since $p$ is prime to the cyclotomic conductor and to $2$. With coordinate index $a$ the resolution identity therefore gives

$$
\sum_j m_j L_j^{p^e} L_j
\equiv\sum_{\tau,a}z_{\tau a}^{p^e}z_{\tau_e a}
=:\Gamma_e\pmod{\pi}.
$$
Frobenius powers are additive in $\mathcal O/\pi$. Summing the curve exponents with multiplicity gives, modulo $\pi$, an integral combination $\sum_{e,j}\lambda_{ej}\Gamma_e^{p^j}$. Only finitely many terms occur in each degree. The change in the exponent after multiplication by $s_0$ has coefficients of valuation at least $v(s_0\pi)=1/(p-1)$ and zero constant term. Its exponential is integral by the factorial formula. Absorb it and the rescaled $H$ into the integral factor. This proves the multivariate normal form in Section 9.5. Any further integral scalar rescaling changes each coefficient by its homogeneous power. The period factor is a $p$-unit since $p$ does not divide the conductor.

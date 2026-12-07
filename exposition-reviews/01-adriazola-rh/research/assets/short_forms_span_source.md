---
type: proposition
title: "Short integral forms span the ramified source (Theorem A(a))"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Proposition 9.4, p. 25"
depends_on: [ramified_source_generators, single_kernel_norm_bound, projection_class_norm_bound, rounding_normalization_bound]
uses_definitions: [hypothesis_aloc_weyl_model, hypothesis_aloc_seesaw_kernels, hypothesis_aloc_small_and_marked_primes, hypothesis_aloc_level_prime, datum_spaces_and_maps, m_fold_twist_and_integrality, covolume_le, main_height, signed_excess]
tags: [part2_determinant]
---
Under $\mathsf A_{\rm loc}$, the following holds.
The forms $\phi\in\mathcal I$ satisfying

$$
N_\sigma(P_s\phi)\le\exp(H-m\mathcal T_D+V)\qquad(s\in G,\ \sigma\in\operatorname{Aut}(\mathbb C))
$$
span the ramified source $S$.

## Proof

For the fixed generator $\phi=R\psi$, every $\sigma$ fixes $c_B\in\mathbb Q_{>0}$. Linearity of the lift and homogeneity of the squared class norm give $N_\sigma(P_s\phi)=c_B^2 N_\sigma(Q_s z_\phi)$. By (9.10) and (9.11) the exponent is bounded by

$$
\begin{aligned}x^{99}+B_1+2\log c_B
&\le x^{99}+H-m\mathcal T_D+2\mathfrak g+2U+2(-\mathfrak g+U+b)\\
&=H-m\mathcal T_D+x^{99}+4U+2b.\end{aligned} \tag{9.12}
$$
For the last size comparison, the admissible inequalities $10^6\log x\le\log x_1$ and $10^6\log x_1\le L$ give $x^{99}\le b$. Also $b\le fa$ and $L\ge128$, so $x^{99}+4U+2b\le fa(3+4L^3)\le faL^4=V$. This bound holds for every translate and conjugate of the chosen generator. Lemma 9.2 gives its integrality and gives spanning as $\psi$ ranges over $\mathcal V_0$.

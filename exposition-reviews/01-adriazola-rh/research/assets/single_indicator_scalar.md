---
type: lemma
title: "From the twelve coefficients to one indicator scalar"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.3, \"From the twelve coefficients to one indicator\", pp. 61-62"
depends_on: [valuation_attainment_witness]
uses_definitions: [admissible_datum, hypothesis_c_f_rank_one_values]
tags: [appendix, appendix_a_jets]
---
Given the twelve-copy coefficients of valuation at most $r_p$, there is a single nonzero scalar $t=M^{12f}c_0\prod_\tau B_\tau^2$, working at every prime and identification, such that a coefficient of the vacuum-scaled indicator series, multiplied by $\prod_\tau\ell_\tau!/t$, has valuation at most $S_p$, and $\log|\sigma t|\le fmb/k$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument; the source states that the theta realization and the integral Fourier expansion remain necessary for the application to adelic forms:

Expanding $H$ and taking a term of maximal norm reduces to monomials in those parameters, of individual degree at most $|\ell|$ since the parameters have zero constant term. In disjoint variable blocks the product coefficient is exactly the product of the selected coefficients. The inequality $3|\ell|\le6fb$ ensures that each local factor $y^a\theta^c=(y\theta^3)^a\theta^{c-3a}$ has nonnegative exponents. Realization of these monomial sections gives an adelic vector with integral finite values and the signed periods of the modulus $(\pi_M)$.

Fix once and for all a nonzero value $c_0$ of the twelve-dimensional integral vacuum. In the finite Fourier expansion of the vector, inversion over the residue classes of $(\pi_M)$ contributes the factor $M^{12f}$. Multiplying the evaluated Fourier identity by the corresponding vacuum value gives integral coefficients of norm at most one, since the characters have prime-adic norm one. Applying the ultrametric inequality and taking a maximizing class $y_0$ gives a coefficient of the vacuum-scaled indicator series with valuation at most $r_p+v(M^{12f}c_0)$. Consequently the single nonzero scalar

$$
t=M^{12f}c_0\prod_\tau B_\tau^2
$$
works at every prime and identification. Multiplication of the coefficient by $\prod_\tau\ell_\tau!/t$ leaves valuation at most $S_p$. The chosen multi-index and residue class may depend on the prime, identification and modulus. The conjugate bound on $c_0$, together with $B_\tau\le(2b+h)^h$, gives

$$
\log|\sigma t|\le12f\log M+2fh\log(2b+h)
+12\,\mathrm{constantBound}\,q_1^2\le fmb/k
$$
under the source's admissible bounds.

The following subsections construct the frame and the twelve coefficients on the scales of Theorem 3.1. The theta realization and the integral Fourier expansion remain necessary for the application to adelic forms. The normal form alone supplies none of the twelve coefficient choices. In particular the charged-filling count cannot be used to discharge the sharpness assumption of Theorem C.

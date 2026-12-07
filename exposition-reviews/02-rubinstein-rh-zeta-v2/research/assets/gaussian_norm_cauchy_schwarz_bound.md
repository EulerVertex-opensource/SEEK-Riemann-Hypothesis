---
type: lemma
title: "Gaussian norm of monomials and the Cauchy–Schwarz bound for P(partial)Theta(0)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.5, (II.50)–(II.53), p. 47"
tags: [part-ii, size]
---

# Gaussian norm of monomials and the Cauchy–Schwarz bound for P(partial)Theta(0)

For the density $\pi^{-1}e^{-|z|^2}$ on $\mathbb C$ the monomials are orthogonal and $\|z^a\|^2=a!$; with width $\Omega$ the norm is $a!\Omega^a$; for several variables the norms multiply. For a polynomial $P(z)=\sum_\nu P_\nu z^\nu$ with $\|P\|_{\rm F}^2=\sum_\nu|P_\nu|^2\nu!$ and a power series $\Theta(z)=\sum_\nu c_\nu z^\nu$,

$$
P(\partial)\Theta(0)=\sum_\nu P_\nu\,\nu!\,c_\nu,\qquad
|P(\partial)\Theta(0)|^2\le\|P\|_{\rm F}^2\sum_{\nu\in\operatorname{supp}P}\nu!|c_\nu|^2 .
$$

## Proof

Transcribed from the source (the passage that gives the argument):

At step $j$ let $N_j=k+j(\tau_0+1)$ be the dimension of the positive definite Hermitian space at that stage (the space $\mathsf X_j$ of Part III, §III.10), where $\tau_0$ is the odd rank parameter. The coordinates of the holomorphic theta function, for a pair of lattice classes $L,L'$ at consecutive stages and a complex embedding of the coefficient field, are the entries of a rectangular matrix at each weight place:
$$
z=(z_{\tau,\alpha,\beta}),\qquad
1\le\alpha\le N_j,\quad 1\le\beta\le N_{j+1}. \tag{II.49}
$$
 Write its Taylor series at zero as $\Theta_{L,L'}(z)=\sum_{\nu}c_\nu z^\nu$, using a multi-index $\nu=(\nu_g)$ with $g=(\tau,\alpha,\beta)$ and $\nu!=\prod_g\nu_g!$. For vectors in the consecutive spaces of forms there is a polynomial $P(z)=\sum_\nu P_\nu z^\nu$ determined by their weights and pairing. In the formulation of \[23\] (a statement in the archive; see the start of Part III) the local expression in a matrix entry is
 $$
 P(\partial)\Theta_{L,L'}(0)=\sum_{\nu} P_\nu\,\nu!\,c_\nu . \tag{II.50}
 $$
  This explains why the polynomial minors and the factorials occur together. At each place the monomials in $P$ have prescribed total degree. The global matrix coefficient sums the displayed expressions over preceding classes with reciprocal stabilizer weights. The source also describes the theta function with algebraic coordinates at finite places so that the same normalized pairing has the local divisibility. That identification of rational structures is a theorem of the construction. That the entries used by the final theorem are of the form (II.50) is quoted. \[23\]

On the complex side the polynomial has the squared Gaussian norm
$$
\|P\|_{\rm F}^2=\sum_\nu |P_\nu|^2\nu! . \tag{II.51}
$$
 Here is a proof of its simplest case. In the complex plane give area the density $\pi^{-1}e^{-|z|^2}$. Integration in angle makes different powers orthogonal, and the squared norm of $z^a$ is
 $$
 2\int_0^\infty r^{2a+1}e^{-r^2}\,dr
 =\int_0^\infty t^a e^{-t}\,dt=a! . \tag{II.52}
 $$
  The last integral follows by $a$ integrations by parts. For several independent variables the integrals multiply. For a positive width $\Omega$, the density $(\pi\Omega)^{-1}\exp(-|z|^2/\Omega)$ gives the squared monomial norm $a!\Omega^a$. In the dual coefficient estimate the scale appears with the inverse power. Weighted Cauchy--Schwarz gives the inequality stated in the archive \[23\]
     $$
     |P(\partial)\Theta(0)|^2\le
     \|P\|_{\rm F}^2\sum_{\nu\in\operatorname{supp}P}\nu!|c_\nu|^2 , \tag{II.53}
     $$
      where $\operatorname{supp}P$ consists of its monomials with nonzero coefficients. Apply Cauchy--Schwarz to the two lists $P_\nu\sqrt{\nu!}$ and $c_\nu\sqrt{\nu!}$.

The analytic estimates bound the coefficient factor using the Gaussian-weighted norm of the theta function on a fundamental domain. The polynomial factor is bounded by a product of hook factors of the weights times the squared norms of the two input vectors. In one row of length $a$ the hook factor is exactly $a!$. The full operator bound also contains the period, level, multiplicities and theta mass. \[23, 24\] The estimates for the two factors are proved in Part III, §III.4, apart from the four conditional passages listed at the start of that section.

---
type: lemma
title: "The denominator of one matrix indicator"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix H.3, \"The denominator of one matrix indicator\", p. 112"
depends_on: []
uses_definitions: [admissible_datum, hypothesis_c_aux_auxiliary_path]
tags: [appendix, appendix_h_rank_one]
---
Fix a prime $p\nmid q_Q$, write $N=M^b$, let $a,a'$ be the ranks at the ends of an edge, $s=aa'$, and $\mathcal A=(\mathcal O_E/\mathfrak m)^s$ with $Nq_Q\in\mathfrak m$. Then projection onto one residue matrix $S$ has the expansion

$$
\mathbf 1_{x=S}=\frac1{|\mathcal A|}\sum_{\xi\in\widehat{\mathcal A}}\xi(-S)\xi(x),
$$
$N^{2fs}/|\mathcal A|$ is $p$-integral, and the edge indicator multiplied by $N^{2fs}$ is a $p$-integral combination of integral-vacuum translates at translation level $N$. Assume moreover, for each such translate $v$ with normalized Taylor series $F_v$, that $\partial^\alpha[F_v(Nd\,Z)]_{Z=0}\in\mathcal O_p$ for $|\alpha|=D'$ (the degrees of the occurring Schur entries), and covariance in the translated Weyl gauges. Then for an integral homogeneous Schur polynomial $P$ of degree $D'$ and $p$-integral $c$, the entry $P(\partial)F_v(cZ)|_{Z=0}$ costs at most the denominator $(Nd)^{D'}$; the one-edge denominator is $N^{2fs}(Nd)^{D'}$, and since $s\le(2n_m)^2$ and $D'\le br^4$ it divides $d_0=(M^b)^{2f(2n_m)^2}(M^bd)^{br^4}$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Here is the local calculation behind $d_0$. Fix a prime $p\nmid q_Q$, write $N=M^b$, and let $a,a'$ be the ranks at the ends of an edge. Set $s=aa'$ and $\mathcal A=(\mathcal O_E/\mathfrak m)^s$, where $Nq_Q\in\mathfrak m$. In the Schr\"odinger realization at the places of $\mathfrak m$, use the integral vacuum as the characteristic function of the integral lattice (with its chosen vacuum scalar). Projection onto one residue matrix $S$ on this lattice has the finite Fourier expansion

$$
{\bf1}_{x=S}=\frac1{|\mathcal A|}\sum_{\xi\in\widehat{\mathcal A}}\xi(-S)\xi(x).
$$
Indeed the sum of a nontrivial character over the dual group is zero, and at $x=S$ every term equals one. The order $|\mathcal A|$ divides $(Nq_Q)^{2fs}$ because $\mathcal O_E/(Nq_Q)$ surjects onto $\mathcal O_E/\mathfrak m$ and $[E:\mathbb Q]=2f$. Thus $N^{2fs}/|\mathcal A|$ is $p$-integral, as are the roots of unity in the numerators.

For clarity, the local model needed to interpret this equality is the following. Use the self-dual finite additive pairing for the standard vacuum. In its split Schr\"odinger coordinates a character of the residue variables acts by multiplication on the vacuum, equivalently by a Heisenberg operator in the opposite isotropic direction. In coordinates with generator $t$ for $\mathfrak m$ its parameter is $\overline{t^{-1}z}$ on the conjugate support, for an integral lift $z$ of the residue vector, extended by zero elsewhere. The character identification uses the primitive additive character for this modulus; choosing the opposite sign replaces $z$ by $-z$. Multiplication by $N$ makes every such parameter integral above $p$, since $Nq_Q/t$ is integral and $q_Q$ is a $p$-adic unit. Consequently the edge indicator multiplied by $N^{2fs}$ is a $p$-integral combination of integral-vacuum translates at translation level $N$. This calculation accounts for the vacuum scalar once in the indicator; inserting a second copy alters the normalization.

The geometric arithmetic input can now be stated on individual vacuum translates. For any such translate $v$, denote by $F_v$ its normalized Taylor series at the basic CM period scale, before multiplication of the variables by $Nd$. Require

$$
\partial^\alpha[F_v(Nd\,Z)]_{Z=0}\in\mathcal O_p
\qquad (|\alpha|=D')
$$
for the degrees $D'$ of the occurring Schur entries, where $\mathcal O_p$ is the valuation ring at the chosen embedding. Require also covariance in the translated Weyl gauges: after changing source and target to integral frames above $p$, their change on standard data preserves the $\mathcal O_p$-span just described. The usual rational change of frame gives this reduction whenever weak approximation on both unitary groups, rational equivariance of the jet kernel, and preservation of this standard-data span by local integral elements hold. These are separate local-model inputs.

In these frames the entry $P(\partial)F_v(cZ)|_{Z=0}$ for an integral homogeneous Schur polynomial $P$ of degree $D'$ costs the denominator $(Nd)^{D'}$ if $c$ is $p$-integral. This follows by multiplying by $(Nd)^{D'}$, using homogeneity, and expanding $P$ in integral monomials in the derivatives. The same assertion holds for integral linear combinations of translates. The sup norm of the output of an integral matrix on a vector is bounded by the sup norm of that vector, by the ultrametric inequality. Together with the Fourier calculation this gives the one-edge denominator $N^{2fs}(Nd)^{D'}$. Since $s\le(2n_m)^2$ and $D'\le br^4$, this divides $d_0$. The result reduces the asserted one-edge bound to scaled CM derivatives of vacuum translates and their local covariance; the elementary Fourier expansion alone does not establish those arithmetic properties.

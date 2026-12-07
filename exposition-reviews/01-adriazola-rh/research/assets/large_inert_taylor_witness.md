---
type: proposition
title: "Taylor witness at large inert primes"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.6, \"Large inert primes\", p. 66"
depends_on: [inert_coupling_small_valuation, integral_frame_with_unit_row]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_a_jets]
---
For inert $p>k$, using the integral resolution of the frame, every prescribed multidegree $\ell$ has a twelve-copy witness of valuation at most $S_p+2\sum_\tau v(B_\tau)-V(\ell)$, uniformly for all inert $p>k$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Now $p>k$. We use the integral resolution of the frame at this prime:
each variable, up to a unit $s$, is an integral linear combination
$sz_\tau=\sum_i a_{\tau i}L_i(z)$. For a normalized tight frame
$u_i$ with integral entries and $L_i=s u_i^\dagger z$ this follows
by taking $a_{\tau i}=c_i u_{i,\tau}$ in the chosen embedding.
The series $G_\tau=\sum_i a_{\tau i}y(L_i)$ starts with $sz_\tau$.
Thus $(\prod_\tau G_\tau^{\mu_\tau})\Theta$ has coefficient $s^{|\mu|}$
at multidegree $\mu$. This supplies any residual degree with valuation
zero, using one copy and five constant terms.

Use the exponent-one coupling at every place. Uniqueness in the
coupling calculation follows from bijectivity of $P$. Choose

$$
i_\tau=\left\lfloor (\ell_\tau-h)_+/p\right\rfloor,\qquad
j_\tau=\min(i_\tau,\ell_{P\tau}).
$$
As $\ell_\tau\le2b$ and $p>k$, $i_\tau\le h$.
The degree used at a place $t$ is
$p j_t+j_{P^{-1}t}\le(\ell_t-h)_++\min(h,\ell_t)=\ell_t$.
Appendix A.3 gives valuation at most $-\sum j_\tau$ for the first
six copies. The unit-coefficient construction in the preceding
paragraph fills the remainder. For $r=(\ell_\tau-h)_+$,
$\ell_\tau!\mid r! B_\tau$, and
$v(r!)=i_\tau+v(i_\tau!)$. Also $i_\tau!\mid h!\mid B_\tau$,
the latter by the integrality of $\binom{r+h}{h}$.
Therefore $v(\ell_\tau!)-i_\tau\le 2v(B_\tau)$.
Since $h\ge x^{42}$ eventually, $r\le\kappa_\tau$, and hence

$$
i_\tau-j_\tau\le(\kappa_\tau/p-\kappa_{P\tau})_+ .
$$
Summing this last bound costs at most the $e=1$ part of $S_p$.
This proves the bound $S_p+2\sum v(B_\tau)-V(\ell)$, uniformly for
all $p>k$ inert.

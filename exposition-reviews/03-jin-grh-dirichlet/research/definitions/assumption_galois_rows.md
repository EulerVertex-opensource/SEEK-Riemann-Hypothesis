---
type: definition
title: "Assumption (Galois condition 1: the rows)"
status: draft
definition_kind: assumption
source:
  kind: "original"
  location: "sections/fit-twists.tex, lines 107-153"
depends_on: ["def_denominator_constants", "def_nominal_order_and_labels", "def_residue_characters_and_lift_characters", "def_rows_of_the_galois_conditions", "def_split_tests", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript"]
---

*Transcribed verbatim from sections/fit-twists.tex, lines 107-153.*

Theorem~\ref{thm:actual-galois-rows} establishes the following
Galois conditions at the stated weights and levels.

\begin{enumerate}
\item Each row \(R_i\) is a continuous \(\ell\)-adic representation
of \(G_E=\Gal(\overline E/E)\) of rank \(n_i=r_{\rm in}\).
The rank \(n_i\) and the rank difference \(t_i=t_{\rm in}\)
are odd, with \(n_i\le r\) and \(t_i\le5r\). Its trace satisfies
\(\tr R_i(\gamma^c)=\epsilon(\gamma)^{1-t_i}
\tr R_i(\gamma^{-1})\), where \(\epsilon\) is cyclotomic.
It is unramified outside \(\ell g\). At \(v\mid\ell\) it is
potentially crystalline with the jumps below and is crystalline
if \(v\nmid g\). At a chosen marked place its normalized label is the finite
label scaled by the residue character \(\omega_w^{-j}\).
The rank-one label before scaling is \(X-1\). In rank \(r\)
there is a primitive label above each marked rational prime.
The scaled labels exclude \(1\) in both ranks. We use the
label at every prolongation of the place. For a tame
exponent \(d\) of an inertia element, apply the polynomial
whose roots are \(\iota(T_w(x)^d)\) for the roots \(x\) of
the normalized label, with multiplicity. Here \(T_w\) is
the faithful residue character extended compatibly to the
residue field of order \((Nw)^{n_i!}\). Over the unramified
extension of degree \(n_i!\), take
\(u^{(Nw)^{n_i!}-1}=\varpi_w\). The exponent is that of
\(T_w(\overline{\gamma u/u})\) with respect to
\(\exp(2\pi i/((Nw)^{n_i!}-1))\).
Off \(\ell\) the row has finite inertia image and the
polynomial annihilates the matrix. Above \(\ell\) it
annihilates the corresponding inertial operator on the
potentially crystalline periods at every coefficient embedding
inducing that prolongation. At the conjugate
place use the same polynomial for inverse conjugation.

At a coefficient embedding corresponding to a complex embedding
\(\sigma\) let \(J_i(\sigma)\) be the multiset of jumps of \(R_i\).
Write \(s_\sigma=1\) on the chosen CM type and \(s_\sigma=-1\)
on its conjugate. Every \(u\in J_i(\sigma)\) satisfies
\[
\tfrac12h_2\le |u|\le h_2^2
\quad\text{or}\quad |s_\sigma u+w_j(\sigma)|\le t=5r.
\]
Here \(w_j(\sigma)\) is read at the place of \(\sigma\).
The count of \(|u|\le2h_2^2\) times \(k\) is at most \(n_i m\)
at each embedding. The number of negative jumps at \(\sigma\)
and its conjugate together is at most \(n_i\).

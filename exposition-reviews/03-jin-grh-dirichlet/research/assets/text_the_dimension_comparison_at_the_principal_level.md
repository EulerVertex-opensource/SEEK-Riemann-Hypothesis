---
type: proposition
title: "The dimension comparison at the principal level"
status: draft
source:
  kind: "original"
  location: "sections/spanning.tex, lines 458-534 (running text of the manuscript)"
depends_on: ["text_archimedean_trace_matching", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_projection_and_the_proportion_spanned", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: ["def_automorphic_data", "def_haar_measures_on_unitary_groups", "def_principal_level_k_g", "def_self_dual_lattices_on_y_j"]
tags: ["grh-manuscript", "sec-spanning"]
---

The assertions established in this passage of the running text (`sections/spanning.tex, lines 458-534 (running text of the manuscript)`, under the heading “The dimension comparison at the principal level”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:principal-traces`.

## Proof

*Transcribed verbatim: sections/spanning.tex, lines 458-534 (running text of the manuscript).*

\subsection{The dimension comparison at the principal level}
\label{sec:principal-traces}

Use the rank-\(r\) definite space on the Hermitian lattice
\(\OO_E^r\), with the same finite level and the same weight
parameter as \(W\). We compare the traces on each summand of
\(e_0\) separately. For a good family \(c=(c_w)_w\) of labels,
write \(\tau_{c_w}\) for the finite irreducible representation at \(w\).
Its convolution function is supported on the stabilizer \(K_w\)
and is
\[
F_{c,w}(u)=
\frac{\dim\tau_{c_w}}{\vol(K_w)}
\overline{\operatorname{tr}\tau_{c_w}(\bar u)}
\qquad(u\in K_w).
\]
At the other finite places use the normalized averages over
the stabilizers. Convolution by the product has range in the
principal-level invariants, and on that space it acts as the
tensor idempotent for \(c\).

For each of \(g_0,g_1\) there is a split place with cuspidal
\(\tau_{c_w}\). Inflate its dual to \(\mathrm{GL}_r(\OO_w)\)
and extend to \(E_w^\times\mathrm{GL}_r(\OO_w)\) by trivial action
of the central uniformizer. In a noncentral Cartan double
coset two blocks of exponents are strictly separated.
The compact groups intersect in a subgroup reducing onto a
proper parabolic's unipotent radical on one side and to \(1\)
on the other. Cuspidality kills its intertwiners. Mackey
decomposition therefore gives one copy of the inducing type
in the compact induction. Every nonzero subrepresentation,
after translation to nonzero evaluation at \(1\) and projection
onto that copy, contains the copy, which generates. The
induction is supercuspidal by compactness of its coefficients
modulo the center. The coefficients of an orthonormal basis
supported on the inducing group, truncated by
\(\mathbf1_{|\det|=1}\), give \(F_{c,w}\) with the displayed
factor. These are strongly cuspidal in the sense of
\cite[\S1.9]{HarrisLabesse}.

Finite isometries of the self-dual lattices identify the
groups and all their tests. At nonsplit places the normalized
spherical unit is the same on the common quasi-split group,
hence gives the same transfer \cite[\S1.6]{HarrisLabesse}.
At infinity the signed pseudo-coefficient of
Appendix~\ref{sec:infinite-tests} matches the compact projector
in stable orbital integrals. Its trace on the designated series
is \((-1)^{p_+p_-}\); their product is one since \(f\) is even
and the signature is constant.

Apply \cite[Proposition~1.10.6]{HarrisLabesse} to each product
of the truncated coefficients, using linearity for the sum of
diagonal coefficients at the first split factor. This factor
supplies (a.1) with identity transfer, the second supplies (b.1),
and the real tests supply (c). The prescribed functions on the
two forms have the same stable transfer. More explicitly,
Proposition~1.10.5(i) of the same reference compares each
cuspidal trace to the trace of that common function. At a place
away from the marked places the finite identifications also
identify the convolution of the level test with a Hecke
function. The argument thus compares the trace of any such
Hecke operator on each good summand. It applies with two
noncompact forms by matching each of them to the same definite
form. Summing over the good labels gives equality on the
good spaces.

The identity Hecke operator gives equality of dimensions.
At the principal level \(K(g)\), the rank-\(r\) definite group
has trivial class stabilizers by Section~\ref{sec:hermitian-spaces}.
A maximal-level class with stabilizer of order \(a_c\) therefore
has \(|\GG|/a_c\) lifts to \(K(g)\). The coefficient dimension at
infinity is \(d_\infty\) by the
compact-dual degree formula in Section~\ref{sec:infinite-tests}.
The full definite dimension is
\(|\GG|d_\infty\sum_c1/a_c=|\GG|d_\infty M_r\), bounding
its good summand as in \eqref{eq:target-dimension}.

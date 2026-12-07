---
type: proposition
title: "Frobenius conditions for the ordered auxiliary places"
status: draft
source:
  kind: "original"
  location: "sections/galois-rows.tex, lines 586-638 (running text of the manuscript)"
depends_on: ["cofactors_on_common_frobenius_set", "denominator_on_original_level", "text_first_order_return_to_the_original_level", "text_the_cut_systems_and_their_normalizations", "text_the_exact_operator_on_the_original_lattice", "text_the_first_order_coefficient", "text_the_local_operator_at_a_split_auxiliary_prime", "text_use_of_the_ordered_auxiliary_places", "twist_for_strict_selmer_conditions"]
uses_definitions: ["def_residue_characters_and_lift_characters"]
tags: ["grh-manuscript", "sec-galois-rows"]
---

The assertions established in this passage of the running text (`sections/galois-rows.tex, lines 586-638 (running text of the manuscript)`, under the heading “Frobenius conditions for the ordered auxiliary places”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/galois-rows.tex, lines 586-638 (running text of the manuscript).*

\subsection{Frobenius conditions for the ordered auxiliary places}

Fix a good label and a selected cut system \(\pi\) on that label.
Let \(T=\psi R_i\) be its twisted row and \(n\) its rank. Choose
the row's scalar inertia element \(\gamma_*\) of
Section~\ref{sec:fit-pencils}, at a marked place off \(\ell\).
That construction uses the primitive label at the marked prime
different from \(\ell\), or the degree-one label and \(\omega^j\).
It exhibits the scalar of \(R_i(\gamma_*)\) with residual order
greater than \(4n+2\). The twist is unramified at this place,
and the cyclotomic character is trivial on its inertia. Thus
\(T(\gamma_*)=sI\) has the same scalar and
\(\epsilon(\gamma_*)=1\).

Let \(m_\nu=\ell^\nu\) be the modulus of the ordered-place
construction in Appendix~\ref{app:first-order-return}. For every
\(g\in G_E\) and every \(\nu\ge1\), there is some \(0\le i\le n\)
such that
\[
\det\bigl(1-T(\gamma_*^{i m_\nu}g)\bigr)
\quad\text{is a unit.}
\]
Apply the unit-translate assertion of
Lemma~\ref{lem:denominator-cofactor} with \(\gamma_*^{m_\nu}\).
Raising the residual scalar to the \(\ell\)-power \(m_\nu\)
preserves its order, which exceeds \(n\). The lemma gives the
required open neighborhood with \(\delta=\gamma_*^i\) and
\(\epsilon(\delta)=1\). If \(g\) is in the subgroup fixing
\(\mu_{m_\nu}\), the translated element also lies in that subgroup.
All the other finite cocycle and cyclotomic conditions in the
ordered-prime induction can be imposed in the same neighborhood
as in Section~\ref{subsec:fo-ordered-places}.

The selected places avoid \(\ell\), the old level and the earlier
exceptional sets. Equation~\eqref{eq:galois-normalized-spherical}
therefore holds for the whole finite collection at each selected
place. Among these systems, the support polynomial of
Section~\ref{subsec:fo-exact-return} retains only those with
eigenvalue one at every Galois element. The other separator retains
only systems with characteristic coefficients congruent to those
of \(\pi\) modulo the maximal ideal. Lemma~\ref{lem:denominator-cofactor}
gives the string and the integral cofactor for all these systems at
each chosen place. The product of the cofactors normalized to take
value \(1\) gives a single \(e_j\) over a common finite coefficient
field. The leading scalar of \(P_{w,x}(a_wX)\) is a unit, so the
same divisibility holds in \eqref{eq:fo-root-string}.

For the separate orthogonality test of
Proposition~\ref{prop:original-level-denominator}, take a split
prime outside the levels of the finite collection. At this prime
the root string follows from sphericality and eigenvalue one on
the persistent systems.

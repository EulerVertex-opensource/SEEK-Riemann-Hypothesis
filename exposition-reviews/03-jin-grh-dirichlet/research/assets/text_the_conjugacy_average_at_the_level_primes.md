---
type: proposition
title: "The conjugacy average at the level primes"
status: draft
source:
  kind: "original"
  location: "sections/local.tex, lines 229-258 (running text of the manuscript)"
depends_on: ["text_the_bottom_term_for_the_marked_vectors"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_haar_measures_on_unitary_groups", "def_principal_level_k_g", "def_residue_characters_and_lift_characters"]
tags: ["grh-manuscript", "sec-local"]
---

The assertions established in this passage of the running text (`sections/local.tex, lines 229-258 (running text of the manuscript)`, under the heading “The conjugacy average at the level primes”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/local.tex, lines 229-258 (running text of the manuscript).*

\subsection{The conjugacy average at the level primes}

Let \(K\) be the finite integral group at the pairs of marked
places, \(K_1=K(g)\) its reduction kernel there, and \(M\)
the Haar measure of the finite comparison. The unipotent
phase \(\chi_g\) is supported on \(\mathsf U K_1\);
it is the specified unipotent character there, invariant
under \(K_1\) on the right. Put
\[
\kappa(K)=\int\left|\int_K\chi_g(yxy^{-1})\,dy\right|^2 dx.
\]
Setting \(Z=K\) and \(t=0\) in \eqref{eq:finite-cell-conjugacy}
gives
\[
\kappa(K)\le M(K)M(K_1)
\bigl(M(K)+2^{-\varrho-1}v_{\rm nu}\bigr),
\]
where \(v_{\rm nu}\) is the additive volume of the
nonunits of the product of the marked integer rings.
For those rings \(v_{\rm nu}\le 2f/g_0+2f/g_1\le b^{-9}\),
and the normalized Haar bound gives
\(2^{-\varrho-1}\le M(K)\). Hence
\(\kappa(K)\le2M(K_1)M(K)^2\).
Distinct residue elements \(t\in\GG_j\) have disjoint
cosets \(k_tK_1\). The inner conjugacy average is constant
on each coset since \(K_1\) is normal in \(K\).
Restricting the outer integral to these cosets and
dividing by \(M(K_1)M(K)^2\) gives
\(\sum_t|\phi_t|^2\le2\), as used in the projection estimate.

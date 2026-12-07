---
type: theorem
title: "The comparison forms"
status: draft
source:
  kind: "original"
  location: "sections/comparison-forms.tex, lines 1385-1410 (\\label{thm:actual-comparison-forms})"
depends_on: ["classwise_match_of_comparison_forms", "text_residue_measures_in_the_comparison_of_theta_kernels", "text_the_integral_comparison_forms_3"]
uses_definitions: ["def_auxiliary_pairs_and_cuts", "def_class_sum_products_and_integral_lattice", "def_split_tests"]
tags: ["grh-manuscript", "sec-comparison-forms"]
manuscript_label: "thm:actual-comparison-forms"
---

\label{thm:actual-comparison-forms}
For the actual maps \(B_\eta\colon \mathcal T_j\to V_\eta\) above,
where \(V_\eta\) is the receiving form space of \(u_\eta\),
there is a surjection \(A\colon \mathcal T_j\to\mathcal W_j\) with
\[
A=u_1^*B_1,\qquad
u_\eta^*B_\eta=\gamma_\eta A,\qquad
\gamma_\eta=\overline{\kappa_1/\kappa_\eta}\ne0,\qquad
|\gamma_\eta|^2=\frac{\Gamma_j(\eta)}{\Gamma_j(1)} .
\]
The scalars \(\kappa_\eta\) in this formula are those of
\eqref{eq:comparison-classwise-match}. For every allowable
\(\eta\), \(B_\eta^*|_{Z_\eta}\) is injective, and
\(B_\eta B_\eta^*Z_\eta\) satisfies \eqref{eq:fit-split-test}
at all its split places. If \(\ell\nmid\operatorname{N}Q\),
then \(B_\eta\zeta\) is integral at \(\phi\) whenever the
conjugate table entries are in the transported Weyl lattices
at \(\phi\circ\mathrm{conj}\), for \(\phi\colon \C\hookrightarrow\C_\ell\)
and complex conjugation \(\mathrm{conj}\). The same hook integer \(h_j\)
is used for all \(\eta\), and at the trivial twist
\[
h_j\|B_1\zeta\|_\sigma^2
\le e^{2rB_0}\sum_{i,c}\|\sigma\zeta_{i,c}\|_{\rm Weyl}^2
\qquad(\sigma\in\operatorname{Aut}(\C)).
\]

## Proof

*Transcribed from the proof environment, sections/comparison-forms.tex lines 1412-1440.*

If any \(\kappa_\eta\) were zero, all \(F_i^\natural\)
would vanish by \eqref{eq:comparison-classwise-match}.
Separation and \(\dim\mathcal W_j=D>0\) exclude that
possibility. The three characters have positive angular
weights, so all three Hecke products are positive by the
nonvanishing argument for \eqref{eq:exchange-normalized-values}.
Thus \(C_j>0\).

Set \(A=u_1^*B_1\). If \(F\) is orthogonal to its image,
take tables supported at each \(i\) in turn in
\eqref{eq:comparison-adjunction}. The coefficients
\(a_i\) are nonzero. Separation gives \(F=0\), so \(A\)
is onto. Comparing \eqref{eq:comparison-adjunction}
at \(\eta\) and \(1\) gives the stated adjoint identity
and its squared modulus follows from the Hecke products.
For \(\Xi\) in the split test subspace,
\eqref{eq:comparison-adjoint-table-zero} and
\eqref{eq:comparison-adjunction} at \(\eta=1\) give
\(AB_\eta^*\Xi=0\). Taking adjoints shows that
\(B_\eta A^*\mathcal W_j\) satisfies the split tests.
Finally
\(B_\eta^*u_\eta=\overline{\gamma_\eta}A^*\).
Surjectivity of \(A\) gives the claimed injectivity
on \(Z_\eta=\im u_\eta\) and the testing assertion
for \(B_\eta B_\eta^*Z_\eta\). The finite and
archimedean bounds follow from the line and Cartan
calculations and their class sums.

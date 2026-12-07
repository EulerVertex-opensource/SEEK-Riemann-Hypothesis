---
type: proposition
title: "The denominator on the original level"
status: draft
source:
  kind: "original"
  location: "sections/denominators.tex, lines 28-43 (\\label{prop:original-level-denominator})"
depends_on: ["cofactors_on_common_frobenius_set", "exact_operator_on_original_lattice", "galois_conditions_for_rows_and_columns", "spherical_roots_hecke_string", "text_first_order_return_to_the_original_level", "text_loss_at_the_original_row_3", "text_the_exact_operator_on_the_original_lattice", "text_the_first_order_coefficient", "text_the_local_operator_at_a_split_auxiliary_prime", "text_the_sum_of_the_losses", "text_use_of_the_ordered_auxiliary_places", "twist_for_strict_selmer_conditions"]
uses_definitions: ["assumption_galois_columns", "assumption_galois_rows", "assumption_galois_spherical_places", "conv_ell_adic_normalization", "def_class_sum_products_and_integral_lattice", "def_denominator_constants", "def_denominator_setup", "def_split_tests"]
tags: ["grh-manuscript", "sec-denominators"]
manuscript_label: "prop:original-level-denominator"
---

\label{prop:original-level-denominator}
Suppose the Galois conditions of Section~\ref{sec:fit-galois} hold
for the cut, and use a power of a twist as in
Lemma~\ref{lem:fit-strict-selmer}. For every \(y_1,\ldots,y_{d_Z}\)
integral at every embedding above \(\ell\), and every
\(y'_1,\ldots,y'_{d_Z}\) integral at \(\iota\) and satisfying
\eqref{eq:fit-split-test}, one has
\begin{equation}\label{eq:tested-det}
\left|\iota\det\bigl[\langle y_a,\operatorname{pr}_Z y'_b\rangle
\bigr]_{a,b=1}^{d_Z}\right|_\ell
\le \exp(d_Z r_{\rm in}B_\ell\log\ell).
\end{equation}
The vectors, the tests and the projection in this estimate are all
at the level of \(V\).

## Proof

*Transcribed from the manuscript text that proves this result (sections/denominators.tex lines 44-49; sections/denominators.tex lines 176-374); the manuscript has no proof environment for it.*

The case \(d_Z=0\) uses the empty determinant. For positive \(d_Z\),
we first bound the loss from imposing the finite local conditions.
Appendix~\ref{app:first-order-return} uses that bound to produce the
operators on the original level which enter the determinant.

For the cocycles used in the first-order coefficient, the ties
at the added primes impose zero tame value and the normalization
imposes zero at the scalar \(\gamma_0\). The column representations
are unramified off the allowed places, so the graph construction
gives the same unramifiedness for the cocycles. Those whose local
restrictions lie in every \(A_v(T)\) therefore belong to the strict
Selmer group of the twisted row on \(T/aT\). Its normalized length
is at most \((10fn+1)c_\ell\) by \eqref{eq:fit-strict-selmer}.
The quotient embeds in the sum of the local quotients in
\eqref{eq:local-loss}. The same local argument applies to the
cyclotomic blocks, where the global bound is the odd cocycle
estimate of Section~\ref{sec:fit-odd-cocycles}. Summed over the
blocks of one cut, the local quotients have normalized length at most
\(4r_{\rm in}fL_\ell\) by \eqref{eq:crys-defect-all-blocks}.
Thus the local contribution is additive and occurs once, even
when several primes are used for the coefficient.


> [Lemma \ref{lem:denominator-hecke-string} (“[Spherical roots](./spherical_roots_hecke_string.md)”) is stated and proved here in the manuscript; it is the separate node `spherical_roots_hecke_string`.]




> [Lemma \ref{lem:denominator-cofactor} (“[Cofactors on a common Frobenius set](./cofactors_on_common_frobenius_set.md)”) is stated and proved here in the manuscript; it is the separate node `cofactors_on_common_frobenius_set`.]



\subsection{The projection on the original level}

Fix one good finite label \(c_0\) and the eigensystems
\(\mathcal X\) of the cut on that label. Write \(\mathcal P_{c_0}\)
for its orthogonal idempotent. Theorem~\ref{thm:actual-galois-rows}
and Lemma~\ref{lem:denominator-cofactor} give the simultaneous
roots and cofactor units on the auxiliary places. The first-order
calculation of
Appendix~\ref{app:first-order-return} produces, for each
\(\pi\in\mathcal X\), a polynomial \(f\) and an integral
Hecke normalizer \(b_{\pi}\). The product \(b_\pi f\) is in the
trace ideal. The normalizer and all coefficients of \(f\) on
proper divisors of the full square-free monomial vanish on
\(\mathcal X\). Write \(d_\pi\) for the value at \(\pi\) of
the coefficient of the full monomial. The estimate there is
\begin{equation}\label{eq:main-first-order-bound}
v_\ell(M_g^3d_\pi)\le r_{\rm in}B_\ell .
\end{equation}
The depth of the trace ideal can be taken arbitrarily large
relative to the fixed normalizer and the number of auxiliary places.

Choose \(b_\pi\) as in \eqref{eq:fo-normalizer}, nonzero on
every original-level system for which some \(U_x(\gamma)-1\)
is invertible. This choice is possible by the finite polynomial
avoidance proved there. Take \(P_{\mathrm{supp}}\) to be the product of the
linear factors for those finitely many nonzero \(b_\pi\)-values.
Then \(P_{\mathrm{supp}}(0)\ne0\), and on its nonvanishing locus
\(P_{\mathrm{supp}}(b_\pi)\ne0\) every \(U_x(\gamma)\) has eigenvalue \(1\).

Choose one split spherical place of prime norm outside
\(\ell\) and the levels of the finite collection.
Apply Lemma~\ref{lem:denominator-hecke-string} to the eigensystems
with \(P_{\mathrm{supp}}(b_\pi)\ne0\). Since the
polynomial \(H_w\) is reciprocal, its value at \(s_w\) then
vanishes on those eigensystems.

The subspace \(Z\) is stable under the finite label and the
spherical Hecke operators, since the spanning lifts are
eigenforms. The good projection and the spherical operators
commute with their adjoints, so they also preserve \(Z^\perp\).
It follows from the split-place test that
\[
l_b=\mathcal P_{c_0}y'_b,\qquad
w_b=\mathcal P_{c_0}\operatorname{pr}_Zy'_b
\]
have the same components on the systems where \(P_{\mathrm{supp}}(b_\pi)\ne0\).
Indeed, their difference is in \(Z^\perp\), and the part
in \(\im\mathcal P_{c_0}\cap\ker H_w(s_w)\) is zero by the test.
The integral label projection in Section~\ref{sec:fit-galois}
gives \(M_g l_b\) integral at \(\iota\).

Proposition~\ref{prop:fo-lattice-return} now gives an integral
operator \(V'\) on the lattice at auxiliary level and a diagonal
Hecke coefficient \(s\) with \(V'l_b=M_g s w_b\).
This identity is in characteristic zero and its right side
is a form at the original level. It gives \(M_g^2s w_b\)
integral on the original lattice. The separator multiplying the
top coefficient in \(s\) is a unit at \(\pi\). Therefore
\(G_\pi=s\mathcal P_{c_0}|_Z\) acts diagonally on the spanning
eigenvectors and satisfies
\begin{equation}\label{eq:operators}
\begin{split}
v_\ell\bigl(\iota(M_g^3 G_\pi|_\pi)\bigr)&\le r_{\rm in}B_\ell,\\
\iota\!\left(M_g^3
\langle y_a,G_\pi\operatorname{pr}_Z y'_b\rangle\right)
&\in\OO_{\overline{\Q}_\ell}
\qquad(1\le a,b\le d_Z).
\end{split}
\end{equation}
The scalar in the first line denotes the eigenvalue on \(\pi\).
In the second line, the first two factors of \(M_g\) are for the
label and the return. The third pays for the stabilizer orders
in the original class sum, which divide \(M_g\) by reduction
at the chosen primes. The left Weyl coordinates are integral
at the conjugate embedding and the right ones at \(\iota\).
This gives integrality of every pairing in the second line.

Choose a basis \((z_i)\) of \(Z\) from the spanning eigenvectors,
and form the operators \(G_i=G_{z_i}\). Set
\(\gamma=r_{\rm in}B_\ell\log\ell\) and \(M=M_g^3\).
For each \(j\) at least one diagonal entry of
\(\iota(MG_i)|_{z_j}\) has norm at least \(e^{-\gamma}\).
There is a single integral linear combination of the
\(\iota(MG_i)\) having every diagonal entry of norm at least
\(e^{-\gamma}\). For each \(j\) divide its entries by an entry
of maximal norm. Vanishing of the resulting combination
on reduction then excludes just one hyperplane in the
space of coefficients over \(\overline{\F}_\ell\). A finite
union of proper hyperplanes cannot exhaust that space.
Lift any permissible coefficients to the valuation ring.
The pairing matrix for this combination is integral by
\eqref{eq:operators}. In the basis \((z_i)\) it is the
product of the left evaluation matrix, the diagonal
matrix of the combination, and the coordinate matrix of
\((\operatorname{pr}_Zy'_b)\). Taking determinants proves
\eqref{eq:tested-det}.

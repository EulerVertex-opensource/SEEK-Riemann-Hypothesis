---
type: proposition
title: "Spanning at the principal level"
status: draft
source:
  kind: "original"
  location: "sections/spanning.tex, lines 1-59 (running text of the manuscript)"
depends_on: ["real_cutoff_estimates", "real_peak_supplier", "text_bessel_integrals_at_the_real_places", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_the_measure_of_the_unipotent_quotient", "text_weights_and_measures"]
uses_definitions: ["def_automorphic_data", "def_definite_weights", "def_denominator_constants", "def_hermitian_spaces_x_j_y_j", "def_main_term_and_error_allowance", "def_modulus_prime_and_quadratic_character", "def_principal_level_k_g", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-spanning"]
---

The assertions established in this passage of the running text (`sections/spanning.tex, lines 1-59 (running text of the manuscript)`, under the heading “Spanning at the principal level”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:spanning`.

## Proof

*Transcribed verbatim: sections/spanning.tex, lines 1-59 (running text of the manuscript).*

\section{Spanning at the principal level}\label{sec:spanning}

Let \(G_\infty\) be the real group in the first Poincaré construction
of Section~\ref{sec:data}. Its Hermitian space is the sum of
\(\varrho\) hyperbolic planes and the middle space of Gram matrix
\(\diag(1_k,-N)\). The lattice on \(Y_0\) in
Section~\ref{sec:hermitian-spaces} defines the finite stabilizer \(K_f\) and the
kernel \(K(g)\) of reduction at the marked places. Write
\(\GG=\GG_0\times\GG_1=K_f/K(g)\), with \(\GG_i\) the factors above
\(g_i\). There are \(f=[E:\Q]/2\) marked places over each \(g_i\),
with residue field of size \(g_i\).

At each \(v\) let \(e_v\) be the convolution idempotent given by
the formal degree times the conjugate coefficient of a unit
highest vector of the lowest compact type of \(\lambda_v\).
The space \(V\) consists of cusp forms at \(K(g)\) in the image
of the product of these idempotents. Schur orthogonality
identifies this image with the multiplicity space of the
specified real representation, because its projection on that
representation has rank one. The same dimension is therefore
counted by a trace-one pseudo-coefficient.

The Bessel subgroup \(\mathsf S=\mathsf U H_0\) acts through its
unipotent character and the unitary polynomial representation on the
positive \(k\)-dimensional part \(H_0\) of the middle space.
We verify the weight hypotheses for its real Bessel functions.
In the order of Section~\ref{sec:hermitian-spaces}, the lowest
compact weight is \(\Lambda=\lambda+\rho-2\rho_c\). On the
first \(k-1\) entries, all of positive sign, it vanishes, since
\(\lambda_i=k/2-1-i\), \(\rho_i=(r-1)/2-i\) and
\((\rho_c)_i=(k+\varrho-1)/2-i\). The remaining entries have
alternating signs, beginning with the positive sign, and
\(\lambda_{k-1+j}=-w_0(v)-(2j+1)h_2\).
The correction \(\rho-2\rho_c\) has absolute value at most
\(2r\) in each entry. Hence the remaining lowest weights are
strictly decreasing in \([-3w_0(v),-w_0(v)]\) for large \(x\).
The compact companion on \(H_0\) is the one-row representation
of degree \(a_{v,1}\). Take \(B=w_0(v)\) in
Proposition~\ref{prop:real-peak-supplier}. The opposite-sign gap
is at least \(h\), which exceeds the bound in \eqref{eq:real-gap},
since \(h=2r^8\), \(f=O_{q_0}(x^{12})\), and \(r\ge x^5\).
All the doubled parameters, including those on \(H_0\), are
bounded by \(3a+4r\), and \(3w_0(v)+a_{v,1}\le2b^2\).

Let \(h_c\) be representatives of the classes of \(H_0\) at the
inverse image of \(K(g)\). Let \(W_a(y)\) be the corresponding
archimedean product Bessel functions. By Lemma~\ref{lem:real-cutoff}
they are orthonormal on \(\mathsf U(\R)\backslash G_\infty\) for
the specified quotient measure. The column space \(C\) has
an orthonormal basis indexed by
\((c,a)\); write \(d_c=\dim C\). The Bessel functions use the real
coordinates obtained by scaling the \(j\)-th vector of the
isotropic frame by \(\kappa_v^{\varrho-j}/\sqrt N\) at \(v\), where
\(\kappa_v=g\,v(\varpi)/(2\pi i)\) and \(\varpi\) generates the
different. The dual vector is scaled by the inverse factor.
In these coordinates let \(\nu\) be the covolume of the class
unipotent lattice. The calculation in
Appendix~\ref{app:unipotent-measure} gives its common value.

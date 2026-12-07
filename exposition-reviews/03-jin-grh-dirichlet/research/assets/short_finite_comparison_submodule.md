---
type: lemma
title: "Finite-place integrality of the scaled short lifts"
status: draft
source:
  kind: "original"
  location: "sections/marked-scale.tex, lines 1463-1471 (\\label{lem:short-finite-comparison})"
depends_on: ["integral_recombination_at_n", "text_integral_comparisons_on_the_definite_spaces", "text_integral_comparisons_on_the_definite_spaces_3", "text_the_lifts_at_finite_level"]
uses_definitions: ["def_automorphic_data", "def_class_sum_products_and_integral_lattice", "def_twist_and_composite_lift"]
tags: ["grh-manuscript", "sec-marked-scale"]
manuscript_label: "lem:short-finite-comparison"
---

\label{lem:short-finite-comparison}
For every \(p,\iota\)
and integer \(\beta<G_p-c_p+1\) there is a submodule
\(M\subset C_\iota^{\rm int}\) with determinant cost at most
\(c_p\dim C\), such that for every allowed twist \(\vartheta\)
with \(p\nmid q\) and all \(z\in M\cap C_N\) the form
\(p^{-\beta}\Theta_\vartheta Q_s z\) lies in
\(\mathcal L_{\vartheta,\iota}\) for every \(s\in\GG\).

## Proof

*Transcribed from the proof environment, sections/marked-scale.tex lines 1473-1492.*

At \(N\) use Lemma~\ref{lem:short-N-index} and
\eqref{eq:short-N-gauge}. Outside \(N\) and the small
nonsplit primes take \(L(1)\) with cost zero and gauge at
most one. At a small nonsplit prime use the appropriate
module just constructed. Its gauge is at most
\(p^{2\lambda_p-G_p}\), which suffices because
\(\lambda_p\ge1\) for large \(x\) and
\(\beta<G_p-3\lambda_p+1\).
At \(N\), \(\beta<-4mfb+1\le-3mfb\) since \(mfb\ge1\).
At the other primes \(\beta\le0\) if \(G_p=c_p=0\).
These bounds apply to the common scaled Poincaré map
by the seesaw identity.

The integrality of \(|\GG|e_0s\) and its equivariance on the
receiving Weyl lattices were proved in
Section~\ref{sec:short-projection}, using \eqref{eq:lift-equivariance}.
Applying this projection and translation preserves the integral
bound for each allowed twist, with the same \(M\).

---
type: proposition
title: "The finite-place bound on the original lattice"
status: draft
source:
  kind: "original"
  location: "sections/volumes.tex, lines 84-97 (\\label{prop:actual-finite-gram})"
depends_on: ["auxiliary_lift_at_original_level", "compressed_gram_determinant", "denominator_on_original_level", "galois_conditions_for_rows_and_columns", "the_comparison_forms"]
uses_definitions: ["def_auxiliary_pairs_and_cuts", "def_denominator_constants", "def_split_tests"]
tags: ["grh-manuscript", "sec-volumes"]
manuscript_label: "prop:actual-finite-gram"
---

\label{prop:actual-finite-gram}
Fix \((\ell,\iota)\). Take any \(\vartheta_\iota\) with the
support and strict Selmer bounds of
Lemma~\ref{lem:fit-strict-selmer}, and put
\(\eta=\vartheta_\iota^j\) for \(1\le j\le m\).
For every \(j\) the comparison form on the original
receiving lattice satisfies
\begin{equation}\label{eq:comparison-gram-finite}
|\iota(c_{\vartheta_\iota^j})|_\ell\le
\exp(D r B_\ell\log\ell).
\end{equation}
The same \(\vartheta_\iota\) is used at each \(j\).

## Proof

*Transcribed from the proof environment, sections/volumes.tex lines 99-111.*

Theorem~\ref{thm:actual-galois-rows} supplies the actual
Galois and auxiliary-place conditions of
Proposition~\ref{prop:original-level-denominator}.
Theorem~\ref{thm:actual-comparison-forms} gives injectivity of
\(B_\eta^*|_{Z_\eta}\) and the split-place test for
\(B_\eta B_\eta^*Z_\eta\). Its conjugate Weyl integrality assertion
applies at every coefficient embedding above \(\ell\), since
\(\ell\nmid\operatorname{N}Q_\iota\). These are the three conditions
in Corollary~\ref{cor:original-level-gram}. By
Lemma~\ref{lem:comparison-rallis-injective}, \(\dim Z_\eta=D\),
so the corollary gives the bound with row rank \(r_{\rm in}=r\).

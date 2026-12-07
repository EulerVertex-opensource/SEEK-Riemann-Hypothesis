---
type: proposition
title: "Archimedean trace matching"
status: draft
source:
  kind: "original"
  location: "sections/local.tex, lines 259-327 (running text of the manuscript)"
depends_on: ["text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_finite_level_lift_data", "def_haar_measures_on_unitary_groups", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-local"]
---

The assertions established in this passage of the running text (`sections/local.tex, lines 259-327 (running text of the manuscript)`, under the heading “Archimedean trace matching”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:infinite-tests`.

## Proof

*Transcribed verbatim: sections/local.tex, lines 259-327 (running text of the manuscript).*

\subsection{Archimedean trace matching}
\label{sec:infinite-tests}

Use the Haar measure of Section~\ref{sec:hermitian-spaces} on
\(G=U(p_+,p_-)\). The formal degree of a
discrete series with Harish-Chandra parameter \(\lambda\) in
this measure is the dimension of the compact representation
with the same parameter \cite[Corollary~5.2]{OlbrichDegree}.
For the semisimple formula, use
\(U(1)\times SU(p_+,p_-)\to U(p_+,p_-)\).
Absolute squares of coefficients depend only on the \(SU\)
factor, and the covering preserves the probability measures
of the compact groups and the densities on the symmetric
spaces. The compact dimension is likewise unchanged by
restriction to \(SU(r)\). Thus the degree at \(v\) is
\[
\frac{\prod_{i<j}|\lambda_i-\lambda_j|}
{\prod_{i=0}^{r-1}i!}.
\]

We use the trace-one pseudo-coefficient \(\phi_\lambda\) of
\cite[\S5.2]{ClozelDelorme}. Its trace vanishes on basic
standard modules other than the designated discrete series.
In particular it vanishes at other infinitesimal characters,
by the standard-module expansion of characters. At the same
regular integral infinitesimal character, an irreducible
unitary representation is of the form \(A_{\mathfrak q}(\nu)\)
by \cite[Theorem~1.2]{SalamancaRiba}. The theorem on \(SU\)
applies here after restriction, since the central circle
acts by scalars, and the inducing character is extended
using the original central character. In the fundamental
Cartan formula \cite[Proposition~6.4]{VoganZuckerman}, the
numerator is obtained by alternating over the Levi Weyl group
and over compact Weyl cosets. The parameters in each Levi
block are consecutive entries of \(\nu+\rho\), since
\(\nu\) is constant on the block and the positive system is
ordered compatibly with the parabolic. Their diameter is at
most \(r-1\). A block containing both signs therefore gives
only discrete-series alternants with some opposite-sign gap
at most \(r-1\), even after the compact Weyl permutations.
It cannot contribute the designated discrete series, whose
opposite-sign gaps exceed \(r-1\). If all blocks are compact,
their Weyl groups lie in the compact Weyl group and the
formula is the single discrete-series character with those
parameters. This proves that the trace reads the designated
character also on the unitary spectrum. Here one uses that
the trace of the pseudo-coefficient depends only on the
elliptic character, since its regular nonelliptic orbital
integrals vanish.

With torus volume one the regular elliptic orbital integral of
\(\phi_\lambda\) is the discrete-series character at the inverse
element \cite[\S2.2]{LabesseEndoscopy}. Choose the positive roots
on both sides by the same order of \(\lambda\). The character formula
on a compact Cartan has sign \((-1)^{p_+p_-}\) and has numerator
the alternant over \(S_{p_+}\times S_{p_-}\) with the full
root denominator \cite[Theorem~16]{HarishChandraDSII}.
In the stable class, sum over assignments of the \(p_-\)
negative eigenlines. Permuting the eigenvalues changes the
denominator by the sign of the permutation. The sum of
alternants is therefore the full \(S_r\) alternant, giving
the compact character at the inverse element with the sign
\((-1)^{p_+p_-}\). This is the Weyl sum of
\cite[\S\S7.1--7.2]{LabesseEndoscopy}, with the same
normalization as \cite[Lemma~4.6]{LabesseCM}. In particular
there is no remaining Weyl-group factor. Hence
\((-1)^{p_+p_-}\phi_\lambda\) matches the trace-one character
projector on the compact group.

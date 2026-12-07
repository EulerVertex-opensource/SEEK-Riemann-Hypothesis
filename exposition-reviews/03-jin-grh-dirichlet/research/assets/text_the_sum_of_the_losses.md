---
type: proposition
title: "The sum of the losses"
status: draft
source:
  kind: "original"
  location: "sections/crystalline-defect.tex, lines 2584-2617 (running text of the manuscript)"
depends_on: ["text_loss_at_the_original_row_3"]
uses_definitions: ["conv_ell_adic_normalization", "def_denominator_constants", "def_main_term_and_error_allowance", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-crystalline-defect"]
---

The assertions established in this passage of the running text (`sections/crystalline-defect.tex, lines 2584-2617 (running text of the manuscript)`, under the heading “The sum of the losses”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

The relations of the finite conditions at all places
above \(\ell\) are imposed by taking the intersection of
their inverse images. The quotient by this intersection
injects into the direct sum of the individual quotients.
Apply \eqref{eq:local-loss} to each block and place,
with the original integral row or character lattice.
The auxiliary Galois twist used for the row is trivial
on the decomposition groups above \(\ell\), so the
reference row and the twisted row have the same
restrictions on those lattices. This is the local
identification used in the comparison of the block
losses. With \(n\) the rank of the actual row, the sum
of the normalized losses is at most
\begin{equation}\label{eq:crys-defect-all-blocks}
\sum_{v\mid\ell}D_v\left(n+\frac{t}{t_{\max}}\right)L_\ell
=2f\left(n+\frac{t}{t_{\max}}\right)L_\ell
\le4rfL_\ell .
\end{equation}
This applies at any modulus on each block. The arithmetic
comparison is the same if the selected row is the
rank-one comparison row, in which case \(n=1\) in this
formula. It is the term used in Section~\ref{sec:denominators}.

## Proof

*Transcribed verbatim: sections/crystalline-defect.tex, lines 2584-2617 (running text of the manuscript).*

\subsection{The sum of the losses}

The relations of the finite conditions at all places
above \(\ell\) are imposed by taking the intersection of
their inverse images. The quotient by this intersection
injects into the direct sum of the individual quotients.
Apply \eqref{eq:local-loss} to each block and place,
with the original integral row or character lattice.
The auxiliary Galois twist used for the row is trivial
on the decomposition groups above \(\ell\), so the
reference row and the twisted row have the same
restrictions on those lattices. This is the local
identification used in the comparison of the block
losses. With \(n\) the rank of the actual row, the sum
of the normalized losses is at most
\begin{equation}\label{eq:crys-defect-all-blocks}
\sum_{v\mid\ell}D_v\left(n+\frac{t}{t_{\max}}\right)L_\ell
=2f\left(n+\frac{t}{t_{\max}}\right)L_\ell
\le4rfL_\ell .
\end{equation}
This applies at any modulus on each block. The arithmetic
comparison is the same if the selected row is the
rank-one comparison row, in which case \(n=1\) in this
formula. It is the term used in Section~\ref{sec:denominators}.

The sum over rational primes is estimated in
Section~\ref{sec:fit-summation}. There \(t=5r=t_{\max}\), so the
same \(M_g\) and the odd factor covering all exponents below
\(t_{\max}\) apply along with the same \(b_1,\lambda_\ell,L_\ell\).
Uniformly over finite sets of primes, the \(4fL_\ell\log\ell\) terms
and the \(h_2^{27}(c_\ell+v_\ell(X_{\rm odd}))\log\ell\) terms each
sum to at most \(\calB/(2mk)\) for large \(x\). Hence
\(\sum_\ell B_\ell\log\ell\le\calB/(mk)\).

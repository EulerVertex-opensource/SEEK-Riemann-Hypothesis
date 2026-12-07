---
type: definition
title: "Definition (index of a tuple)"
status: draft
source:
  kind: "original"
  location: "sections/opening.tex, lines 235-248"
depends_on: ["def_class_sum_products_and_integral_lattice", "def_twist_and_composite_lift"]
tags: ["grh-manuscript"]
---

*Transcribed verbatim from sections/opening.tex, lines 235-248.*

The tuple has index at most \(\delta\) if there are real
\(e_\ell\) satisfying \(\sum_{\ell\in T}e_\ell\le\delta\)
for every finite set \(T\) of primes, with the following property.
Given \(\ell,\iota,\vartheta\) with \(\ell\) prime to the conductor
of \(\vartheta\), there is a matrix \(U=(u_{ij})\) over
\(\OO_\iota\) such that
\begin{equation}\label{eq:index}
|\iota(\det U)|_\ell\ge e^{-e_\ell},
\qquad
\sum_j u_{ij}\Theta_\vartheta y_j\in\mathcal L_{\vartheta,\iota}
\quad\text{for every }i .
\end{equation}
The exponent \(e_\ell\) is common to the embeddings and twists
at \(\ell\). The matrix is chosen separately for each of them.

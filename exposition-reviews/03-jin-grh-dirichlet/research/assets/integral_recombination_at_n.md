---
type: lemma
title: "Integral recombination into M_N"
status: draft
source:
  kind: "original"
  location: "sections/marked-scale.tex, lines 375-383 (\\label{lem:short-N-index})"
depends_on: ["text_integral_comparisons_on_the_definite_spaces"]
uses_definitions: []
tags: ["grh-manuscript", "sec-marked-scale"]
manuscript_label: "lem:short-N-index"
---

\label{lem:short-N-index}
For each \(\iota\colon \C\hookrightarrow\C_N\), the module
\[
M_N=L(1)\cap({\mathfrak F}_0^{m/2})^{-1}L(D_0)
\]
admits integral recombination of every finite tuple in \(L(1)\)
into \(M_N\) with determinant of valuation at most
\(4mfb\dim C\).

## Proof

*Transcribed from the proof environment, sections/marked-scale.tex lines 385-430.*

Put \(D=D_0\), and fix \(S\subset S_\iota\). For each double
coset of \(K_0^X\) choose a representative \(g\) for which
both \(gDU_0(S)\) and \(U_0(S)gD\) are integral and
invertible above \(N\). Weak approximation in the rational
unitary group ensures this: the two open conditions at
these places hold when \(gD=U_0(S)^{-1}\).
For \(\phi\in L(DU_0(S))\) all the coordinates of
\(\phi(g)\) in the fixed Weyl bases are integral. At each
such representative, make the coordinate with tableau
\(T\) divisible by \(N^{n_T}\), where \(n_T\) counts its
boxes with the last letter, summed over the real places.
Then \(\rho_{\kappa,0}(U_0(S))\phi(g)\) is integral.
For any \(k\in K_0^X\),
\[
U_0(S)gkD=(U_0(S)gD)(D^{-1}kD)
\]
is integral and invertible above \(N\). Thus the resulting
form belongs to \(L(D)\).

To perform these divisibilities on a finite tuple, use
integral row operations at each coordinate to leave a single
entry of least valuation among the entries of the tuple.
If that entry has valuation less than \(n_T\), multiply
its row by \(N^{n_T}\) divided by the entry. This costs at most \(n_T\) in determinant
valuation, and previously imposed divisibilities survive the
row operations. The total cost is at most
\(fa\dim C/k\), since each of the \(k\) letters has the same
sum of exponents over the tableaux by permutation symmetry,
and the degree at each real place is at most \(a\).
Taking \(S=S_\iota\cap P_N\) gives the initial comparison
\(L(1)\to L(D)\).

For any \(\phi\in L(D)\), a term of \({\mathfrak F}_0\phi\)
at \(g\) is a unit times the value at
\(gDU_0(S_\iota)k_yD^{-1}\). Its \(D\)-gauge is measured
at \(gDU_0(S_\iota)k_y\), and the factor \(k_y\) is integral.
It follows that \({\mathfrak F}_0\phi\in L(DU_0(S_\iota))\).
Apply the preceding comparison to this tuple of images and
pull back its recombination matrix, then iterate. The
matrices in these \(m/2+1\) comparisons have product
determinant valuation at most
\((m/2+1)fa\dim C/k\le4mfb\dim C\). All these choices
concern the original columns and are independent of
\(\vartheta\) and \(\Psi\).

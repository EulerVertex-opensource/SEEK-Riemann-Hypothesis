---
type: proposition
title: "Crystalline cocycles on the row lattices"
status: draft
source:
  kind: "original"
  location: "sections/crystalline-defect.tex, lines 1-76 (running text of the manuscript)"
depends_on: ["text_loss_at_the_original_row_3"]
uses_definitions: ["conv_ell_adic_normalization"]
tags: ["grh-manuscript", "sec-crystalline-defect"]
---

The assertions established in this passage of the running text (`sections/crystalline-defect.tex, lines 1-76 (running text of the manuscript)`, under the heading “Crystalline cocycles on the row lattices”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `app:crystalline-defect`.

For any potentially crystalline \(O\)-lattice \(P\),
the finite-condition dimension formula
\cite[Corollary~3.8.4]{BlochKato} gives
\begin{equation}\label{eq:crys-defect-rank}
\rank_O Z_f(P)=\rank_O P+
\sum_{\sigma\text{ over }v}\#\{\text{negative jumps of }P
\text{ at }\sigma\}.
\end{equation}
In fact in rational cohomology the dimension of the finite
subspace is the dimension of the negative part of the de
Rham filtration plus that of the invariants. Passing to
cocycles adds the dimension of the representation minus
that of the invariants. There are \(D_v\) embeddings of
\(F_v\) into the coefficient field. The integral finite
cocycles are finite free and have this rank, as in the
finite-condition calculation in Section~\ref{sec:denominators}.
Consequently, for an integer \(A\ge0\),
\begin{equation}\label{eq:crys-defect-power}
\ell^A Z_f(P)\subset H_v(P)
\quad\Longrightarrow\quad
\operatorname{len}_\ell\bigl(Z_f(P)/H_v(P)\bigr)
\le 2D_v\,\rank_O(P) A.
\end{equation}
The quotient is a quotient of \(Z_f(P)/\ell^A Z_f(P)\),
and \(1+D_v\le2D_v\).

## Proof

*Transcribed verbatim: sections/crystalline-defect.tex, lines 1-76 (running text of the manuscript).*

\section{Crystalline cocycles on the row lattices}
\label{app:crystalline-defect}

Fix a place \(v\mid\ell\) of \(E\), put \(F_v=E_v\), and
write \(D_v=[F_v:\Q_\ell]=e_v f_v\). Choose the coefficient
ring \(O\) of Section~\ref{sec:denominators} large enough to
contain the local coefficient fields, the Teichmüller roots
of order \(\ell^{f_v}-1\) for all these places, and the roots
required by the odd Selmer estimate. We use the same integral block lattices in
the local calculation and in the relations on the row. Write
\(T_b\) for a block lattice, \(P=T_b^\dagger\) for its Tate dual,
and \(n_b=\rank_O T_b\). A Hodge--Tate jump is a filtration
index, so \(O(1)\) has jump \(-1\), and duality with
values in \(O(1)\) replaces \(u\) by \(-u-1\).

Let \(U_\sigma\) be the union of the jumps of the row and the
character blocks, read at the complex embedding \(\sigma\)
corresponding to a coefficient embedding at \(v\).
The class \(\mathcal C_v\) consists of the crystalline
lattices with jumps in these sets if \(\ell\nmid g\). When
\(\ell\mid g\), it consists of potentially crystalline
lattices with these jumps and with the inertial annihilators
of the common finite label. Here an inertial annihilator is
a polynomial annihilating the inertia action on the
potentially crystalline periods. At a given inertial
element, the same polynomial is imposed for every column
in the finite comparison. At the selected eigensystem the
column lattice is the direct sum of the chosen row and
character lattices. The labelled columns have its jump
multiset, and passing to the matrix lattices for left
multiplication repeats the multiplicities. The class is
closed under finite sums and stable sublattices by the
corresponding operations on rational periods. Thus it
contains both those matrix lattices and each selected block,
with the same prescription of inertial annihilators.

For a lattice \(P\), write \(H_v(P)\subset Z_f(P)\) for
the submodule whose cups against \(Z_f(Y)\), for
\(Y\in\mathcal C_v\), vanish in every pairing specified
before \eqref{eq:local-loss}. More precisely one uses every
\(O\)-bilinear form into \(O(1)\) for which the coboundary
divided by \(\ell^a\) is a crystalline cocycle, and every
\(\Z_\ell\)-linear functional \(O\to\Z_\ell\) to read the
cup modulo \(\ell^a\). The conditions hold for every
\(a\ge0\). Define
\(\operatorname{len}_\ell=e(O/\Z_\ell)^{-1}\length_O\),
where \(e(O/\Z_\ell)\) is the ramification index of the
coefficient ring. In particular
\(\operatorname{len}_\ell(O/\ell O)=1\).

For any potentially crystalline \(O\)-lattice \(P\),
the finite-condition dimension formula
\cite[Corollary~3.8.4]{BlochKato} gives
\begin{equation}\label{eq:crys-defect-rank}
\rank_O Z_f(P)=\rank_O P+
\sum_{\sigma\text{ over }v}\#\{\text{negative jumps of }P
\text{ at }\sigma\}.
\end{equation}
In fact in rational cohomology the dimension of the finite
subspace is the dimension of the negative part of the de
Rham filtration plus that of the invariants. Passing to
cocycles adds the dimension of the representation minus
that of the invariants. There are \(D_v\) embeddings of
\(F_v\) into the coefficient field. The integral finite
cocycles are finite free and have this rank, as in the
finite-condition calculation in Section~\ref{sec:denominators}.
Consequently, for an integer \(A\ge0\),
\begin{equation}\label{eq:crys-defect-power}
\ell^A Z_f(P)\subset H_v(P)
\quad\Longrightarrow\quad
\operatorname{len}_\ell\bigl(Z_f(P)/H_v(P)\bigr)
\le 2D_v\,\rank_O(P) A.
\end{equation}
The quotient is a quotient of \(Z_f(P)/\ell^A Z_f(P)\),
and \(1+D_v\le2D_v\).

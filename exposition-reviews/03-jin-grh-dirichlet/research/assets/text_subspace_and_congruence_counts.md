---
type: proposition
title: "Subspace and congruence counts"
status: draft
source:
  kind: "original"
  location: "sections/sieve.tex, lines 345-432 (running text of the manuscript)"
depends_on: []
uses_definitions: ["def_self_dual_lattices_on_y_j"]
tags: ["grh-manuscript", "sec-sieve"]
---

The assertions established in this passage of the running text (`sections/sieve.tex, lines 345-432 (running text of the manuscript)`, under the heading “Subspace and congruence counts”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

In a totally definite Hermitian space of rank \(k\), let
\(\Lambda\) be a self-dual \(\OO_E\)-lattice and use the
Euclidean norm from the sum of its Hermitian squares at infinity.
Every nonzero vector has norm at least one, by the product
formula on its Hermitian square. For an \(E\)-subspace \(T\)
put
\[
d(T)=[(\Lambda\cap T)^\vee:\Lambda\cap T]^{1/2}.
\]
The dual here is for the restricted Hermitian form. If
\(T\) has codimension \(s\), then
\begin{equation}\label{eq:subspace-sum}
\sum_{\operatorname{codim}_E T=s}d(T)^{-k-1}
\le (200fk\operatorname{rd}_E)^{fs(k+1)} .
\end{equation}

For the congruence count, put \(O=\widehat{\OO}_E\) and
let \(c\in O\cap\A_{E,f}^\times\).
Suppose \(A_\gamma\) is a family of integral matrices
of size \(u\times(v+s)\), and fix a primitive matrix
\(m\) of size \((v+s)\times v\) over \(O\). Here primitive
means that its columns extend to a basis over \(O\).
Let \(K\supset cO^u\) be a submodule of \(O^u\) and
\(M_\gamma=A_\gamma m O^v\). If
\([M_\gamma:M_\gamma\cap K]\mid n_\gamma\) and
each congruence class of the full matrices \(A_\gamma\)
modulo \(K\) contains at most \(X\) indices \(\gamma\), then
\begin{equation}\label{eq:matrix-count}
\sum_\gamma n_\gamma^{-l}\le[O:cO]^{u(u+s)}X
\qquad(l\ge v,\ n_\gamma\ge1).
\end{equation}
To prove this, complete \(m\) to a basis and, for each
\(\gamma\), choose \(u\) generators of \(M_\gamma\), using
zero generators when necessary. They exist by
diagonalizing over each local discrete valuation ring.
First fix their residues modulo \(cO^u\) and the residues
of the \(s\) image columns of the complementary basis.
There are at most \([O:cO]^{u(u+s)}\) such choices.
For a fixed choice all the \(M_\gamma\) have the same
image in \(O^u/K\), of some order \(d'\).
The \(v\) columns of \(A_\gamma m\) have at most
\((d')^v\) possibilities modulo \(K\). Since the other
\(s\) columns have fixed residues, these possibilities
determine \(A_\gamma\bmod K\). Each weight is at most
\((d')^{-l}\). The contribution for a fixed choice is
therefore at most \((d')^{v-l}X\le X\).
\smallskip

## Proof

*Transcribed verbatim: sections/sieve.tex, lines 345-432 (running text of the manuscript).*

\subsection{Subspace and congruence counts}

In a totally definite Hermitian space of rank \(k\), let
\(\Lambda\) be a self-dual \(\OO_E\)-lattice and use the
Euclidean norm from the sum of its Hermitian squares at infinity.
Every nonzero vector has norm at least one, by the product
formula on its Hermitian square. For an \(E\)-subspace \(T\)
put
\[
d(T)=[(\Lambda\cap T)^\vee:\Lambda\cap T]^{1/2}.
\]
The dual here is for the restricted Hermitian form. If
\(T\) has codimension \(s\), then
\begin{equation}\label{eq:subspace-sum}
\sum_{\operatorname{codim}_E T=s}d(T)^{-k-1}
\le (200fk\operatorname{rd}_E)^{fs(k+1)} .
\end{equation}

The projection of \(\Lambda\) to \(T\) is \((\Lambda\cap T)^\vee\).
This can be checked at the finite places, where the saturated
lattice \(\Lambda\cap T\) is a direct summand of the lattice
on the full space and every functional on it extends.
Thus \(\Lambda/((\Lambda\cap T)\oplus(\Lambda\cap T^\perp))\)
identifies with both dual-lattice quotients and \(d(T)=d(T^\perp)\).
For a subspace \(U\) of dimension \(s\) the real covolume of
\(\Lambda\cap U\) is \(v_E^{-s}d(U)\). In an \(E\)-basis the
Euclidean area factor at a complex place is the determinant
of the Hermitian Gram matrix. Multiplying these factors by
the finite change of lattice determinant gives
\([\left(\Lambda\cap U\right)^\vee:\Lambda\cap U]^{1/2}\)
by the product formula.

Apply Minkowski's second theorem to the Euclidean ball in the
real span of \(\Lambda\cap T^\perp\)
\cite[Chapter~VIII, \S2, Theorem~I]{CasselsGeometry}.
From its successive minima \(\lambda_i\), choose \(s\) vectors
successively outside the preceding \(E\)-span, with
\(\|v_a\|\le\lambda_{2f(a-1)+1}\). Such a choice is possible
since that span has real dimension \(2f(a-1)\). The product
of their norms to the power \(2f\) is at most
\(\prod_{i=1}^{2fs}\lambda_i\), and hence at most
\((8fs\operatorname{rd}_E)^{fs}d(T)\).
The ordered vectors determine \(T\), since they span \(T^\perp\).
From the ball count for a lattice with minimum at least one,
\[
\sum_{v\in\Lambda\setminus\{0\}}\|v\|^{-2f(k+1)}
\le 5^{2f(k+1)} .
\]
Indeed, in the shell \([2^j,2^{j+1})\) the point count is at
most \((5\cdot2^j)^{2fk}\), and the remaining series in
\(2^{-2fj}\) converges. Summing over all ordered \(s\)-tuples
bounds \(\sum_T d(T)^{-k-1}\) by
\((8fs\operatorname{rd}_E)^{fs(k+1)}5^{2fs(k+1)}\),
which proves \eqref{eq:subspace-sum}. The case \(s=0\)
has a single term of value one.

For the congruence count, put \(O=\widehat{\OO}_E\) and
let \(c\in O\cap\A_{E,f}^\times\).
Suppose \(A_\gamma\) is a family of integral matrices
of size \(u\times(v+s)\), and fix a primitive matrix
\(m\) of size \((v+s)\times v\) over \(O\). Here primitive
means that its columns extend to a basis over \(O\).
Let \(K\supset cO^u\) be a submodule of \(O^u\) and
\(M_\gamma=A_\gamma m O^v\). If
\([M_\gamma:M_\gamma\cap K]\mid n_\gamma\) and
each congruence class of the full matrices \(A_\gamma\)
modulo \(K\) contains at most \(X\) indices \(\gamma\), then
\begin{equation}\label{eq:matrix-count}
\sum_\gamma n_\gamma^{-l}\le[O:cO]^{u(u+s)}X
\qquad(l\ge v,\ n_\gamma\ge1).
\end{equation}
To prove this, complete \(m\) to a basis and, for each
\(\gamma\), choose \(u\) generators of \(M_\gamma\), using
zero generators when necessary. They exist by
diagonalizing over each local discrete valuation ring.
First fix their residues modulo \(cO^u\) and the residues
of the \(s\) image columns of the complementary basis.
There are at most \([O:cO]^{u(u+s)}\) such choices.
For a fixed choice all the \(M_\gamma\) have the same
image in \(O^u/K\), of some order \(d'\).
The \(v\) columns of \(A_\gamma m\) have at most
\((d')^v\) possibilities modulo \(K\). Since the other
\(s\) columns have fixed residues, these possibilities
determine \(A_\gamma\bmod K\). Each weight is at most
\((d')^{-l}\). The contribution for a fixed choice is
therefore at most \((d')^{v-l}X\le X\).
\smallskip
